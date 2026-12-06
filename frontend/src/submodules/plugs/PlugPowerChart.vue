<script setup lang="ts">
import { keepPreviousData, useQuery } from '@tanstack/vue-query';
import { computed, ref, useTemplateRef, watch } from 'vue';
import { api, type PlugStatus } from '../api/api-client';
import { now } from '../base/now';
import { getPlugLabels } from './plug-labels';

const props = defineProps<{ plugs: PlugStatus[] }>();

const chartWidth = 1000;
const chartHeight = 200;
const dateKeyFormat = new Intl.DateTimeFormat('sv-SE', { timeZone: 'Europe/Lisbon', dateStyle: 'short' });
const dayFormat = new Intl.DateTimeFormat('en-GB', {
  weekday: 'short',
  day: 'numeric',
  month: 'short',
  timeZone: 'UTC',
});
const hourFormat = new Intl.DateTimeFormat('en-GB', { hour: '2-digit', minute: '2-digit', timeZone: 'Europe/Lisbon' });
const hourMilliseconds = 60 * 60 * 1000;
const maximumZoom = 32;
const maximumAutomaticZoom = 8;
const tickStepsHours = [6, 3, 2, 1, 0.5, 0.25, 1 / 6];

function findInterestingIdentifier(plugs: PlugStatus[]) {
  const runningPlug = plugs.find((plug) => plug.status === 'running');
  let lastUsedPlug: PlugStatus | undefined;
  for (const plug of plugs)
    if (plug.lastUsedAt && (!lastUsedPlug?.lastUsedAt || plug.lastUsedAt > lastUsedPlug.lastUsedAt))
      lastUsedPlug = plug;
  return (runningPlug ?? lastUsedPlug ?? plugs[0])?.identifier ?? '';
}

const chosenIdentifier = ref('');
const dayOffset = ref(0);
const identifiers = computed(() => props.plugs.map((plug) => plug.identifier));
const labels = computed(() => getPlugLabels(identifiers.value));
const identifier = computed(() =>
  identifiers.value.includes(chosenIdentifier.value) ? chosenIdentifier.value : (identifiers.value[0] ?? '')
);
// The first choice is made once, so refreshing statuses never switches the chart under the reader.
watch(
  () => props.plugs,
  (plugs) => {
    if (!chosenIdentifier.value) chosenIdentifier.value = findInterestingIdentifier(plugs);
  },
  { immediate: true }
);
const date = computed(() => {
  const day = new Date(dateKeyFormat.format(now.value));
  day.setUTCDate(day.getUTCDate() - dayOffset.value);
  return day.toISOString().slice(0, 10);
});

const { data, isPending, isPlaceholderData, isError } = useQuery({
  queryKey: ['plug-power', identifier, date] as const,
  queryFn: async ({ queryKey, signal }) => {
    const response = await api.plugs[':identifier'].power.$get(
      { param: { identifier: queryKey[1] }, query: { date: queryKey[2] } },
      { init: { signal } }
    );
    if (!response.ok) throw new Error(`Power request failed with ${response.status}`);
    return response.json();
  },
  enabled: computed(() => identifier.value !== ''),
  placeholderData: keepPreviousData,
  refetchInterval: computed(() => (dayOffset.value === 0 ? 60_000 : false)),
});

const offlineLabels = { power_cut: 'power cut', network_outage: 'network outage', unknown: 'offline' };

