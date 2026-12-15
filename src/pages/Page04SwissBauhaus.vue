<script setup>
import { ref } from 'vue'

const circleColor = ref('#E52521')
const barPosition = ref(46)
const showGrid = ref(true)
const darkCircle = ref(false)
const selectedObject = ref(0)

const objects = [
  {
    code: 'OBJ-01',
    year: '1964',
    name: 'Dieter 601 万能收纳柜',
    designer: 'K. Müller / Ulm School',
    dims: '420 × 320 × 210 MM',
    material: '阳极氧化铝 + 哑光烤漆钢板',
    desc: '严格遵循 10mm 模数体系与无装饰直角接缝，每一枚旋钮和通风孔都服务于纯粹的功能秩序。',
  },
  {
    code: 'OBJ-02',
    year: '1971',
    name: 'Braun-Linears 唱片放大器',
    designer: 'H. Vogt / Frankfurt',
    dims: '280 × 190 × 84 MM',
    material: '拉丝铝面板 + 机械拨杆开关',
    desc: '以极高辨识度的绿/红/黄功能键区分讯源输入，让用户无需说明书即可凭直觉操作。',
  },
  {
    code: 'OBJ-03',
    year: '2025',
    name: 'Forma-09 模块台灯',
    designer: 'Studio Kanto / Zürich',
    dims: '540 × 120 × 120 MM',
    material: '挤压硼硅玻璃 + 粉末喷涂钢',
    desc: '通过配重滑轨调节光照角度，用一根圆柱与一条方管构成极简几何平衡。',
  },
]
</script>

<template>
  <div class="bh-root">
    <!-- Top Structural Bar -->
    <header class="bh-header">
      <div class="bh-wrap bh-top-grid">
        <div class="bh-logo-block">
          <div class="bh-bauhaus-mark" aria-hidden="true">
            <span class="bh-sq"></span>
            <span class="bh-tri"></span>
            <span class="bh-cir"></span>
          </div>
          <div>
            <h1 class="bh-brand">FORM × 2026</h1>
            <p class="bh-mono">MUSEUM OF INDUSTRIAL DESIGN · HALL A</p>
          </div>
        </div>
        <div class="bh-meta-right bh-mono">
          <span>EXHIBITION 04.12.2026 — 28.02.2027</span>
          <button class="bh-grid-toggle" @click="showGrid = !showGrid">
            {{ showGrid ? '● GRID VISIBLE' : '○ GRID HIDDEN' }}
          </button>
        </div>
      </div>
    </header>

    <main class="bh-wrap bh-main">
      <!-- Interactive Bauhaus Poster Hero -->
      <section class="bh-hero-grid">
        <div class="bh-hero-copy">
          <div class="bh-red-rule"></div>
          <p class="bh-mono bh-kicker">01 / INTERNATIONAL SWISS GRID &amp; BAUHAUS</p>
          <h2 class="bh-title">
            形式追随<br />
            数学秩序<span class="bh-period">.</span>
          </h2>
          <p class="bh-lead">
            当矩形、圆形与三原色被严格约束在 12 列网格标尺之内，设计脱离了多余修饰，呈现出清晰、诚实且跨越时代的视觉力量。
          </p>

          <!-- Interactive Poster Controls -->
          <div class="bh-controls-box">
            <div class="bh-ctrl-head bh-mono">POSTER COMPOSER / 实时几何构图器</div>
            <div class="bh-ctrl-row">
              <span class="bh-mono">主色 PRIMARY</span>
              <div class="bh-swatches">
                <button
                  v-for="c in ['#E52521', '#1B4FD8', '#F2B705', '#111111']"
                  :key="c"
                  :class="['bh-swatch', { active: circleColor === c }]"
                  :style="{ backgroundColor: c }"
                  @click="circleColor = c"
                ></button>
              </div>
            </div>
            <div class="bh-ctrl-row">
              <span class="bh-mono">柱体位移 X-AXIS ({{ barPosition }}%)</span>
              <input v-model="barPosition" type="range" min="15" max="75" class="bh-slider" />
            </div>
            <div class="bh-ctrl-row">
              <span class="bh-mono">反相圆体 INVERT</span>
              <button class="bh-mini-btn" @click="darkCircle = !darkCircle">
                {{ darkCircle ? 'ON' : 'OFF' }}
              </button>
            </div>
          </div>
        </div>

        <!-- Live Bauhaus Geometric Canvas -->
        <div class="bh-poster-stage">
          <div class="bh-poster-canvas">
            <div v-if="showGrid" class="bh-col-guides" aria-hidden="true">
              <span v-for="n in 6" :key="n"></span>
            </div>
            <div class="bh-shape-bar" :style="{ left: barPosition + '%' }"></div>
            <div
              class="bh-shape-circle"
              :style="{ backgroundColor: darkCircle ? '#111111' : circleColor }"
            ></div>
            <div class="bh-shape-yellow"></div>
            <div class="bh-shape-triangle"></div>
            <div class="bh-poster-stamp bh-mono">
              <span>FORM × 2026</span>
              <span>GRID 12 / RATIO 1:1.414</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Collection Archive Grid -->
      <section class="bh-archive">
        <div class="bh-archive-header">
          <h3 class="bh-archive-title">02 / 馆藏工业设计档案 ARCHIVE</h3>
          <span class="bh-mono">PERMANENT COLLECTION · 3 OF 148 ITEMS</span>
        </div>

        <div class="bh-obj-layout">
          <div class="bh-obj-list">
            <button
              v-for="(obj, i) in objects"
              :key="obj.code"
              :class="['bh-obj-tab', { active: selectedObject === i }]"
              @click="selectedObject = i"
            >
              <span class="bh-mono">{{ obj.code }}</span>
              <strong>{{ obj.name }}</strong>
              <span class="bh-mono bh-year">{{ obj.year }}</span>
            </button>
          </div>

          <div class="bh-obj-detail">
            <div class="bh-blueprint">
              <svg viewBox="0 0 320 220" class="bh-bp-svg" aria-hidden="true">
                <defs>
                  <pattern id="bh-smallgrid" width="20" height="20" patternUnits="userSpaceOnUse">
                    <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#111" stroke-opacity="0.1" stroke-width="0.8" />
                  </pattern>
                </defs>
                <rect width="320" height="220" fill="#fff" />
                <rect width="320" height="220" fill="url(#bh-smallgrid)" />
                <rect x="60" y="50" width="200" height="120" fill="none" stroke="#111" stroke-width="2" />
                <line x1="160" y1="50" x2="160" y2="170" stroke="#111" stroke-width="1.2" stroke-dasharray="4 4" />
                <circle cx="110" cy="110" r="24" fill="#E52521" />
                <rect x="185" y="78" width="44" height="64" fill="#1B4FD8" />
                <circle cx="207" cy="110" r="8" fill="#F2B705" />
                <text x="60" y="194" font-family="DM Mono, monospace" font-size="10" fill="#111">FIG. {{ objects[selectedObject].code }} — {{ objects[selectedObject].dims }}</text>
              </svg>
            </div>

            <div class="bh-obj-info">
              <span class="bh-tag">{{ objects[selectedObject].year }}</span>
              <h4>{{ objects[selectedObject].name }}</h4>
              <p class="bh-mono bh-designer">DESIGNER: {{ objects[selectedObject].designer }}</p>
              <p class="bh-mono bh-designer">MATERIAL: {{ objects[selectedObject].material }}</p>
              <p class="bh-obj-desc">{{ objects[selectedObject].desc }}</p>
              <button class="bh-ticket-btn">预约展厅导览 →</button>
            </div>
          </div>
        </div>
      </section>

      <!-- 3-Column Color Metric Strip -->
      <section class="bh-tri-strip">
        <div class="bh-tri-red">
          <span class="bh-mono">HALL 01</span>
          <strong>字体与印刷工程</strong>
        </div>
        <div class="bh-tri-blue">
          <span class="bh-mono">HALL 02</span>
          <strong>工业模数与实用器物</strong>
        </div>
        <div class="bh-tri-yellow">
          <span class="bh-mono">HALL 03</span>
          <strong>色彩光学与空间构成</strong>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.bh-root {
  min-height: 100vh;
  background: #fafafa;
  color: #111111;
  font-family: 'Noto Sans SC', sans-serif;
  padding-bottom: 100px;
}

