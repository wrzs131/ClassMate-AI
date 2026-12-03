<script setup lang="ts">
/** 大屏指标卡片：数值 + 单位 + 标签，强调色可配。 */
defineProps<{
  label: string;
  value: string | number;
  unit?: string;
  accent?: string;
}>();
</script>

<template>
  <div class="metric-card" :style="{ '--accent': accent || '#38bdf8' }">
    <div class="metric-value">
      <span>{{ value }}</span>
      <em v-if="unit">{{ unit }}</em>
    </div>
    <div class="metric-label">{{ label }}</div>
  </div>
</template>

<style scoped>
.metric-card {
  position: relative;
  background: linear-gradient(160deg, rgba(30, 58, 95, 0.55), rgba(13, 25, 48, 0.85));
  border: 1px solid rgba(56, 189, 248, 0.28);
  border-radius: 12px;
  padding: 14px 18px 12px;
  overflow: hidden;
}

.metric-card::before {
  content: "";
  position: absolute;
  inset: 0 auto 0 0;
  width: 3px;
  background: var(--accent);
  box-shadow: 0 0 12px var(--accent);
}

.metric-value {
  display: flex;
  align-items: baseline;
  gap: 4px;
  color: #fff;
}

.metric-value span {
  font-size: 30px;
  font-weight: 700;
  font-family: "DIN Alternate", "Consolas", monospace;
  text-shadow: 0 0 14px var(--accent);
}

.metric-value em {
  font-style: normal;
  font-size: 12px;
  color: rgba(148, 197, 255, 0.85);
}

.metric-label {
  margin-top: 4px;
  font-size: 13px;
  color: rgba(148, 197, 255, 0.75);
  letter-spacing: 2px;
}
</style>
