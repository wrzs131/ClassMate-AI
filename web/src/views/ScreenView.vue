<script setup lang="ts">
/** 学情可视化大屏：1920×1080 设计稿等比缩放 + SSE 实时刷新。 */
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from "vue";
import { ElMessage } from "element-plus";
import { api, getApiBase, getToken } from "../api";
import BaseChart from "../components/BaseChart.vue";
import MetricCard from "../components/MetricCard.vue";
import Knowledge3D from "../components/Knowledge3D.vue";

type SessionItem = {
  id: string;
  class_code: string;
  lesson_title?: string;
  status: string;
  created_at: number;
};

type Dash = {
  student_count: number;
  submissions: number;
  average: number;
  quizzes: { id: string; status: string; stats: { attempts: number; average: number } }[];
  kp_mastery: { kp: string; average: number; samples: number }[];
  error_counts: Record<string, number>;
  recent: { student: string; percent: number; created_at: number }[];
};

type ScreenStats = {
  class_code: string;
  distribution: { labels: string[]; counts: number[] };
  trend: { student: string; percent: number; running_avg: number; created_at: number }[];
  wrong_items: { stem: string; kp: string; difficulty: string; correct_rate: number; answered: number }[];
};

const DESIGN_W = 1920;
const DESIGN_H = 1080;

const sessions = ref<SessionItem[]>([]);
const activeId = ref("");
const dash = ref<Dash | null>(null);
const stats = ref<ScreenStats | null>(null);
const loading = ref(false);
const live = ref(false); // SSE 连接状态
const range = ref<"all" | "today" | "7d">("all");
const updatedAt = ref("");
const show3d = ref(false);
const selectedKp = ref<string | null>(null);
const fullscreen = ref(false);

const viewport = ref<HTMLElement>();
const scale = ref(1);
let resizeObserver: ResizeObserver | null = null;
let es: EventSource | null = null;
let pollTimer: number | null = null;
let lastSeq = -1;
let refreshTimer: number | null = null;

const axisText = "rgba(148, 197, 255, 0.75)";
const splitLine = "rgba(56, 189, 248, 0.12)";

const sessionLabel = computed(() => {
  const item = sessions.value.find((s) => s.id === activeId.value);
  if (!item) return "未选择课堂";
  return `${item.lesson_title || "课堂"} · 码 ${item.class_code}`;
});

/* ---------- 数据加载 ---------- */

async function loadAll() {
  if (!activeId.value) return;
  loading.value = true;
  try {
    const [d, s] = await Promise.all([
      api.dashboard(activeId.value),
      api.screenStats(activeId.value).catch(() => null),
    ]);
    dash.value = d;
    stats.value = s;
    updatedAt.value = new Date().toLocaleTimeString("zh-CN", { hour12: false });
  } catch (err: any) {
    ElMessage.warning(err?.message || "大屏数据加载失败");
  } finally {
    loading.value = false;
  }
}

/** SSE 事件触发的节流刷新：2 秒内合并为一次。 */
function scheduleRefresh() {
  if (refreshTimer) return;
  refreshTimer = window.setTimeout(() => {
    refreshTimer = null;
    loadAll();
  }, 2000);
}

function connectSSE() {
  if (es) {
    es.close();
    es = null;
  }
  if (!activeId.value) return;
  lastSeq = -1;
  live.value = false;
  const url = `${getApiBase()}/classroom/${activeId.value}/stream?token=${encodeURIComponent(getToken())}`;
  es = new EventSource(url);
  es.onopen = () => {
    live.value = true;
  };
  es.onmessage = (evt) => {
    try {
      const event = JSON.parse(evt.data);
      const seq = Number(event.seq ?? 0);
      if (lastSeq < 0) {
        lastSeq = seq; // 首批为历史重放，只记录游标不刷新
        return;
      }
      if (seq > lastSeq) {
        lastSeq = seq;
        scheduleRefresh();
      }
    } catch {
      /* 忽略无法解析的行 */
    }
  };
  es.onerror = () => {
    live.value = false;
    if (!pollTimer) pollTimer = window.setInterval(loadAll, 15000); // SSE 断开时降级为轮询
  };
}

async function loadSessions() {
  try {
    const res = await api.listSessions();
    sessions.value = res.sessions || [];
    if (!activeId.value && sessions.value.length) activeId.value = sessions.value[0].id;
  } catch (err: any) {
    ElMessage.error(err?.message || "课堂列表加载失败");
  }
}