.bh-mono {
  font-family: 'DM Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.08em;
}

.bh-wrap {
  max-width: 1220px;
  margin: 0 auto;
  padding: 0 32px;
}

.bh-header {
  border-bottom: 2px solid #111;
  background: #fafafa;
}

.bh-top-grid {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 22px;
  padding-bottom: 22px;
  gap: 16px;
  flex-wrap: wrap;
}

.bh-logo-block {
  display: flex;
  align-items: center;
  gap: 16px;
}

.bh-bauhaus-mark {
  display: flex;
  align-items: center;
  gap: 6px;
}

.bh-sq { width: 18px; height: 18px; background: #e52521; display: inline-block; }
.bh-tri {
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-bottom: 18px solid #1b4fd8;
  display: inline-block;
}
.bh-cir { width: 18px; height: 18px; border-radius: 50%; background: #f2b705; display: inline-block; }

.bh-brand {
  margin: 0;
  font-size: 24px;
  font-weight: 900;
  letter-spacing: 0.06em;
}

.bh-logo-block p {
  margin: 2px 0 0;
  color: #555;
}

.bh-meta-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.bh-grid-toggle {
  background: #111;
  color: #fff;
  border: none;
  padding: 8px 14px;
  font-family: 'DM Mono', monospace;
  font-size: 12px;
}

.bh-hero-grid {
  display: grid;
  grid-template-columns: 1fr 1.08fr;
  gap: 44px;
  padding: 48px 0 54px;
  border-bottom: 2px solid #111;
  align-items: center;
}

.bh-red-rule {
  width: 64px;
  height: 8px;
  background: #e52521;
  margin-bottom: 18px;
}

.bh-kicker {
  margin: 0 0 12px;
  color: #444;
}

.bh-title {
  margin: 0 0 20px;
  font-size: clamp(42px, 5.4vw, 68px);
  line-height: 1.08;
  font-weight: 900;
  letter-spacing: -0.02em;
}

.bh-period {
  color: #e52521;
}

.bh-lead {
  font-size: 16px;
  line-height: 1.8;
  color: #3a3a3a;
  max-width: 480px;
  margin: 0 0 28px;
}

.bh-controls-box {
  border: 2px solid #111;
  background: #fff;
  padding: 20px;
}

.bh-ctrl-head {
  font-weight: 500;
  padding-bottom: 10px;
  margin-bottom: 14px;
  border-bottom: 1px solid #ddd;
}

.bh-ctrl-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  gap: 12px;
}

.bh-ctrl-row:last-child {
  margin-bottom: 0;
}

.bh-swatches {
  display: flex;
  gap: 8px;
}

.bh-swatch {
  width: 24px;
  height: 24px;
  border: 2px solid #111;
}

.bh-swatch.active {
  outline: 2px solid #111;
  outline-offset: 2px;
}

.bh-slider {
  width: 180px;
  accent-color: #111;
}

.bh-mini-btn {
  background: #111;
  color: #fff;
  border: none;
  padding: 5px 14px;
  font-family: 'DM Mono', monospace;
  font-size: 12px;
}

.bh-poster-stage {
  border: 2px solid #111;
  background: #f0f0ec;
  padding: 20px;
}

.bh-poster-canvas {
  position: relative;
  aspect-ratio: 4 / 3;
  background: #ffffff;
  border: 2px solid #111;
  overflow: hidden;
}

.bh-col-guides {
  position: absolute;
  inset: 0;
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  pointer-events: none;
}

.bh-col-guides span {
  border-right: 1px dashed rgba(17, 17, 17, 0.16);
}

.bh-shape-bar {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 26%;
  background: #111;
  transition: left 0.15s ease;
}

.bh-shape-circle {
  position: absolute;
  width: 44%;
  aspect-ratio: 1;
  border-radius: 50%;
  top: 14%;
  left: 10%;
  transition: background-color 0.25s ease;
  mix-blend-mode: multiply;
}

.bh-shape-yellow {
  position: absolute;
  width: 30%;
  height: 22%;
  background: #f2b705;
  bottom: 12%;
  right: 8%;
}

.bh-shape-triangle {
  position: absolute;
  right: 12%;
  top: 12%;
  width: 0;
  height: 0;
  border-left: 42px solid transparent;
  border-right: 42px solid transparent;
  border-bottom: 72px solid #1b4fd8;
}

.bh-poster-stamp {
  position: absolute;
  left: 14px;
  right: 14px;
  bottom: 10px;
  display: flex;
  justify-content: space-between;
  font-size: 11px;
  color: #111;
  background: rgba(255, 255, 255, 0.9);
  padding: 4px 8px;
  border: 1px solid #111;
}

.bh-archive {
  padding: 46px 0;
}

.bh-archive-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 12px;
}

