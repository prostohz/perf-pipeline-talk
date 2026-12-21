<script setup lang="ts">
defineProps<{ baselineOnly?: boolean }>();

// Медианы operationTimeMs в мс, исходная версия и итерация 18.
// Источник — runs/svgedit/2026-10-22T11-37-52-145Z-ef0a012e/report.json.
const rows: [scenario: string, from: number, to: number, delta: string][] = [
  ["Выделение", 37.717, 8.568, "-77,3%"],
  ["Перемещение", 49.867, 16.435, "-67,0%"],
  ["Дублирование", 89.878, 33.733, "-62,5%"],
  ["Группировка", 4.623, 3.855, "-16,6%"],
  ["Разгруппировка", 26.545, 4.242, "-84,0%"],
  ["Выравнивание влево", 49.26, 16.36, "-66,8%"],
  ["Заливка", 1.182, 0.877, "-25,8%"],
  ["Удаление", 2.215, 1.59, "-28,2%"],
  ["Отмена перемещения", 222.915, 75.51, "-66,1%"],
  ["Повтор перемещения", 211.735, 80.15, "-62,1%"],
];

function formatTime(ms: number) {
  return ms.toFixed(3).replace(".", ",");
}
</script>

<template>
  <table>
    <thead>
      <tr>
        <th>Сценарий</th>
        <th v-if="baselineOnly">Исходное время, мс</th>
        <template v-else>
          <th>Исходная, мс</th>
          <th>Финальная, мс</th>
          <th>Изменение</th>
        </template>
      </tr>
    </thead>
    <tbody>
      <tr v-for="[scenario, from, to, delta] in rows" :key="scenario">
        <td>{{ scenario }}</td>
        <td>{{ formatTime(from) }}</td>
        <template v-if="!baselineOnly">
          <td
            :class="delta.startsWith('-') ? 'positive' : 'negative'"
            :aria-label="
              (delta.startsWith('-') ? 'Улучшение: ' : 'Ухудшение: ') +
              formatTime(to) +
              ' мс'
            "
          >
            {{ formatTime(to) }}
          </td>
          <td :class="delta.startsWith('-') ? 'positive' : 'negative'">
            {{ delta.replace("-", "−") }}
          </td>
        </template>
      </tr>
    </tbody>
  </table>
</template>
