<script setup lang="ts">
defineProps<{ count: number }>();

const limitations = [
  "Неполная гарантия совместимости",
  "Ограниченный набор сценариев",
  "Равные веса сценариев",
  "Единственная метрика",
];
</script>

<template>
  <ul class="limitations">
    <li
      v-for="(text, i) in limitations.slice(0, count)"
      :key="text"
      :class="{ accent: i === count - 1 }"
    >
      {{ text }}
    </li>
  </ul>
</template>