.bh-archive-title {
  margin: 0;
  font-size: 26px;
  font-weight: 800;
}

.bh-obj-layout {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 24px;
}

.bh-obj-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.bh-obj-tab {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: 16px 18px;
  background: #fff;
  border: 2px solid #111;
  text-align: left;
  transition: background 0.15s;
}

.bh-obj-tab.active {
  background: #111;
  color: #fff;
}

.bh-year {
  color: #e52521;
}

.bh-obj-tab.active .bh-year {
  color: #f2b705;
}

.bh-obj-detail {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  border: 2px solid #111;
  background: #fff;
  padding: 24px;
  align-items: center;
}

.bh-blueprint {
  border: 1px solid #111;
}

.bh-bp-svg {
  display: block;
  width: 100%;
  height: auto;
}

.bh-tag {
  display: inline-block;
  background: #e52521;
  color: #fff;
  padding: 3px 10px;
  font-family: 'DM Mono', monospace;
  font-size: 12px;
}

.bh-obj-info h4 {
  margin: 12px 0 10px;
  font-size: 24px;
}

.bh-designer {
  color: #555;
  margin: 4px 0;
}

.bh-obj-desc {
  margin: 14px 0 22px;
  line-height: 1.75;
  color: #333;
}

.bh-ticket-btn {
  background: #1b4fd8;
  color: #fff;
  border: 2px solid #111;
  padding: 12px 22px;
  font-weight: 700;
}

.bh-tri-strip {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border: 2px solid #111;
}

.bh-tri-red,
.bh-tri-blue,
.bh-tri-yellow {
  padding: 28px 24px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.bh-tri-red { background: #e52521; color: #fff; }
.bh-tri-blue { background: #1b4fd8; color: #fff; }
.bh-tri-yellow { background: #f2b705; color: #111; }

.bh-tri-strip strong {
  font-size: 20px;
}

@media (max-width: 920px) {
  .bh-hero-grid,
  .bh-obj-layout,
  .bh-obj-detail,
  .bh-tri-strip {
    grid-template-columns: 1fr;
  }
}
</style>
