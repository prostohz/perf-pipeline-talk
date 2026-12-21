<template>
  <svg
    class="selection-frame-illustration"
    viewBox="0 0 827 154"
    width="827"
    height="154"
    role="img"
    aria-label="Слева круг без выделения. Справа тот же круг в синей пунктирной рамке."
  >
    <defs>
      <marker
        id="selection-frame-arrow"
        viewBox="0 0 10 10"
        refX="9"
        refY="5"
        markerWidth="7"
        markerHeight="7"
        orient="auto"
      >
        <path d="M 0 0 L 10 5 L 0 10 z" fill="var(--accent)" />
      </marker>
    </defs>
    <circle cx="214" cy="77" r="67.5" fill="var(--heading)" />
    <path
      d="M 328 77 H 499"
      fill="none"
      stroke="var(--accent)"
      stroke-width="2"
      marker-end="url(#selection-frame-arrow)"
    />
    <text
      x="413.5"
      y="60"
      style="fill: var(--accent); font-weight: var(--weight-lead)"
      text-anchor="middle"
    >
      Выделить
    </text>
    <circle cx="613" cy="77" r="67.5" fill="var(--heading)" />
    <rect class="editor-selection" x="541.5" y="5.5" width="143" height="143" />
  </svg>
</template>
