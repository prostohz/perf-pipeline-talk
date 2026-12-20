<template>
  <div class="editor-actions">
    <figure>
      <svg viewBox="0 0 270 174" aria-hidden="true">
        <rect x="55" y="60" width="68" height="68" fill="var(--square)" />
        <circle cx="181" cy="94" r="34" fill="var(--circle)" />
        <rect class="editor-selection" x="50" y="55" width="78" height="78" />
        <rect class="editor-selection" x="142" y="55" width="78" height="78" />
        <path
          transform="translate(206 116)"
          d="M0 0 39 23 21 26 31 45 21 50 12 30 0 43Z"
          fill="var(--heading)"
          stroke="var(--paper)"
          stroke-width="3.3"
          stroke-linejoin="round"
        />
      </svg>
      <figcaption>Выделить</figcaption>
    </figure>
    <figure>
      <svg viewBox="0 0 270 174" aria-hidden="true">
        <g
          fill="none"
          stroke="var(--muted)"
          stroke-opacity="0.8"
          stroke-width="2"
          stroke-dasharray="6 5"
        >
          <rect x="14" y="21" width="68" height="68" />
          <circle cx="140" cy="55" r="34" />
        </g>
        <path
          d="M186 30h17q23 0 23 23v13m-10-11 10 11 10-11"
          stroke="var(--accent)"
          stroke-width="3.4"
          stroke-linejoin="round"
          fill="none"
        />
        <rect x="92" y="82" width="68" height="68" fill="var(--square)" />
        <circle cx="218" cy="116" r="34" fill="var(--circle)" />
      </svg>
      <figcaption>Переместить</figcaption>
    </figure>
    <figure>
      <svg viewBox="0 0 270 174" aria-hidden="true" fill="var(--paint)">
        <rect x="45" y="82" width="68" height="68" />
        <circle cx="171" cy="116" r="34" />
        <ph-paint-bucket
          x="104"
          y="5"
          width="74"
          height="74"
          style="color: var(--heading)"
        />
      </svg>
      <figcaption>Изменить заливку</figcaption>
    </figure>
  </div>
</template>

<style scoped>
.editor-actions {
  --square: var(--muted);
  --circle: var(--heading);
  --paint: var(--accent);
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 28px;
  margin-bottom: auto;
  text-align: center;
}
figure > svg {
  width: 88%;
  margin-inline: auto;
}
figcaption {
  margin-top: var(--space-3);
  color: var(--heading);
  font-weight: var(--weight-lead);
  line-height: 1.25;
  letter-spacing: -0.025em;
}
</style>
