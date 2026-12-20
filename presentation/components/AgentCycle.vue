<template>
  <svg
    class="agent-cycle"
    viewBox="0 0 868 373"
    width="868"
    height="373"
    role="img"
    text-anchor="middle"
    aria-label="После исходного замера агент выдвигает гипотезу и меняет копию кода. Пайплайн запускает тесты и замеры, затем оценивает улучшение. Если улучшение есть, принимаем правку и продолжаем с новой версией. Если улучшения нет, отклоняем правку и оставляем прежнюю версию."
  >
    <defs>
      <marker
        v-for="tone in ['ink', 'positive', 'negative']"
        :key="tone"
        :id="`cycle-arrow-${tone}`"
        viewBox="0 0 10 10"
        refX="9"
        refY="5"
        markerWidth="6"
        markerHeight="6"
        orient="auto"
      >
        <path d="M 0 0 L 10 5 L 0 10 z" :fill="`var(--${tone})`" />
      </marker>
    </defs>

    <g transform="translate(434 0)" marker-end="url(#cycle-arrow-ink)">
      <text y="27" font-weight="var(--weight-lead)">
        Замеры на исходной версии
      </text>
      <path class="arrow" d="M 0 44 V 70" />
      <text class="label accent" y="108">Агент</text>
      <text y="142">Выдвигает гипотезу</text>
      <text y="172">и меняет копию кода</text>
      <path class="arrow" d="M 0 191 V 228" />
      <text class="label accent" y="266">Пайплайн</text>
      <text y="300">Запускает тесты и замеры</text>
      <text y="330">Оценивает улучшение</text>
    </g>

    <g class="positive" marker-end="url(#cycle-arrow-positive)">
      <path class="arrow" d="M 292 322 H 248" />
      <text class="label" x="126" y="330">Улучшение есть</text>
      <path class="arrow" d="M 126 292 V 251" />
      <text class="label" x="126" y="201">Принимаем правку</text>
      <text x="126" y="233">Берём новую версию</text>
      <path class="arrow" d="M 126 163 V 118 Q 126 98 146 98 H 370" />
    </g>
    <g class="negative" marker-end="url(#cycle-arrow-negative)">
      <path class="arrow" d="M 576 322 H 620" />
      <text class="label" x="742" y="330">Улучшения нет</text>
      <path class="arrow" d="M 742 292 V 251" />
      <text class="label" x="742" y="201">Отклоняем правку</text>
      <text x="742" y="233">Оставляем прежнюю</text>
      <path class="arrow" d="M 742 163 V 118 Q 742 98 722 98 H 498" />
    </g>
  </svg>
</template>

<style scoped>
.agent-cycle {
  font-size: var(--font-body);
  letter-spacing: -0.025em;
}
.label {
  fill: currentColor;
  font-weight: var(--weight-strong);
}
.label.accent {
  font-size: var(--font-subhead);
}
.arrow {
  stroke: currentColor;
  stroke-width: 2.5;
  fill: none;
}
</style>
