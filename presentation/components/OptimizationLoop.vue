<script setup lang="ts">
defineProps<{ stage: "manual" | "automated" | "agent" }>();

const steps = [
  { label: "Постановка задачи", x: 144 },
  { label: "Гипотеза", x: 412 },
  { label: "Правка", x: 598 },
  { label: "Проверка", x: 788 },
];
const arrows = [312, 512, 684];
const roles = {
  developer: "Разработчик",
  checks: "Автоматизация",
  agent: "AI-агент",
};
const groups = {
  manual: [{ role: "developer", left: 0, right: 868 }],
  automated: [
    { role: "developer", left: 0, right: arrows[2] },
    { role: "checks", left: arrows[2], right: 868 },
  ],
  agent: [
    { role: "developer", left: 0, right: arrows[0] },
    { role: "agent", left: arrows[0], right: arrows[2] },
    { role: "checks", left: arrows[2], right: 868 },
  ],
} as const;

const descriptions = {
  manual:
    "Разработчик ставит задачу, выдвигает гипотезу, меняет код и проверяет результат. Затем выбирает следующую гипотезу.",
  automated:
    "Разработчик ставит задачу, выдвигает гипотезу и меняет код. Тесты и замеры запускаются автоматически. По их результатам разработчик выбирает следующую гипотезу.",
  agent:
    "Разработчик ставит задачу. Агент выдвигает гипотезу и меняет код. Тесты и замеры запускаются автоматически. По их результатам агент выбирает следующую гипотезу.",
};
</script>

<template>
  <svg
    viewBox="0 0 868 254"
    width="868"
    height="254"
    text-anchor="middle"
    role="img"
    :aria-label="descriptions[stage]"
  >
    <g
      v-for="{ role, left, right } in groups[stage]"
      :key="role"
      :class="role"
      :transform="`translate(${(left + right) / 2} 0)`"
    >
      <g class="icon" transform="translate(-22 0) scale(0.6875)">
        <g v-if="role === 'developer'">
          <circle cx="32" cy="20" r="12" />
          <path d="M9 55C9 42 19 37 32 37S55 42 55 55Z" />
        </g>
        <g v-else-if="role === 'agent'">
          <path d="M32 9V17M5 30V40M59 30V40" />
          <circle cx="32" cy="6" r="3" />
          <rect x="10" y="17" width="44" height="36" rx="10" />
          <path stroke-width="4.5" d="M23 31V36M41 31V36" />
          <path d="M27 44H37" />
        </g>
        <g v-else>
          <path
            d="M27 6H37L39 12L42 13L48 10L54 16L51 22L52 25L58 27V37L52 39L51 42L54 48L48 54L42 51L39 52L37 58H27L25 52L22 51L16 54L10 48L13 42L12 39L6 37V27L12 25L13 22L10 16L16 10L22 13L25 12Z"
          />
          <path d="M22 32L29 39L42 25" />
        </g>
      </g>
      <text y="68">{{ roles[role] }}</text>
      <path
        :d="`M ${12 - (right - left) / 2} 101 v-9 q0 -8 8 -8 h${right - left - 40} q8 0 8 8 v9`"
      />
    </g>

    <g class="steps" transform="translate(0 133)">
      <text v-for="{ label, x } in steps" :key="label" :x="x" y="10">
        {{ label }}
      </text>
      <path
        v-for="x in arrows"
        :key="x"
        :transform="`translate(${x} 0)`"
        d="M -18 0 H 18 M 10 -8 L 18 0 L 10 8"
      />
    </g>

    <g class="feedback">
      <path d="M788 165V210Q788 223 775 223H726" />
      <path d="M474 223H425Q412 223 412 210V165M404 173L412 165L420 173" />
      <text x="600" y="231">Следующая попытка</text>
    </g>
  </svg>
</template>

<style scoped>
svg {
  color: var(--heading);
  font-weight: var(--weight-graph);
  letter-spacing: -0.025em;
  fill: none;
  stroke: currentColor;
  stroke-width: 2.5;
  stroke-linejoin: round;
  stroke-linecap: round;
}
svg text {
  stroke: none;
  fill: currentColor;
}
.icon {
  stroke-width: 3.5;
}
.checks {
  color: #405e6b;
}
.agent,
.feedback {
  color: var(--accent);
}
.steps {
  font-size: var(--font-subhead);
  font-weight: var(--weight-strong);
}
.steps path {
  color: var(--muted);
}
.feedback {
  font-size: var(--font-caption);
  font-weight: var(--weight-lead);
}
</style>
