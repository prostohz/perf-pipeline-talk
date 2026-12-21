<script setup lang="ts">
// runs/svgedit/2026-10-22T11-37-52-145Z-ef0a012e/report.json
// Изменение целевой функции относительно последней принятой версии.
const hypotheses: Record<number, [hypothesis: string, delta: string]> = {
  1: ["Читать границы фигур до добавления рамок", "−17,3%"],
  2: ["Обновлять рамки после перемещения всех фигур", "−10,6%"],
  3: ["Сохранить ссылки на пункты контекстного меню", "−3,0%"],
  4: ["Использовать живые коллекции элементов панели", "−11,2%"],
  5: ["Проверять стиль перед изменением видимости", "+0,6%"],
  6: ["Заменить обход соседей проверкой родителя", "−2,4%"],
  7: ["Отдельно обрабатывать пустой список трансформаций", "−7,1%"],
  8: ["Не копировать результат умножения матриц", "+1,0%"],
  9: ["Умножать матрицы без промежуточных объектов", "−3,6%"],
  10: ["Вычислять матрицу предков только при необходимости", "−2,0%"],
  11: ["Обойтись без SVGMatrix для фигур без трансформаций", "−4,7%"],
  12: ["Проверять через Set, выделена ли фигура", "+1,9%"],
  13: ["Проверять класс disabled у пунктов меню", "+0,7%"],
  14: ["Обрабатывать одну трансформацию без массива", "+0,5%"],
  15: ["Хранить индекс первой свободной рамки", "−5,4%"],
  16: ["Обновлять маркеры рамки при показе", "−2,2%"],
  17: ["Пропускать чтение угла при смене заливки", "−6,8%"],
  18: ["Отложить чтение границ через getBBox", "−1,2%"],
  19: ["Повторно использовать список трансформаций", "+0,2%"],
  20: ["Сохранить позиции соседей перед дублированием", "−0,3%"],
};

// Решения из отчёта. На итерации 20 снижение на 0,3% не достигло порога.
const versions = [
  { id: 1 },
  { id: 2 },
  { id: 3 },
  { id: 4, rejected: [5] },
  { id: 6 },
  { id: 7, rejected: [8] },
  { id: 9 },
  { id: 10 },
  { id: 11, rejected: [12, 13, 14] },
  { id: 15 },
  { id: 16 },
  { id: 17 },
  { id: 18, rejected: [19, 20] },
];

const perRow = 10;
const step = 74;
const row = (id: number) => Math.floor((id - 1) / perRow);
const x = (id: number) => 65 + ((id - 1) % perRow) * step;
const y = (id: number) => 60 + row(id) * 160;

function arc(from: number, to: number, bend: number) {
  return `M${from} 0 C${from} ${bend} ${to} ${bend} ${to} 0`;
}

const branches = versions.map(({ id, rejected = [] }, i) => {
  const next = versions[i + 1]?.id;
  let link = "";
  if (next && row(id) === row(next)) {
    const span = next - id;
    link = span === 1 ? `M0 0 H${step}` : arc(0, span * step, -40 - span * 14);
  }
  return {
    id,
    link,
    rejected: rejected.map((number, j) => {
      // Разводим начала вложенных дуг по нижнему краю одного круга.
      const start = ((rejected.length - 1) / 2 - j) * 15;
      const offset = x(number) - x(id);
      return { id: number, offset, link: arc(start, offset, 56 + j * 28) };
    }),
  };
});
</script>

<template>
  <svg
    class="version-chain"
    viewBox="0 0 796 312"
    width="796"
    height="312"
    role="img"
    text-anchor="middle"
    aria-label="Каждую правку сравнивали с последней принятой версией. Пайплайн принял 13 из 20 правок. На основе версии 4 отклонили правку 5, версии 7 — правку 8, версии 11 — правки 12–14, версии 18 — правки 19 и 20."
  >
    <g fill="var(--positive)">
      <template v-for="offset in [38, 49, 60]" :key="offset">
        <circle :cx="x(perRow) + offset" :cy="y(perRow)" r="2.7" />
        <circle :cx="x(perRow + 1) - offset" :cy="y(perRow + 1)" r="2.7" />
      </template>
    </g>
    <g
      v-for="{ id, link, rejected } in branches"
      :key="id"
      :transform="`translate(${x(id)} ${y(id)})`"
    >
      <path v-if="link" :d="link" />
      <path
        v-for="child in rejected"
        :key="child.id"
        class="rejected"
        :d="child.link"
      />
      <g class="positive">
        <title>{{ hypotheses[id].join(" · ") }}</title>
        <circle r="24" />
        <text y="8">{{ id }}</text>
      </g>
      <g v-for="child in rejected" :key="`node-${child.id}`" class="negative">
        <title>{{ hypotheses[child.id].join(" · ") }}</title>
        <circle :cx="child.offset" r="24" />
        <text :x="child.offset" y="8">{{ child.id }}</text>
      </g>
    </g>
  </svg>
</template>

<style scoped>
.version-chain {
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.025em;
  font-weight: var(--weight-graph);
}
.version-chain text {
  font-size: var(--font-body);
  fill: var(--paper);
}
.positive circle,
.negative circle {
  fill: currentColor;
  stroke: currentColor;
  stroke-width: 2.5;
}
.negative circle {
  fill: var(--paper);
}
.negative text {
  fill: currentColor;
}
path {
  stroke: var(--positive);
  stroke-width: 4.5;
  stroke-linecap: round;
  fill: none;
}
.rejected {
  stroke: var(--negative);
  stroke-width: 3;
  stroke-opacity: 0.9;
  stroke-dasharray: 6 6;
}
</style>
