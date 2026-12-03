<script setup lang="ts">
/** 通用 ECharts 容器：初始化 / 更新 / resize / 销毁一体处理。 */
import { onBeforeUnmount, onMounted, ref, watch } from "vue";
import * as echarts from "echarts";

const props = defineProps<{
  option: Record<string, any>;
  height?: string;
}>();

const el = ref<HTMLDivElement>();
let chart: echarts.ECharts | null = null;

function render() {
  if (!el.value) return;
  if (!chart) chart = echarts.init(el.value);
  chart.setOption(props.option, true);
}

function resize() {
  chart?.resize();
}

onMounted(() => {
  render();
  window.addEventListener("resize", resize);
});

watch(
  () => props.option,
  () => render(),
  { deep: true }
);

onBeforeUnmount(() => {
  window.removeEventListener("resize", resize);
  chart?.dispose();
  chart = null;
});

defineExpose({ resize });
</script>

<template>
  <div ref="el" class="base-chart" :style="{ height: height || '100%' }"></div>
</template>

<style scoped>
.base-chart {
  width: 100%;
  min-height: 100px;
}
</style>
