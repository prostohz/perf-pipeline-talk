<template>
  <section class="deck">
    <slot />
    <div class="content">
      <slot name="content" />
    </div>
    <SlideCurrentNo class="page-number" />
  </section>
</template>