function switchSession() {
  dash.value = null;
  stats.value = null;
  loadAll();
  connectSSE();
}

/* ---------- 1920×1080 等比缩放 ---------- */

function fit() {
  const el = viewport.value;
  if (!el) return;
  scale.value = Math.min(el.clientWidth / DESIGN_W, el.clientHeight / DESIGN_H);
}

/* ---------- 放大 / 全屏 ---------- */

function onFullscreenChange() {
  // 原生全屏被 Esc 退出时同步状态
  if (!document.fullscreenElement && fullscreen.value) fullscreen.value = false;
}

function onKeydown(evt: KeyboardEvent) {
  if (evt.key === "Escape" && fullscreen.value) fullscreen.value = false;
}

async function toggleFullscreen() {
  fullscreen.value = !fullscreen.value;
  try {
    if (fullscreen.value) {
      await viewport.value?.requestFullscreen?.();
    } else if (document.fullscreenElement) {
      await document.exitFullscreen();
    }
  } catch {
    /* 浏览器拒绝时仍使用 CSS fixed 全屏兜底 */
  }
  await nextTick();
  fit();
}

/* ---------- 时间筛选 ---------- */

const filteredTrend = computed(() => {
  const points = stats.value?.trend || [];
  if (range.value === "all") return points;
  const now = Date.now();
  const span = range.value === "today" ? 24 * 3600e3 : 7 * 24 * 3600e3;
  return points.filter((p) => now - p.created_at <= span);
});

/* ---------- 图表配置 ---------- */

const distributionOption = computed(() => ({
  grid: { left: 50, right: 20, top: 40, bottom: 34 },
  tooltip: { trigger: "axis" },
  xAxis: {
    type: "category",
    data: stats.value?.distribution.labels || [],
    axisLine: { lineStyle: { color: "rgba(56,189,248,0.4)" } },
    axisLabel: { color: axisText },
  },
  yAxis: {
    type: "value",
    minInterval: 1,
    axisLabel: { color: axisText },
    splitLine: { lineStyle: { color: splitLine } },
  },
  series: [
    {
      type: "bar",
      data: stats.value?.distribution.counts || [],
      barWidth: 34,
      itemStyle: {
        borderRadius: [6, 6, 0, 0],
        color: {
          type: "linear",
          x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: "#38bdf8" },
            { offset: 1, color: "#1d4ed8" },
          ],
        },
      },
      label: { show: true, position: "top", color: "#e0f2fe" },
    },
  ],
}));

const kpOption = computed(() => {
  const rows = (dash.value?.kp_mastery || []).slice(0, 8).reverse();
  return {
    grid: { left: 110, right: 40, top: 16, bottom: 28 },
    tooltip: { formatter: (p: any) => `${p.name}：${p.value}%` },
    xAxis: {
      type: "value",
      max: 100,
      axisLabel: { color: axisText, formatter: "{value}%" },
      splitLine: { lineStyle: { color: splitLine } },
    },
    yAxis: {
      type: "category",
      data: rows.map((r) => r.kp),
      axisLine: { lineStyle: { color: "rgba(56,189,248,0.4)" } },
      axisLabel: { color: axisText, width: 90, overflow: "truncate" },
    },
    series: [
      {
        type: "bar",
        data: rows.map((r) => Math.round(r.average * 100)),
        barWidth: 14,
        itemStyle: {
          borderRadius: [0, 7, 7, 0],
          color: {
            type: "linear",
            x: 0, y: 0, x2: 1, y2: 0,
            colorStops: [
              { offset: 0, color: "#0ea5e9" },
              { offset: 1, color: "#34d399" },
            ],
          },
        },
        label: { show: true, position: "right", color: "#e0f2fe", formatter: "{c}%" },
      },
    ],
  };
});

