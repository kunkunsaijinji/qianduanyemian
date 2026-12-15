<script setup>
import { ref, computed } from 'vue'

const timeframe = ref('1M')
const hoveredIndex = ref(null)

const seriesMap = {
  '1D': {
    change: '+1.42%',
    alpha: '+0.38%',
    sharpe: '2.61',
    points: [100.2, 100.5, 100.3, 100.8, 101.1, 100.9, 101.4, 101.6, 101.5, 101.9, 102.0],
    labels: ['09:30', '10:00', '10:30', '11:00', '11:30', '13:00', '13:30', '14:00', '14:30', '15:00', '15:30'],
  },
  '1W': {
    change: '+3.86%',
    alpha: '+1.12%',
    sharpe: '2.48',
    points: [98.4, 99.1, 99.8, 99.4, 100.3, 101.0, 101.4, 101.1, 101.7, 102.0, 102.2],
    labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun', 'M2', 'T2', 'W2', 'Now'],
  },
  '1M': {
    change: '+8.94%',
    alpha: '+2.65%',
    sharpe: '2.84',
    points: [94.2, 95.1, 94.8, 96.4, 97.2, 96.9, 98.5, 99.4, 100.2, 101.6, 102.6],
    labels: ['Nov 18', 'Nov 21', 'Nov 24', 'Nov 27', 'Nov 30', 'Dec 03', 'Dec 06', 'Dec 09', 'Dec 12', 'Dec 14', 'Dec 15'],
  },
  '1Y': {
    change: '+24.18%',
    alpha: '+6.90%',
    sharpe: '2.95',
    points: [82.6, 85.0, 84.2, 88.1, 90.4, 92.0, 91.5, 95.8, 97.4, 100.5, 102.6],
    labels: ['Q1', 'Q1+', 'Q2', 'Q2+', 'Q3', 'Q3+', 'Q4', 'Nov', 'Dec', 'Now', 'Target'],
  },
}

const activeData = computed(() => seriesMap[timeframe.value])

const chartW = 620
const chartH = 220
const padX = 20
const padY = 20

const coords = computed(() => {
  const pts = activeData.value.points
  const min = Math.min(...pts) - 0.8
  const max = Math.max(...pts) + 0.8
  return pts.map((val, idx) => {
    const x = padX + (idx / (pts.length - 1)) * (chartW - padX * 2)
    const y = chartH - padY - ((val - min) / (max - min)) * (chartH - padY * 2)
    return { x, y, val, label: activeData.value.labels[idx] }
  })
})

