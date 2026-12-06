<script setup lang="ts">
import { keepPreviousData, useQuery } from '@tanstack/vue-query';
import { computed, ref, watch } from 'vue';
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
    const left = Math.max((Date.parse(period.startedAt) - startsAt) / duration, 0);
    const right = Math.min((Date.parse(period.endedAt) - startsAt) / duration, 1);
    return {
      key: period.startedAt,
      left: `${left * 100}%`,
      width: `${(right - left) * 100}%`,
      isVisible: right > left,
    };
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
    averagePath,
    hazes,
    peakWatts,
    activePeriods: data.value.activePeriods.map(toSpan).filter((span) => span.isVisible),
    offlinePeriods: offlinePeriods.filter((span) => span.isVisible),
    offlineCauses: new Set(offlinePeriods.filter((span) => span.isVisible).map((span) => span.cause)),
    hours: [0, 0.25, 0.5, 0.75, 1].map((fraction) => ({
      fraction,
      label: fraction === 1 ? '24:00' : hourFormat.format(startsAt + fraction * duration),
    })),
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

    <h3 class="display">{{ dayFormat.format(new Date(date)).toLowerCase() }}</h3>
    <p v-if="isError" role="status">could not load the power readings.</p>
    <div v-else :class="{ stale: isPlaceholderData }" :aria-busy="isPending || isPlaceholderData">
      <div class="chart" :class="{ skeleton: !chart }">
        <template v-if="chart">
          <span
            v-for="period in chart.activePeriods"
            :key="period.key"
            class="period active-period"
            :style="{ left: period.left, width: period.width }"
          />
          <span
            v-for="period in chart.offlinePeriods"
            :key="period.key"
            class="period"
            :class="`offline-period--${period.cause ?? 'unknown'}`"
            :style="{ left: period.left, width: period.width }"
          >
            <q-tooltip>{{ offlineLabels[period.cause ?? 'unknown'] }}</q-tooltip>
          </span>
          <svg
            :viewBox="`0 0 ${chartWidth} ${chartHeight}`"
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
          <span class="scale-label text-muted"><BasePower :watts="chart.peakWatts" /></span>
        </template>
      </div>
      <div class="hours text-muted" aria-hidden="true">
        <span v-for="hour in chart?.hours" :key="hour.fraction" :style="{ left: `${hour.fraction * 100}%` }">
          {{ hour.label }}
        </span>
      </div>
      <p v-if="chart && !data?.readings.length" class="text-muted">no readings this day.</p>
      <ul v-else-if="chart" class="legend row gap-md">
        <li><span class="swatch swatch--average" />average W</li>
        <li><span class="swatch active-period" />in use</li>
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
  border: 1px solid $ink;

  svg {
    position: relative;
    display: block;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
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
    transform: translateX(-50%);

    &:first-child {
      transform: none;
    }

    &:last-child {
      transform: translateX(-100%);
    }
  }
}
</style>
