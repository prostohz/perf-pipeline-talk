<script setup lang="ts">
const descent =
  "M 40 46 C 75 47 100 57 125 71 S 168 98 192 112 S 254 139 298 139";
const rejected = "C 378 139 413 56 493 56";
const landscape = "C 604 56 629 239 715 239 C 764 239 815 216 866 193";
</script>

<template>
  <svg
    class="hill-climbing"
    viewBox="0 0 868 296"
    width="868"
    height="296"
    role="img"
    text-anchor="middle"
    aria-label="Из локального минимума агент пробует две правки. Первую пайплайн отклоняет из-за роста целевой функции. Вторую агент делает на основе той же принятой версии и получает более низкое значение целевой функции."
  >
    <defs>
      <marker
        id="hill-step"
        viewBox="0 0 16 14"
        refX="12"
        refY="7"
        markerWidth="4.8"
        markerHeight="4.2"
        orient="auto"
      >
        <path d="M 0 0 L 16 7 L 0 14 Z" fill="var(--positive)" />
      </marker>
    </defs>
    <path
      :d="`${descent} ${rejected} ${landscape} V 296 H 0 V 45 Z`"
      fill="var(--surface)"
    />
    <path
      :d="`M 493 56 ${landscape}`"
      fill="none"
      stroke="var(--rule)"
      stroke-width="3"
    />
    <g class="positive">
      <g fill="none" stroke="currentColor" stroke-width="5">
        <path :d="descent" />
        <path
          d="M 316 140 C 457 144 529 239 692 239"
          marker-end="url(#hill-step)"
        />
      </g>
      <circle cx="125" cy="71" r="9" />
      <circle cx="192" cy="112" r="9" />
      <text x="298" y="193">Локальный минимум</text>
      <circle cx="715" cy="239" r="12" />
      <text x="715" y="282">Более быстрая версия</text>
    </g>
    <g class="negative">
      <path
        :d="`M 298 139 ${rejected}`"
        fill="none"
        stroke="currentColor"
        stroke-width="4"
        stroke-dasharray="9 7"
      />
      <g transform="translate(493 56)">
        <circle r="14" class="cross-background" />
        <path
          d="M -9 -9 L 9 9 M -9 9 L 9 -9"
          stroke="currentColor"
          stroke-width="5"
        />
      </g>
      <text x="493" y="25">Правку отклонили</text>
    </g>
    <circle cx="40" cy="46" r="9" />
    <text x="40" y="20">Старт</text>
    <circle class="positive" cx="298" cy="139" r="12" />
  </svg>
</template>

<style scoped>
.hill-climbing {
  font-size: var(--font-body);
  font-weight: var(--weight-graph);
  letter-spacing: -0.025em;
}
.hill-climbing text,
circle {
  fill: currentColor;
}
circle {
  stroke: var(--paper);
  stroke-width: 3;
}
.cross-background {
  fill: var(--paper);
}
</style>
