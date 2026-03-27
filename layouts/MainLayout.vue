<template>
  <div class="slidev-layout default main-layout">
    <div class="slide-border"/>
    <div class="slide-content">
      <slot/>
    </div>
  </div>
</template>

<style scoped>
.main-layout {
  position: relative;
  overflow: hidden;
}

.slide-border {
  position: absolute;
  inset: 0;
  border: 1px solid rgba(255, 255, 255, 0.04);
  border-radius: 0;
  pointer-events: none;
  z-index: 1;
}

.slide-content {
  position: relative;
  padding: 0.75rem 1.25rem;
  height: 100%;
  z-index: 2;
}
</style>