const trendOption = computed(() => {
  const points = filteredTrend.value;
  return {
    grid: { left: 50, right: 24, top: 44, bottom: 40 },
    tooltip: { trigger: "axis" },
    legend: { textStyle: { color: axisText }, top: 6, right: 10 },
    xAxis: {
      type: "category",
      data: points.map((p, idx) => `#${idx + 1} ${p.student}`),
      axisLine: { lineStyle: { color: "rgba(56,189,248,0.4)" } },
      axisLabel: { color: axisText, interval: 0, rotate: points.length > 12 ? 30 : 0 },
    },
    yAxis: {
      type: "value",
      max: 100,
      axisLabel: { color: axisText, formatter: "{value}%" },
      splitLine: { lineStyle: { color: splitLine } },
    },
    series: [
      {
        name: "单次得分率",
        type: "bar",
        data: points.map((p) => p.percent),
        barWidth: 12,
        itemStyle: { borderRadius: [4, 4, 0, 0], color: "rgba(56,189,248,0.55)" },
      },
      {
        name: "累计平均",
        type: "line",
        smooth: true,
        symbolSize: 6,
        data: points.map((p) => p.running_avg),
        lineStyle: { color: "#fbbf24", width: 2.5 },
        itemStyle: { color: "#fbbf24" },
        areaStyle: {
          color: {
            type: "linear",
            x: 0, y: 0, x2: 0, y2: 1,
            colorStops: [
              { offset: 0, color: "rgba(251,191,36,0.25)" },
              { offset: 1, color: "rgba(251,191,36,0)" },
            ],
          },
        },
      },
    ],
  };
});

const errorOption = computed(() => {
  const entries = Object.entries(dash.value?.error_counts || {});
  const palette = ["#f87171", "#fbbf24", "#a78bfa", "#34d399", "#38bdf8", "#fb923c"];
  return {
    tooltip: { formatter: "{b}：{c} 次（{d}%）" },
    legend: { textStyle: { color: axisText }, bottom: 4, type: "scroll" },
    series: [
      {
        type: "pie",
        radius: ["42%", "68%"],
        center: ["50%", "44%"],
        data: entries.map(([name, value], idx) => ({
          name,
          value,
          itemStyle: { color: palette[idx % palette.length] },
        })),
        label: { color: axisText, formatter: "{b} {c}" },
        labelLine: { lineStyle: { color: "rgba(56,189,248,0.4)" } },
      },
    ],
  };
});

const wrongOption = computed(() => {
  const all = stats.value?.wrong_items || [];
  const rows = (selectedKp.value ? all.filter((r) => r.kp === selectedKp.value) : all)
    .slice()
    .reverse();
  return {
    grid: { left: 60, right: 52, top: 16, bottom: 28 },
    tooltip: {
      formatter: (p: any) => {
        const item = rows[p.dataIndex];
        return `${item.stem}<br/>知识点：${item.kp} · ${item.difficulty}<br/>正确率 ${item.correct_rate}%（${item.answered} 人作答）`;
      },
    },
    xAxis: {
      type: "value",
      max: 100,
      axisLabel: { color: axisText, formatter: "{value}%" },
      splitLine: { lineStyle: { color: splitLine } },
    },
    yAxis: {
      type: "category",
      data: rows.map((r) => `${r.stem.slice(0, 10)}…`),
      axisLabel: { color: axisText },
    },
    series: [
      {
        type: "bar",
        data: rows.map((r) => r.correct_rate),
        barWidth: 12,
        itemStyle: {
          borderRadius: [0, 7, 7, 0],
          color: {
            type: "linear",
            x: 0, y: 0, x2: 1, y2: 0,
            colorStops: [
              { offset: 0, color: "#dc2626" },
              { offset: 1, color: "#fb923c" },
            ],
          },
        },
        label: { show: true, position: "right", color: "#fecaca", formatter: "{c}%" },
      },
    ],
  };
});

const quizCount = computed(() => dash.value?.quizzes?.length || 0);

const kp3dPoints = computed(() =>
  (dash.value?.kp_mastery || []).map((r) => ({ kp: r.kp, value: Math.round(r.average * 100) }))
);

function on3dSelect(kp: string | null) {
  selectedKp.value = kp;
}

const feed = computed(() => dash.value?.recent || []);

function fmtTime(ms: number) {
  if (!ms) return "";
  return new Date(ms).toLocaleTimeString("zh-CN", { hour12: false, month: "2-digit", day: "2-digit" });
}

function statusText(status: string) {
  return status === "active" ? "进行中" : status === "finished" ? "已结束" : status;
}