const linePath = computed(() => {
  return coords.value.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x.toFixed(1)} ${p.y.toFixed(1)}`).join(' ')
})

const areaPath = computed(() => {
  const c = coords.value
  if (!c.length) return ''
  return `${linePath.value} L ${c[c.length - 1].x.toFixed(1)} ${chartH - padY} L ${c[0].x.toFixed(1)} ${chartH - padY} Z`
})

const inspectedPoint = computed(() => {
  if (hoveredIndex.value === null) return coords.value[coords.value.length - 1]
  return coords.value[hoveredIndex.value]
})

const positions = [
  { ticker: 'NVDA', name: 'AI 算力龙头', weight: '24.5%', pnl: '+31.4%', positive: true },
  { ticker: 'MSFT', name: '企业云基础设施', weight: '19.2%', pnl: '+18.2%', positive: true },
  { ticker: 'XAU', name: '现货黄金对冲', weight: '16.0%', pnl: '+12.6%', positive: true },
  { ticker: 'UST10Y', name: '美债久期组合', weight: '14.8%', pnl: '-1.1%', positive: false },
]
</script>

<template>
  <div class="ex-root">
    <div class="ex-glow" aria-hidden="true"></div>

    <div class="ex-wrap">
      <!-- Top Bar -->
      <header class="ex-header">
        <div class="ex-brand">
          <span class="ex-diamond">◆</span>
          <div>
            <strong>MERIDIAN CAPITAL</strong>
            <span>INSTITUTIONAL QUANT DESK · FUND IV</span>
          </div>
        </div>

        <div class="ex-tf-group">
          <button
            v-for="tf in ['1D', '1W', '1M', '1Y']"
            :key="tf"
            :class="['ex-tf-btn', { active: timeframe === tf }]"
            @click="timeframe = tf; hoveredIndex = null"
          >
            {{ tf }}
          </button>
        </div>
      </header>

      <!-- Bento Grid -->
      <main class="ex-bento">
        <!-- KPI Strip -->
        <section class="ex-kpi-strip">
          <div class="ex-card ex-kpi">
            <span class="ex-label">NET ASSET VALUE · 基金净值</span>
            <strong class="ex-num">{{ inspectedPoint.val.toFixed(2) }}</strong>
            <span class="ex-sub">
              {{ inspectedPoint.label }} · <em class="ex-up">{{ activeData.change }}</em>
            </span>
          </div>
          <div class="ex-card ex-kpi">
            <span class="ex-label">EXCESS ALPHA · 超额收益</span>
            <strong class="ex-num ex-up">{{ activeData.alpha }}</strong>
            <span class="ex-sub">VS MSCI WORLD BENCHMARK</span>
          </div>
          <div class="ex-card ex-kpi">
            <span class="ex-label">SHARPE RATIO · 夏普比率</span>
            <strong class="ex-num">{{ activeData.sharpe }}</strong>
            <span class="ex-sub">MAX DRAWDOWN -3.12%</span>
          </div>
          <div class="ex-card ex-kpi">
            <span class="ex-label">CASH RESERVE · 流动性储备</span>
            <strong class="ex-num">$4.82M</strong>
            <span class="ex-sub">T+0 INSTANT SETTLEMENT</span>
          </div>
        </section>

        <!-- Main Chart Panel -->
        <section class="ex-card ex-chart-card">
          <div class="ex-card-head">
            <div>
              <span class="ex-label">EQUITY CURVE · 策略净值曲线</span>
              <h2>多因子全球宏观对冲组合</h2>
            </div>
            <div class="ex-live-badge">● LIVE EXECUTION</div>
          </div>

          <div class="ex-chart-wrap">
            <svg viewBox="0 0 620 220" class="ex-svg">
              <defs>
                <linearGradient id="ex-area-grad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#10B981" stop-opacity="0.32" />
                  <stop offset="100%" stop-color="#10B981" stop-opacity="0" />
                </linearGradient>
              </defs>
              <!-- Horizontal Guide Lines -->
              <line v-for="n in 4" :key="n" x1="20" :y2="n * 48" x2="600" :y1="n * 48" stroke="rgba(255,255,255,0.06)" />
              <path :d="areaPath" fill="url(#ex-area-grad)" />
              <path :d="linePath" fill="none" stroke="#10B981" stroke-width="2.4" />

              <!-- Crosshair -->
              <line
                :x1="inspectedPoint.x"
                y1="16"
                :x2="inspectedPoint.x"
                y2="204"
                stroke="rgba(241,245,249,0.28)"
                stroke-dasharray="4 4"
              />
              <circle
                :cx="inspectedPoint.x"
                :cy="inspectedPoint.y"
                r="5.5"
                fill="#10B981"
                stroke="#090C10"
                stroke-width="2"
              />

              <!-- Hover hit zones -->
              <circle
                v-for="(pt, idx) in coords"
                :key="pt.label"
                :cx="pt.x"
                :cy="pt.y"
                r="18"
                fill="transparent"
                class="ex-hit"
                @mouseenter="hoveredIndex = idx"
              />
            </svg>
            <div class="ex-x-labels">
              <span v-for="pt in coords" :key="pt.label">{{ pt.label }}</span>
            </div>
          </div>
        </section>

        <!-- Bottom Row: Holdings + Risk Breakdown -->
        <div class="ex-bottom-grid">
          <section class="ex-card">
            <div class="ex-card-head">
              <span class="ex-label">CORE ALLOCATION · 核心仓位</span>
              <span class="ex-mono-muted">WEIGHT / YTD</span>
            </div>
            <div class="ex-pos-list">
              <div v-for="p in positions" :key="p.ticker" class="ex-pos-row">
                <div>
                  <strong class="ex-ticker">{{ p.ticker }}</strong>
                  <span class="ex-pos-name">{{ p.name }}</span>
                </div>
                <span class="ex-mono-muted">{{ p.weight }}</span>
                <span :class="['ex-num-sm', p.positive ? 'ex-up' : 'ex-down']">{{ p.pnl }}</span>
              </div>
            </div>
          </section>

          <section class="ex-card">
            <div class="ex-card-head">
              <span class="ex-label">RISK FACTOR EXPOSURE · 风险因子敞口</span>
              <span class="ex-up">BALANCED</span>
            </div>
            <div class="ex-risk-bars">
              <div class="ex-r-row">
                <span>科技成长 Momentum</span>
                <div class="ex-r-track"><div class="ex-r-fill" style="width: 72%; background: #10b981"></div></div>
                <span class="ex-num-sm">72%</span>
              </div>
              <div class="ex-r-row">
                <span>黄金避险 Safe Haven</span>
                <div class="ex-r-track"><div class="ex-r-fill" style="width: 48%; background: #e07a5f"></div></div>
                <span class="ex-num-sm">48%</span>
              </div>
              <div class="ex-r-row">
                <span>主权固收 Fixed Income</span>
                <div class="ex-r-track"><div class="ex-r-fill" style="width: 54%; background: #64748b"></div></div>
                <span class="ex-num-sm">54%</span>
              </div>
              <div class="ex-r-row">
                <span>波动率对冲 Volatility Hedge</span>
                <div class="ex-r-track"><div class="ex-r-fill" style="width: 26%; background: #cbd5e1"></div></div>
                <span class="ex-num-sm">26%</span>
              </div>
            </div>
          </section>
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.ex-root {
  position: relative;
  min-height: 100vh;
  background: #090c10;
  color: #f1f5f9;
  font-family: 'Manrope', 'Noto Sans SC', sans-serif;
  padding-bottom: 112px;
  overflow-x: hidden;
}

.ex-glow {
  pointer-events: none;
  position: fixed;
  top: -180px;
  left: 50%;
  transform: translateX(-50%);
  width: 820px;
  height: 360px;
  background: radial-gradient(ellipse at center, rgba(16, 185, 129, 0.14), transparent 70%);
}

.ex-wrap {
  position: relative;
  z-index: 2;
  max-width: 1220px;
  margin: 0 auto;
  padding: 24px 28px;
}

.ex-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding-bottom: 22px;
  margin-bottom: 24px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.ex-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.ex-diamond {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: rgba(16, 185, 129, 0.14);
  border: 1px solid rgba(16, 185, 129, 0.4);
  color: #10b981;
  display: grid;
  place-items: center;
  font-size: 16px;
}

.ex-brand strong {
  display: block;
  font-family: 'Newsreader', serif;
  font-size: 22px;
  letter-spacing: 0.04em;
}

.ex-brand span {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #8492a6;
}

.ex-tf-group {
  display: inline-flex;
  gap: 6px;
  padding: 4px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.ex-tf-btn {
  background: transparent;
  border: none;
  color: #94a3b8;
  padding: 7px 14px;
  border-radius: 7px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
}

.ex-tf-btn.active {
  background: #10b981;
  color: #06140f;
  font-weight: 700;
}

.ex-bento {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.ex-card {
  background: rgba(18, 23, 32, 0.78);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 18px;
  padding: 22px 24px;
  backdrop-filter: blur(14px);
}

.ex-kpi-strip {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.ex-kpi {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.ex-label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  letter-spacing: 0.08em;
  color: #8492a6;
}

.ex-num {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 30px;
  font-weight: 700;
}

.ex-num-sm {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 13.5px;
  font-weight: 600;
}

.ex-up { color: #10b981; font-style: normal; }
.ex-down { color: #e07a5f; font-style: normal; }

.ex-sub {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11.5px;
  color: #94a3b8;
}

.ex-card-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 18px;
}

.ex-card-head h2 {
  margin: 4px 0 0;
  font-family: 'Newsreader', 'Noto Serif SC', serif;
  font-size: 26px;
  font-weight: 400;
}

.ex-live-badge {
  padding: 6px 12px;
  border-radius: 999px;
  background: rgba(16, 185, 129, 0.12);
  border: 1px solid rgba(16, 185, 129, 0.35);
  color: #10b981;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
}

.ex-svg {
  width: 100%;
  height: auto;
  display: block;
}

.ex-hit {
  cursor: crosshair;
}

.ex-x-labels {
  display: flex;
  justify-content: space-between;
  padding: 8px 16px 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  color: #64748b;
}

.ex-bottom-grid {
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: 20px;
}

.ex-mono-muted {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  color: #8492a6;
}

.ex-pos-list {
  display: flex;
  flex-direction: column;
}

.ex-pos-row {
  display: grid;
  grid-template-columns: 1fr 80px 80px;
  align-items: center;
  padding: 13px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

.ex-pos-row:last-child {
  border-bottom: none;
}

.ex-ticker {
  display: block;
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
}

.ex-pos-name {
  font-size: 12.5px;
  color: #8492a6;
}

.ex-risk-bars {
  display: flex;
  flex-direction: column;
  gap: 18px;
  padding-top: 6px;
}

.ex-r-row {
  display: grid;
  grid-template-columns: 160px 1fr 44px;
  align-items: center;
  gap: 12px;
  font-size: 13px;
  color: #cbd5e1;
}

.ex-r-track {
  height: 7px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.07);
  overflow: hidden;
}

.ex-r-fill {
  height: 100%;
  border-radius: 999px;
}

@media (max-width: 960px) {
  .ex-kpi-strip {
    grid-template-columns: 1fr 1fr;
  }
  .ex-bottom-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 560px) {
  .ex-kpi-strip {
    grid-template-columns: 1fr;
  }
}
</style>