const chart = computed(() => {
  if (!data.value) return;
  const startsAt = Date.parse(data.value.startsAt);
  const duration = Date.parse(data.value.endsAt) - startsAt;
  const peakWatts = Math.max(
    10,
    ...data.value.readings.flatMap((reading) => [reading.powerWatts, reading.averagePowerWatts ?? 0])
  );
  const toX = (at: string) => ((Date.parse(at) - startsAt) / duration) * chartWidth;
  const toY = (watts: number) => chartHeight - (watts / peakWatts) * chartHeight;
  function toSpan(period: { startedAt: string; endedAt: string }) {
    const start = Math.max((Date.parse(period.startedAt) - startsAt) / duration, 0);
    const end = Math.min((Date.parse(period.endedAt) - startsAt) / duration, 1);
    return { key: period.startedAt, start, end, isVisible: end > start };
  }

  let averagePath = '';
  const hazes = [];
  let previousX: number | undefined;
  let previousHadAverage = false;
  for (const reading of data.value.readings) {
    const x = toX(reading.at);
    const average = previousX === undefined ? null : reading.averagePowerWatts;
    if (average !== null && previousX !== undefined) {
      const averageY = toY(average);
      const sampledY = toY(reading.powerWatts);
      averagePath += `${previousHadAverage ? `V${averageY.toFixed(1)}` : `M${previousX.toFixed(1)},${averageY.toFixed(1)}`}H${x.toFixed(1)}`;
      if (Math.abs(sampledY - averageY) >= 0.5)
        hazes.push({
          x: previousX,
          width: x - previousX,
          y: Math.min(sampledY, averageY),
          height: Math.abs(sampledY - averageY),
        });
    }
    previousX = x;
    previousHadAverage = average !== null;
  }

  const offlinePeriods = data.value.offlinePeriods.map((period) => ({ ...toSpan(period), cause: period.cause }));
  return {
    startsAt,
    duration,
    readingTimes: data.value.readings.map((reading) => Date.parse(reading.at)),
    averagePath,
    hazes,
    peakWatts,
    activePeriods: data.value.activePeriods.map(toSpan).filter((span) => span.isVisible),
    offlinePeriods: offlinePeriods.filter((span) => span.isVisible),
    offlineCauses: new Set(offlinePeriods.filter((span) => span.isVisible).map((span) => span.cause)),
  };
});

const zoom = ref(1);
const viewStart = ref(0);
let hasZoomedAutomatically = false;

function showView(nextZoom: number, center: number) {
  zoom.value = Math.min(Math.max(nextZoom, 1), maximumZoom);
  viewStart.value = Math.min(Math.max(center - 0.5 / zoom.value, 0), 1 - 1 / zoom.value);
}

function zoomBy(factor: number) {
  showView(zoom.value * factor, viewStart.value + 0.5 / zoom.value);
}

function toViewFraction(fraction: number) {
  return (fraction - viewStart.value) * zoom.value;
}

function getSpanStyle(span: { start: number; end: number }) {
  return { left: `${toViewFraction(span.start) * 100}%`, width: `${(span.end - span.start) * zoom.value * 100}%` };
}

// Only the first chart frames the time in use; afterwards the reader's own zoom and position stay put.
watch(chart, (currentChart) => {
  if (hasZoomedAutomatically || !currentChart || isPlaceholderData.value) return;
  hasZoomedAutomatically = true;
  if (!currentChart.activePeriods.length) return;
  const start = Math.min(...currentChart.activePeriods.map((span) => span.start));
  const end = Math.max(...currentChart.activePeriods.map((span) => span.end));
  let nextZoom = 1;
  while (nextZoom < maximumAutomaticZoom && 1 / (nextZoom * 2) >= (end - start) * 1.2) nextZoom *= 2;
  showView(nextZoom, (start + end) / 2);
});

const viewBox = computed(() => `${viewStart.value * chartWidth} 0 ${chartWidth / zoom.value} ${chartHeight}`);

const hours = computed(() => {
  if (!chart.value) return [];
  const { startsAt, duration } = chart.value;
  const visibleHours = duration / hourMilliseconds / zoom.value;
  const stepHours = tickStepsHours.find((step) => visibleHours / step >= 4) ?? tickStepsHours.at(-1) ?? 1;
  const ticks = [];
  for (let elapsedHours = 0; elapsedHours * hourMilliseconds <= duration; elapsedHours += stepHours) {
    const position = toViewFraction((elapsedHours * hourMilliseconds) / duration);
    if (position < -0.001 || position > 1.001) continue;
    const at = startsAt + elapsedHours * hourMilliseconds;
    ticks.push({
      key: elapsedHours,
      left: `${position * 100}%`,
      alignment: position < 0.05 ? 'start' : position > 0.95 ? 'end' : 'center',
      label: at >= startsAt + duration ? '24:00' : hourFormat.format(at),
    });
  }
  return ticks;
});

const chartElement = useTemplateRef<HTMLElement>('chartElement');
const hoverFraction = ref<number>();
const drag = ref<{ pointerId: number; clientX: number; viewStart: number; hasMoved: boolean }>();

function trackPointer(event: PointerEvent) {
  const bounds = chartElement.value?.getBoundingClientRect();
  if (!bounds) return;
  const currentDrag = drag.value;
  if (currentDrag?.pointerId === event.pointerId) {
    const movedPixels = event.clientX - currentDrag.clientX;
    if (Math.abs(movedPixels) > 4) currentDrag.hasMoved = true;
    if (currentDrag.hasMoved) {
      viewStart.value = Math.min(
        Math.max(currentDrag.viewStart - movedPixels / bounds.width / zoom.value, 0),
        1 - 1 / zoom.value
      );
      hoverFraction.value = undefined;
      return;
    }
  }
  hoverFraction.value = Math.min(Math.max((event.clientX - bounds.left) / bounds.width, 0), 1);
}