onMounted(async () => {
  fit();
  resizeObserver = new ResizeObserver(fit);
  if (viewport.value) resizeObserver.observe(viewport.value);
  document.addEventListener("fullscreenchange", onFullscreenChange);
  window.addEventListener("keydown", onKeydown);
  await loadSessions();
  await loadAll();
  connectSSE();
});

onBeforeUnmount(() => {
  resizeObserver?.disconnect();
  resizeObserver = null;
  document.removeEventListener("fullscreenchange", onFullscreenChange);
  window.removeEventListener("keydown", onKeydown);
  if (document.fullscreenElement) document.exitFullscreen().catch(() => {});
  if (es) es.close();
  es = null;
  if (pollTimer) window.clearInterval(pollTimer);
  if (refreshTimer) window.clearTimeout(refreshTimer);
});
</script>

<template>
  <div ref="viewport" class="screen-viewport">
    <div class="stage" :style="{ transform: `scale(${scale})` }">
      <header class="screen-head">
        <div class="head-side left">
          <el-select
            v-model="activeId"
            size="small"
            class="session-select"
            @change="switchSession"
          >
            <el-option
              v-for="item in sessions"
              :key="item.id"
              :value="item.id"
              :label="`${item.lesson_title || '课堂'}（${item.class_code}·${statusText(item.status)}）`"
            />
          </el-select>
        </div>
        <h1 class="screen-title">课堂学情可视化大屏</h1>
        <div class="head-side right">
          <span class="live-dot" :class="{ on: live }"></span>
          <span class="live-text">{{ live ? "实时推送中" : "轮询模式" }}</span>
          <button
            class="range-btn"
            :class="{ active: show3d }"
            @click="show3d = !show3d"
          >
            {{ show3d ? "3D 视图开" : "3D 视图关" }}
          </button>
          <button
            v-for="item in [
              { key: 'all', label: '全部' },
              { key: 'today', label: '今天' },
              { key: '7d', label: '近7天' },
            ]"
            :key="item.key"
            class="range-btn"
            :class="{ active: range === item.key }"
            @click="range = item.key as any"
          >
            {{ item.label }}
          </button>
          <button class="range-btn zoom-btn" :class="{ active: fullscreen }" @click="toggleFullscreen">
            {{ fullscreen ? "还原" : "放大 ⛶" }}
          </button>
        </div>
      </header>

      <section class="kpi-row">
        <MetricCard label="课堂学生" :value="dash?.student_count ?? 0" unit="人" accent="#38bdf8" />
        <MetricCard label="测验提交" :value="dash?.submissions ?? 0" unit="份" accent="#a78bfa" />
        <MetricCard label="平均得分率" :value="dash?.average ?? 0" unit="%" accent="#34d399" />
        <MetricCard label="随堂测验" :value="quizCount" unit="场" accent="#fbbf24" />
        <MetricCard label="数据更新" :value="updatedAt || '—'" accent="#fb923c" />
      </section>

      <section class="chart-grid">
        <div class="panel">
          <h3>成绩分布（按测验得分率）</h3>
          <BaseChart :option="distributionOption" />
        </div>
        <div class="panel">
          <h3 v-if="show3d">知识点掌握 3D 视图（点击柱体联动错题排行）</h3>
          <h3 v-else>答题趋势 · {{ sessionLabel }}</h3>
          <Knowledge3D
            v-if="show3d"
            :points="kp3dPoints"
            @select="on3dSelect"
          />
          <BaseChart v-else :option="trendOption" />
          <div class="sub-title">实时作答动态</div>
          <ul class="feed">
            <li v-for="(item, idx) in feed" :key="idx">
              <span class="feed-name">{{ item.student }}</span>
              <span class="feed-score" :class="item.percent >= 60 ? 'pass' : 'fail'">
                {{ item.percent }}%
              </span>
              <span class="feed-time">{{ fmtTime(item.created_at) }}</span>
            </li>
            <li v-if="!feed.length" class="feed-empty">暂无提交记录</li>
          </ul>
        </div>
        <div class="panel-col">
          <div class="panel small">
            <h3>知识点平均掌握率</h3>
            <BaseChart :option="kpOption" />
          </div>
          <div class="panel small">
            <h3>
              错题排行（正确率最低）
              <button v-if="selectedKp" class="kp-tag" @click="selectedKp = null">
                已联动：{{ selectedKp }} ×
              </button>
            </h3>
            <BaseChart :option="wrongOption" />
          </div>
          <div class="panel small">
            <h3>错因分布</h3>
            <BaseChart :option="errorOption" />
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.screen-viewport {
  position: relative;
  height: calc(100vh - 150px);
  min-height: 560px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: radial-gradient(1200px 600px at 50% -10%, rgba(29, 78, 216, 0.28), transparent),
    #050b18;
  border-radius: 16px;
  border: 1px solid rgba(56, 189, 248, 0.18);
}

