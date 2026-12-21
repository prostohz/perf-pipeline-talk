<template>
  <svg
    class="scenario-times"
    viewBox="0 0 868 162"
    width="868"
    height="162"
    text-anchor="middle"
    role="img"
    aria-label="После одной и той же правки одни сценарии выполняются быстрее, другие — медленнее."
  >
    <text x="434" y="26">Время до правки</text>
    <path
      d="M434 48V152"
      stroke="var(--muted)"
      stroke-width="2.5"
      stroke-dasharray="5 5"
    />
    <g class="positive">
      <path class="arrow" d="M434 81H132m17 -17 -17 17 17 17" />
      <circle cx="434" cy="81" r="8" />
      <text x="216" y="130">Одни сценарии ускорились</text>
    </g>
    <g class="negative">
      <path class="arrow" d="M434 126H696m-17 -17 17 17 -17 17" />
      <circle cx="434" cy="126" r="8" />
      <text x="652" y="85">Другие замедлились</text>
    </g>
  </svg>
</template>

<style scoped>
.scenario-times {
  font-weight: var(--weight-strong);
  letter-spacing: -0.025em;
}
.scenario-times text {
  fill: currentColor;
}
.arrow {
  fill: none;
  stroke: currentColor;
  stroke-width: 5;
  stroke-linecap: round;
  stroke-linejoin: round;
}
circle {
  fill: var(--paper);
  stroke: currentColor;
  stroke-width: 4;
}
</style>