function startDrag(event: PointerEvent) {
  chartElement.value?.setPointerCapture(event.pointerId);
  drag.value = { pointerId: event.pointerId, clientX: event.clientX, viewStart: viewStart.value, hasMoved: false };
  trackPointer(event);
}

function endDrag(event: PointerEvent) {
  if (drag.value?.hasMoved && event.pointerType === 'mouse') trackPointer(event);
  drag.value = undefined;
}

// Taps on touch screens keep their readout until the next tap; only a mouse leaving the chart clears it.
function forgetPointer(event: PointerEvent) {
  if (event.pointerType === 'mouse' && !drag.value) hoverFraction.value = undefined;
}

const hovered = computed(() => {
  const fraction = hoverFraction.value;
  if (!chart.value || !data.value || fraction === undefined) return;
  const at = chart.value.startsAt + (viewStart.value + fraction / zoom.value) * chart.value.duration;
  const index = chart.value.readingTimes.findIndex((readingAt) => readingAt >= at);
  return {
    left: `${fraction * 100}%`,
    isFlipped: fraction > 0.5,
    at: new Date(at).toISOString(),
    reading: data.value.readings[index],
    offlinePeriod: data.value.offlinePeriods.find(
      (period) => Date.parse(period.startedAt) <= at && at < Date.parse(period.endedAt)
    ),
  };
});
</script>

<template>
  <section aria-labelledby="charts-title">
    <div class="row items-end justify-between gap-md q-mb-lg">
      <div>
        <div class="section-label">003 / data for nerds</div>
        <h2 id="charts-title" class="display">charts</h2>
        <div class="text-muted">all logged data</div>
      </div>
      <div class="row gap-sm">
        <q-btn outline square no-caps label="previous day" @click="dayOffset++" />
        <q-btn outline square no-caps label="next day" :disable="dayOffset === 0" @click="dayOffset--" />
      </div>
    </div>

    <div class="row gap-sm q-mb-lg" role="group" aria-label="machine">
      <q-btn
        v-for="option in identifiers"
        :key="option"
        square
        unelevated
        no-caps
        :outline="option !== identifier"
        :color="option === identifier ? 'primary' : undefined"
        :aria-pressed="option === identifier"
        :label="labels.get(option)"
        @click="chosenIdentifier = option"
      />
    </div>

    <div class="row items-center justify-between gap-md">
      <h3 class="display">{{ dayFormat.format(new Date(date)).toLowerCase() }}</h3>
      <div class="row gap-sm">
        <q-btn outline square no-caps label="−" aria-label="zoom out" :disable="zoom <= 1" @click="zoomBy(0.5)" />
        <q-btn
          outline
          square
          no-caps
          label="+"
          aria-label="zoom in"
          :disable="zoom >= maximumZoom"
          @click="zoomBy(2)"
        />
      </div>
    </div>
    <p v-if="isError" role="status">could not load the power readings.</p>
    <div v-else :class="{ stale: isPlaceholderData }" :aria-busy="isPending || isPlaceholderData">
      <div
        ref="chartElement"
        class="chart"
        :class="{ skeleton: !chart, 'chart--zoomed': zoom > 1, 'chart--dragging': drag?.hasMoved }"
        @pointermove="trackPointer"
        @pointerdown="startDrag"
        @pointerup="endDrag"
        @pointercancel="endDrag"
        @pointerleave="forgetPointer"
      >
        <template v-if="chart">
          <span
            v-for="period in chart.activePeriods"
            :key="period.key"
            class="period active-period"
            :style="getSpanStyle(period)"
          />
          <span
            v-for="period in chart.offlinePeriods"
            :key="period.key"
            class="period"
            :class="`offline-period--${period.cause ?? 'unknown'}`"
            :style="getSpanStyle(period)"
          />
          <svg
            :viewBox="viewBox"
            preserveAspectRatio="none"
            role="img"
            :aria-label="`power of ${labels.get(identifier)}, peaking at ${Math.round(chart.peakWatts)} watts`"
          >
            <rect
              v-for="haze in chart.hazes"
              :key="haze.x"
              :x="haze.x"
              :y="haze.y"
              :width="haze.width"
              :height="haze.height"
              class="haze"
            />
            <path class="average-line" :d="chart.averagePath" />
          </svg>
          <span v-if="data?.readings.length" class="scale-label text-muted"
            ><BasePower :watts="chart.peakWatts"
          /></span>
          <template v-if="hovered">
            <span class="hover-rule" :style="{ left: hovered.left }" />
            <span
              class="hover-readout"
              :class="{ 'hover-readout--flipped': hovered.isFlipped }"
              :style="{ left: hovered.left }"
            >
              <BaseDate :value="hovered.at" mode="time" />
              <span v-if="hovered.offlinePeriod">{{ offlineLabels[hovered.offlinePeriod.cause ?? 'unknown'] }}</span>
              <template v-else-if="hovered.reading">
                <span v-if="hovered.reading.averagePowerWatts !== null">
                  average <BasePower :watts="hovered.reading.averagePowerWatts" />
                </span>
                <span>sampled <BasePower :watts="hovered.reading.powerWatts" /></span>
              </template>
              <span v-else>no reading yet</span>
            </span>
          </template>
        </template>
      </div>
      <div class="hours text-muted" aria-hidden="true">
        <span v-for="hour in hours" :key="hour.key" :class="`hour--${hour.alignment}`" :style="{ left: hour.left }">
          {{ hour.label }}
        </span>
      </div>
      <ul v-if="chart" class="legend row gap-md">
        <li v-if="chart.averagePath"><span class="swatch swatch--average" />average W</li>
        <li v-if="chart.activePeriods.length"><span class="swatch active-period" />in use</li>
        <li v-for="cause in chart.offlineCauses" :key="cause ?? 'unknown'">
          <span class="swatch" :class="`offline-period--${cause ?? 'unknown'}`" />{{
            offlineLabels[cause ?? 'unknown']
          }}
        </li>
      </ul>
    </div>
  </section>