/* 放大模式：fixed 铺满整窗（浏览器拒绝原生全屏时的兜底），scale 随容器自动变大 */
.screen-viewport.full {
  position: fixed;
  inset: 0;
  z-index: 300;
  height: 100vh;
  min-height: 100vh;
  border-radius: 0;
  border: none;
}

.zoom-btn {
  font-size: 14px;
  padding: 5px 16px;
}

.stage {
  width: 1920px;
  height: 1080px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px 28px;
  transform-origin: center center;
  color: #e2f1ff;
}

/* ---------- 头部 ---------- */

.screen-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 56px;
}

.screen-title {
  margin: 0;
  font-size: 30px;
  letter-spacing: 8px;
  background: linear-gradient(180deg, #e0f2fe, #38bdf8);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 24px rgba(56, 189, 248, 0.35);
}

.head-side {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 460px;
}

.head-side.right {
  justify-content: flex-end;
}

.session-select {
  width: 400px;
}

.live-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #64748b;
}

.live-dot.on {
  background: #34d399;
  box-shadow: 0 0 10px #34d399;
  animation: pulse 1.6s infinite;
}

@keyframes pulse {
  50% {
    opacity: 0.45;
  }
}

.live-text {
  font-size: 13px;
  color: rgba(148, 197, 255, 0.85);
  margin-right: 10px;
}

.range-btn {
  border: 1px solid rgba(56, 189, 248, 0.35);
  background: transparent;
  color: rgba(148, 197, 255, 0.85);
  border-radius: 999px;
  padding: 5px 14px;
  font-size: 13px;
  cursor: pointer;
}

.range-btn.active {
  background: rgba(56, 189, 248, 0.2);
  color: #7dd3fc;
  border-color: #38bdf8;
}

/* ---------- KPI ---------- */

.kpi-row {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 16px;
  height: 92px;
}

/* ---------- 图表区 ---------- */

.chart-grid {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1.45fr 1fr;
  gap: 16px;
  min-height: 0;
}

.panel-col {
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-height: 0;
}

.panel-col .panel.small {
  flex: 1;
  min-height: 0;
}

.panel {
  background: linear-gradient(170deg, rgba(17, 34, 64, 0.72), rgba(8, 17, 34, 0.9));
  border: 1px solid rgba(56, 189, 248, 0.22);
  border-radius: 14px;
  padding: 14px 16px 12px;
  display: flex;
  flex-direction: column;
  min-height: 0;
  overflow: hidden;
}

.panel h3 {
  margin: 0 0 6px;
  font-size: 17px;
  font-weight: 600;
  color: #bae6fd;
  letter-spacing: 2px;
}

.panel > :deep(.base-chart) {
  flex: 1;
}

.sub-title {
  margin: 4px 0 2px;
  font-size: 14px;
  color: rgba(148, 197, 255, 0.7);
  letter-spacing: 2px;
}

.feed {
  list-style: none;
  margin: 0;
  padding: 0;
  overflow-y: auto;
  flex: 1;
  min-height: 60px;
}

.feed li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 6px 8px;
  border-bottom: 1px dashed rgba(56, 189, 248, 0.14);
  font-size: 14px;
}

.feed-name {
  flex: 1;
  color: #e2f1ff;
}

.feed-score.pass {
  color: #34d399;
}

.feed-score.fail {
  color: #f87171;
}

.feed-time {
  color: rgba(148, 197, 255, 0.55);
  font-size: 12px;
}

.feed-empty {
  justify-content: center;
  color: rgba(148, 197, 255, 0.45);
}

.kp-tag {
  margin-left: 10px;
  border: 1px solid rgba(52, 211, 153, 0.5);
  background: rgba(52, 211, 153, 0.12);
  color: #6ee7b7;
  border-radius: 999px;
  padding: 2px 10px;
  font-size: 12px;
  cursor: pointer;
  vertical-align: middle;
}
</style>
