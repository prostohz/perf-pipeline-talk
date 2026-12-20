<script setup lang="ts">
// runs/svgedit/2026-10-22T11-37-52-145Z-ef0a012e/report.json
// Сначала исходная версия, затем последняя принятая версия после каждой попытки.
const costs = [
  1, 0.827, 0.7394, 0.7173, 0.6367, 0.6367, 0.6212, 0.5774, 0.5774, 0.5567,
  0.5457, 0.5199, 0.5199, 0.5199, 0.5199, 0.4921, 0.4815, 0.4487, 0.4435,
  0.4435, 0.4435,
];
const last = costs.length - 1;
const isRejected = (i: number) => i > 0 && costs[i] === costs[i - 1];
const plot = { left: 40, top: 15, right: 820, bottom: 330 };
const x = (i: number) => plot.left + (i / last) * (plot.right - plot.left);
const y = (value: number) =>
  plot.top + ((1 - value) / 0.6) * (plot.bottom - plot.top);

// Монотонная кубическая интерполяция сохраняет горизонтальные участки.
const heights = costs.map(y);
const slopes = heights.map((height, i) => {
  if (i === 0) return heights[1] - height;
  if (i === last) return height - heights[i - 1];
  const before = height - heights[i - 1];
  const after = heights[i + 1] - height;
  return before * after > 0 ? (2 * before * after) / (before + after) : 0;
});
const dx = (x(1) - x(0)) / 3;
let curve = `M ${x(0)} ${heights[0]}`;
for (let i = 1; i <= last; i++) {
  curve += ` C ${x(i - 1) + dx} ${heights[i - 1] + slopes[i - 1] / 3}`;
  curve += ` ${x(i) - dx} ${heights[i] - slopes[i] / 3} ${x(i)} ${heights[i]}`;
}
</script>

<template>
  <svg
    viewBox="0 0 844 373"
    width="844"
    height="373"
    role="img"
    aria-label="За 20 итераций пайплайн принял 13 правок. Целевая функция снизилась на 55,6%."
    style="font-size: var(--font-caption); letter-spacing: -0.02em"
  >
    <defs>
      <linearGradient id="cost-area" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="var(--positive)" stop-opacity=".32" />
        <stop offset="100%" stop-color="var(--positive)" stop-opacity=".05" />
      </linearGradient>
    </defs>

    <text
      v-for="tick in [1, 0.8, 0.6, 0.4]"
      :key="tick"
      x="28"
      :y="y(tick) + 6"
      text-anchor="end"
      style="fill: var(--muted)"
    >
      {{ tick.toFixed(1).replace(".", ",") }}
    </text>
    <text
      v-for="i in [0, 5, 10, 15, last]"
      :key="i"
      :x="x(i)"
      :y="plot.bottom + 35"
      text-anchor="middle"
      style="fill: var(--muted)"
    >
      {{ i || "Старт" }}
    </text>

    <path
      :d="`${curve} V ${plot.bottom} H ${plot.left} Z`"
      fill="url(#cost-area)"
    />
    <path
      :d="curve"
      fill="none"
      stroke="var(--positive)"
      stroke-width="8"
      stroke-linejoin="round"
    />
    <g class="iterations">
      <circle
        v-for="(cost, i) in costs"
        :key="i"
        :cx="x(i)"
        :cy="y(cost)"
        r="7.5"
        :class="{ baseline: i === 0, rejected: isRejected(i) }"
      />
    </g>
  </svg>
</template>

<style scoped>
circle {
  fill: var(--positive);
  stroke: var(--paper);
  stroke-width: 2;
}
.baseline {
  fill: var(--muted);
}
.rejected {
  fill: var(--paper);
  stroke: var(--positive);
  stroke-width: 3;
}
</style>