</template>

<style lang="scss" scoped>
h2,
h3 {
  letter-spacing: normal;
  line-height: 1.1;
  margin: 0.5rem 0;
}

h2 {
  font-size: clamp(2.4rem, 6vw, 4rem);
}

h3 {
  font-size: 1.9rem;
}

.stale {
  opacity: 0.5;
}

.chart {
  position: relative;
  height: 14rem;
  overflow: hidden;
  border: 1px solid $ink;
  touch-action: pan-y;
  user-select: none;

  svg {
    position: relative;
    display: block;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
}

.chart--zoomed {
  cursor: grab;
}

.chart--dragging {
  cursor: grabbing;
}

.period {
  position: absolute;
  top: 0;
  bottom: 0;
}

.active-period {
  background: mix($rust, $paper, 22%);
}

.offline-period--power_cut {
  background: repeating-linear-gradient(45deg, mix($rust, $paper, 45%) 0 4px, transparent 4px 8px);
}

.offline-period--network_outage {
  background: repeating-linear-gradient(-45deg, mix($ink, $paper, 30%) 0 4px, transparent 4px 8px);
}

.offline-period--unknown {
  background: repeating-linear-gradient(45deg, mix($ink, $paper, 12%) 0 4px, transparent 4px 8px);
}

.average-line {
  fill: none;
  stroke: $ink;
  stroke-width: 1.5px;
  stroke-linejoin: round;
  vector-effect: non-scaling-stroke;
}

.haze {
  fill: rgba($ink, 0.22);
}

.legend {
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 11px;

  li {
    display: flex;
    align-items: center;
    gap: 0.4rem;
  }
}

.swatch {
  display: inline-block;
  width: 1.1rem;
  height: 0.8rem;
  border: 1px solid $muted-light;
}

.swatch--average {
  height: 0;
  border: 0;
  border-top: 1.5px solid $ink;
}

.hover-rule {
  position: absolute;
  top: 0;
  bottom: 0;
  border-left: 1px solid $ink;
  pointer-events: none;
}

.hover-readout {
  position: absolute;
  top: 0.4rem;
  display: grid;
  margin-left: 0.5rem;
  padding: 6px 10px;
  background: $ink;
  color: $paper;
  font-size: 11px;
  white-space: nowrap;
  pointer-events: none;
}

.hover-readout--flipped {
  margin-left: -0.5rem;
  transform: translateX(-100%);
}

.scale-label {
  position: absolute;
  pointer-events: none;
  top: 0.25rem;
  left: 0.4rem;
  font-size: 11px;
}

.hours {
  position: relative;
  height: 1.5rem;
  margin-top: 0.3rem;
  font-size: 11px;

  span {
    position: absolute;
    white-space: nowrap;
  }

  .hour--center {
    transform: translateX(-50%);
  }

  .hour--end {
    transform: translateX(-100%);
  }
}
</style>
