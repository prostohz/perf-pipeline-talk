<template>
  <div class="examples">
    <div class="example">
      <svg viewBox="0 0 178 116" aria-hidden="true">
        <g class="thin">
          <path
            d="M28 25L89 14M28 25L89 58M28 25L89 102M28 58L89 14M28 58H89M28 58L89 102M28 91L89 14M28 91L89 58M28 91L89 102M89 14L150 38M89 14L150 78M89 58L150 38M89 58L150 78M89 102L150 38M89 102L150 78"
          />
        </g>
        <path class="highlight" d="M28 58L89 14L150 38M28 91L89 58L150 38" />
        <g class="hollow">
          <circle cx="28" cy="25" r="8" />
          <circle cx="28" cy="58" r="8" />
          <circle cx="28" cy="91" r="8" />
          <circle cx="89" cy="14" r="9" />
          <circle cx="89" cy="58" r="9" />
          <circle cx="89" cy="102" r="9" />
          <circle cx="150" cy="78" r="10" />
        </g>
        <circle cx="150" cy="38" r="10" class="solid" />
      </svg>
      <p>Улучшить языковую модель, меняя код обучения</p>
      <a
        href="https://github.com/karpathy/autoresearch"
        target="_blank"
        rel="noopener noreferrer"
        >autoresearch<br />Андрея Карпатого</a
      >
    </div>
    <div class="example">
      <svg
        viewBox="0 0 178 116"
        role="img"
        aria-label="Из двух версий кода выбрали одну и на её основе создали ещё три."
      >
        <path
          d="M28 67C59 67 54 97 88 97M88 48C120 48 117 84 151 84M88 48H151"
        />
        <path class="highlight" d="M28 67C57 67 56 48 88 48S118 13 151 13" />
        <g class="hollow">
          <circle cx="28" cy="67" r="20" />
          <circle cx="88" cy="97" r="8" />
          <circle cx="151" cy="84" r="8" />
          <circle cx="151" cy="48" r="8" />
        </g>
        <g class="solid">
          <circle cx="88" cy="48" r="8" />
          <circle cx="151" cy="13" r="10" />
        </g>
        <path d="M24 60L17 67L24 74M32 60L39 67L32 74" />
      </svg>
      <p>Сравнить алгоритмы и доработать лучшие варианты</p>
      <a
        href="https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/"
        target="_blank"
        rel="noopener noreferrer"
        >AlphaEvolve<br />от Google DeepMind</a
      >
    </div>
    <div class="example">
      <svg viewBox="0 0 178 116" aria-hidden="true">
        <path d="M11 22H167M11 58H167M11 94H167" />
        <path class="highlight" d="M82 22V58M135 58V94" />
        <g class="hollow">
          <rect x="27" y="10" width="24" height="24" rx="2" />
          <rect x="27" y="82" width="24" height="24" rx="2" />
          <path d="M34 16V28M44 16V28M34 22H44M34 88V100M44 88V100M34 94H44" />
        </g>
        <g class="solid">
          <circle cx="82" cy="22" r="4" />
          <circle cx="135" cy="58" r="4" />
        </g>
        <g class="highlight">
          <circle cx="82" cy="58" r="10" />
          <circle cx="135" cy="94" r="10" />
          <path d="M82 48V68M135 84V104" />
        </g>
      </svg>
      <p>Сохранить результат, сократив число операций и кубитов</p>
      <a
        href="https://arxiv.org/abs/2610.22367"
        target="_blank"
        rel="noopener noreferrer"
        >Поиск квантовых<br />схем с помощью LLM</a
      >
    </div>
  </div>
</template>

<style scoped>
.examples {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: var(--space-6);
  margin-block: auto;
  padding-bottom: var(--space-4);
  text-align: center;
}
.example {
  display: grid;
  grid-template-rows: 116px 140px auto;
  gap: 18px;
  justify-items: center;
  font-weight: var(--weight-lead);
  line-height: 1.28;
  letter-spacing: -0.025em;
  color: var(--heading);
}
.example p {
  align-self: center;
}
.example a {
  font-size: var(--font-caption);
  font-weight: 550;
  line-height: 1.35;
}
.example svg {
  width: 100%;
  height: 100%;
  stroke: var(--heading);
  fill: none;
  stroke-width: 2.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.thin {
  stroke: var(--muted);
  stroke-opacity: 0.62;
  stroke-width: 1.7;
}
.hollow {
  fill: var(--paper);
}
.highlight {
  stroke: var(--accent);
  stroke-width: 3.7;
}
.solid {
  fill: var(--accent);
  stroke: var(--accent);
}
</style>
