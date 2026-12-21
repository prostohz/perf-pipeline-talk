<script setup lang="ts">
// Медианы operationTimeMs, мс. Источник — runs/svgedit/2026-10-22T11-37-52-145Z-ef0a012e/report.json.
const commands: [name: string, baseline: number, first: number][] = [
  ["Выделение", 37.7175, 16.1725],
  ["Перемещение", 49.8675, 43.5075],
  ["Дублирование", 89.8775, 75.215],
  ["Группировка", 4.6225, 4.015],
  ["Разгруппировка", 26.545, 11.7675],
  ["Выравнивание влево", 49.26, 45.2925],
  ["Заливка", 1.1825, 1.135],
  ["Удаление", 2.215, 2.1525],
  ["Отмена перемещения", 222.915, 217.4025],
  ["Повтор перемещения", 211.735, 210.4425],
];

function formatValue(value: number, digits = 4) {
  return value.toFixed(digits).replace(".", ",");
}

function percent(delta: number) {
  return (
    (delta < 0 ? "−" : "+") + Math.abs(delta).toFixed(1).replace(".", ",") + "%"
  );
}

const rows = commands.map(([name, baseline, first]) => ({
  name,
  baseline,
  first,
  delta: 100 * (first / baseline - 1),
  title: `${name} · ${formatValue(baseline)} → ${formatValue(first)} мс`,
}));
const [selection] = rows;

const height = 376;
const headerHeight = 40;
const rowHeight = (height - headerHeight) / rows.length;
const zero = 432;
const pixelsPerPercent = 3.25;
</script>

<template>
  <div class="iteration-result">
    <div class="result-summary">
      <p>{{ selection.name }}</p>
      <p class="result-delta positive">{{ percent(selection.delta) }}</p>
      <p>
        {{ formatValue(selection.baseline, 1) }} мс →
        {{ formatValue(selection.first, 1) }} мс
      </p>
    </div>
    <svg
      width="568"
      :height="height"
      :viewBox="`0 0 568 ${height}`"
      role="img"
      aria-label="По сравнению с исходной версией все десять сценариев ускорились."
    >
      <rect width="568" :height="headerHeight" fill="var(--surface)" />
      <g font-weight="var(--weight-strong)">
        <text x="8" y="28">Сценарий</text>
        <text x="560" y="28" text-anchor="end">Изменение медианы времени</text>
      </g>
      <g
        v-for="({ name, delta, title }, index) in rows"
        :key="name"
        :transform="`translate(0 ${headerHeight + index * rowHeight})`"
        font-size="var(--font-caption)"
        :style="{ color: delta < 0 ? 'var(--positive)' : 'var(--negative)' }"
      >
        <title>{{ title }}</title>
        <rect width="568" :height="rowHeight" fill="transparent" />
        <text x="8" y="24">{{ name }}</text>
        <rect
          :x="zero + Math.min(delta, 0) * pixelsPerPercent"
          y="10"
          :width="Math.abs(delta) * pixelsPerPercent"
          height="14"
          fill="currentColor"
        />
        <text
          x="560"
          y="24"
          text-anchor="end"
          style="fill: currentColor; font-weight: var(--weight-graph)"
        >
          {{ percent(delta) }}
        </text>
      </g>
      <line
        :x1="zero"
        :y1="headerHeight"
        :x2="zero"
        :y2="height"
        stroke="var(--muted)"
        stroke-width="1"
      />
    </svg>
  </div>
</template>

<style scoped>
.iteration-result {
  display: grid;
  grid-template-columns: var(--wide-label-width) minmax(0, 1fr);
  min-height: 0;
  gap: var(--column-gap);
  align-items: center;
  letter-spacing: -0.025em;
}
</style>
