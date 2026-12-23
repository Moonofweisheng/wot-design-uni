<script setup lang="ts">
import { computed } from 'vue'
import { useData } from 'vitepress'

const { lang } = useData()
const english = computed(() => lang.value.startsWith('en'))
const noticeUrl = computed(() => english.value
  ? '/en-US/guide/end-of-maintenance.html'
  : '/guide/end-of-maintenance.html')
</script>

<template>
  <aside class="v1-maintenance-banner" :aria-label="english ? 'End of maintenance notice' : '停止维护公告'">
    <span class="message">{{ english ? 'Wot UI v1 is no longer maintained.' : 'Wot UI v1 已停止维护，请迁移至 Wot UI v2 或 Wot UI X。' }}</span>
    <a :href="noticeUrl">{{ english ? 'Migration options →' : '查看迁移指南 →' }}</a>
  </aside>
</template>

<style>
html:root {
  --vp-layout-top-height: 52px;
}

@media (max-width: 640px) {
  html:root {
    --vp-layout-top-height: 72px;
  }
}

@media (max-width: 360px) {
  html:root {
    --vp-layout-top-height: 88px;
  }
}
</style>

<style scoped>
.v1-maintenance-banner {
  position: fixed;
  z-index: 100;
  inset: 0 0 auto;
  height: var(--vp-layout-top-height);
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  align-content: center;
  justify-content: center;
  align-items: center;
  gap: 4px 14px;
  padding: 8px 16px;
  text-align: center;
  background: #fff3cd;
  color: #573500;
  font-size: 15px;
  line-height: 1.5;
  font-weight: 600;
}

.v1-maintenance-banner a {
  color: #573500;
  text-decoration: underline;
  text-underline-offset: 3px;
  white-space: nowrap;
}

.v1-maintenance-banner a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 3px;
}

.dark .v1-maintenance-banner {
  background: #382c19;
  color: #ffe0a3;
}

.dark .v1-maintenance-banner a {
  color: #ffe0a3;
}

@media (max-width: 640px) {
  .v1-maintenance-banner {
    font-size: 13px;
    gap: 2px 8px;
  }
}
</style>
