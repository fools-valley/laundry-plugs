<script setup lang="ts">
import { keepPreviousData, useQuery } from '@tanstack/vue-query';
import { computed, ref } from 'vue';
import { api } from '../api/api-client';
import { now } from '../base/now';
import { getPlugLabels } from './plug-labels';

const props = defineProps<{ identifiers: string[] }>();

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

const chosenIdentifier = ref('');
const dayOffset = ref(0);
const labels = computed(() => getPlugLabels(props.identifiers));
const identifier = computed(() =>
  props.identifiers.includes(chosenIdentifier.value) ? chosenIdentifier.value : (props.identifiers[0] ?? '')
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
  const toX = (at: string) => (((Date.parse(at) - startsAt) / duration) * chartWidth).toFixed(1);
  const toY = (watts: number) => (chartHeight - (watts / peakWatts) * chartHeight).toFixed(1);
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

  let sampledPath = '';
  let averagePath = '';
  let previousX: string | undefined;
  let previousHadAverage = false;
  for (const reading of data.value.readings) {
    const x = toX(reading.at);
    const hasAverage = reading.averagePowerWatts !== null;
    sampledPath += `${hasAverage ? 'L' : 'M'}${x},${toY(reading.powerWatts)}`;
    if (reading.averagePowerWatts !== null && previousX !== undefined) {
      const y = toY(reading.averagePowerWatts);
      averagePath += `${previousHadAverage ? `V${y}` : `M${previousX},${y}`}H${x}`;
    }
    previousX = x;
    previousHadAverage = hasAverage;
  }

  const offlinePeriods = data.value.offlinePeriods.map((period) => ({ ...toSpan(period), cause: period.cause }));
  return {
    sampledPath,
    averagePath,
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
        <div class="section-label">003 / charts</div>
        <h2 id="charts-title" class="display">power</h2>
        <div class="text-muted">watts drawn through the day, active stretches shaded, offline ones hatched</div>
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
            <path class="sampled-line" :d="chart.sampledPath" />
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
      <p v-if="chart && !chart.sampledPath" class="text-muted">no readings this day.</p>
      <ul v-else-if="chart" class="legend row gap-md text-muted">
        <li><span class="swatch swatch--average" />average from the energy counter</li>
        <li><span class="swatch swatch--sampled" />sampled each minute</li>
        <li><span class="swatch active-period" />active</li>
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
  background: repeating-linear-gradient(45deg, $rust 0 1.5px, transparent 1.5px 7px);
}

.offline-period--network_outage {
  background: repeating-linear-gradient(-45deg, $ink 0 1px, transparent 1px 7px);
}

.offline-period--unknown {
  background: repeating-linear-gradient(-45deg, $muted-light 0 1px, transparent 1px 7px);
}

.sampled-line,
.average-line {
  fill: none;
  stroke-linejoin: round;
  vector-effect: non-scaling-stroke;
}

.sampled-line {
  stroke: $muted-light;
  stroke-width: 1px;
}

.average-line {
  stroke: $ink;
  stroke-width: 1.5px;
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

.swatch--average,
.swatch--sampled {
  height: 0;
  border: 0;
}

.swatch--average {
  border-top: 1.5px solid $ink;
}

.swatch--sampled {
  border-top: 1px solid $muted-light;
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
