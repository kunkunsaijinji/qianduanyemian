<script setup>
import { ref, computed } from 'vue'

const activeDay = ref('DAY 01')
const days = ['DAY 01', 'DAY 02', 'DAY 03']

const ticketQty = ref(1)
const selectedTier = ref('full')
const showPassModal = ref(false)

const tiers = [
  {
    id: 'single',
    name: 'SINGLE DAY PASS',
    zh: '单日暴走票',
    price: 280,
    badge: 'LIMITED',
    perks: ['任选 1 日全部主舞台演出', '独立市集免费入场', '限量荧光手环 ×1'],
  },
  {
    id: 'full',
    name: 'FULL 3-DAY RIOT',
    zh: '三日通狂欢证',
    price: 680,
    badge: 'MOST POPULAR',
    perks: ['3 天全舞台无限次进出', 'workshop 工作坊优先席位', '丝网印限定帆布袋 + 贴纸包'],
  },
  {
    id: 'vip',
    name: 'BACKSTAGE CHAOS',
    zh: '后台失控通票',
    price: 1280,
    badge: 'ONLY 50 LEFT',
    perks: ['前排控台专属区域', '艺人 After-Party 入场资格', '黑胶签名限量海报 + 3 杯特调'],
  },
]

const lineup = [
  { day: 'DAY 01', time: '16:30', stage: 'MAIN PIT', artist: 'KINETIC YOUTH', genre: 'POST-PUNK', color: '#FFE600' },
  { day: 'DAY 01', time: '18:45', stage: 'WAREHOUSE', artist: '03:00 AM RADIO', genre: 'SYNTH WAVE', color: '#00E5FF' },
  { day: 'DAY 01', time: '21:00', stage: 'MAIN PIT', artist: 'CONCRETE BALLET', genre: 'INDUSTRIAL', color: '#FF2A6D' },
  { day: 'DAY 02', time: '15:30', stage: 'ROOFTOP', artist: 'TALK: UGLY DESIGN', genre: 'PANEL', color: '#FFFFFF' },
  { day: 'DAY 02', time: '19:00', stage: 'MAIN PIT', artist: 'ACID KITCHEN', genre: 'TECHNO', color: '#FFE600' },
  { day: 'DAY 02', time: '21:30', stage: 'WAREHOUSE', artist: 'GLITCH BAZAAR', genre: 'HYPERPOP', color: '#FF2A6D' },
  { day: 'DAY 03', time: '17:00', stage: 'ROOFTOP', artist: 'ZINE RISO LAB', genre: 'WORKSHOP', color: '#00E5FF' },
  { day: 'DAY 03', time: '20:00', stage: 'MAIN PIT', artist: 'SUPERSTATIC 99', genre: 'NOISE ROCK', color: '#FFE600' },
]

const filteredLineup = computed(() => lineup.filter((l) => l.day === activeDay.value))
const currentTierObj = computed(() => tiers.find((t) => t.id === selectedTier.value))
const totalPrice = computed(() => currentTierObj.value.price * ticketQty.value)
</script>

<template>
  <div class="nb-root">
    <!-- Marquee Ticker -->
    <div class="nb-marquee">
      <div class="nb-marquee-track">
        <span v-for="n in 6" :key="n" class="nb-marquee-item">
          ★ RAW//2026 DESIGN &amp; SOUND FESTIVAL ★ OCT 16-18 · WEST PIER WAREHOUSE ★ NO BORING GRIDS ALLOWED ★
        </span>
      </div>
    </div>

    <!-- Header -->
    <header class="nb-header">
      <div class="nb-wrap nb-header-inner">
        <a href="#top" class="nb-brand">
          <span class="nb-brand-box">RAW</span>
          <span class="nb-brand-slash">//2026</span>
        </a>
        <nav class="nb-nav">
          <a href="#lineup" class="nb-nav-link">演出阵容 LINEUP</a>
          <a href="#tickets" class="nb-nav-link">购票 PASSES</a>
          <a href="#manifesto" class="nb-nav-link">宣言 MANIFESTO</a>
        </nav>
        <button class="nb-cta-sm" @click="showPassModal = true">
          立即抢票 · ¥{{ totalPrice }}
        </button>
      </div>
    </header>

    <main id="top" class="nb-wrap">
      <!-- Hero -->
      <section class="nb-hero">
        <div class="nb-hero-left">
          <div class="nb-sticker nb-sticker-pink">OCT 16—18 · SHANGHAI</div>
          <h1 class="nb-hero-title">
            LOUD<br />
            <span class="nb-highlight">RAW</span> &amp;<br />
            UNGRIDDED.
          </h1>
          <p class="nb-hero-desc">
            一场把独立电子音乐、粗野平面设计、孔版印刷市集塞进 4,000㎡ 旧船厂仓库的三日感官狂欢。没有圆角，没有克制，只有直给的能量。
          </p>
          <div class="nb-hero-btns">
            <button class="nb-btn-black" @click="showPassModal = true">
              预订早鸟通票 →
            </button>
            <a href="#lineup" class="nb-btn-yellow">
              查看 3 日时间表 ↓
            </a>
          </div>
        </div>

        <div class="nb-hero-right">
          <div class="nb-poster">
            <div class="nb-poster-top">
              <span>SERIES VOL.06</span>
              <span>35+ ACTS</span>
            </div>
            <div class="nb-poster-graphic">
              <svg viewBox="0 0 320 260" class="nb-svg">
                <rect width="320" height="260" fill="#0D0D0D" />
                <rect x="18" y="18" width="130" height="130" fill="#FFE600" stroke="#FFFDF5" stroke-width="4" />
                <circle cx="240" cy="86" r="64" fill="#FF2A6D" stroke="#FFFDF5" stroke-width="4" />
                <polygon points="150,150 296,150 223,244" fill="#0057FF" stroke="#FFFDF5" stroke-width="4" />
                <path d="M18 195 L118 195 L118 242 L18 242 Z" fill="#FFFDF5" />
                <circle cx="83" cy="83" r="32" fill="#0D0D0D" />
                <path d="M214 58 L266 58 L240 116 Z" fill="#FFE600" />
              </svg>
            </div>
            <div class="nb-poster-bottom">
              <span>WEST PIER BLOCK B</span>
              <span class="nb-tag-blue">18+ ENTRY</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Lineup Schedule -->
      <section id="lineup" class="nb-section">
        <div class="nb-sec-head">
          <h2 class="nb-sec-title">01 / LINEUP 演出排期</h2>
          <div class="nb-tabs">
            <button
              v-for="d in days"
              :key="d"
              :class="['nb-tab', { active: activeDay === d }]"
              @click="activeDay = d"
            >
              {{ d }}
            </button>
          </div>
        </div>

        <div class="nb-schedule-list">
          <div
            v-for="item in filteredLineup"
            :key="item.artist"
            class="nb-schedule-row"
          >
            <div class="nb-time-pill">{{ item.time }}</div>
            <div class="nb-artist-name">{{ item.artist }}</div>
            <div class="nb-stage-col">
              <span class="nb-stage-badge" :style="{ backgroundColor: item.color }">
                {{ item.stage }}
              </span>
            </div>
            <div class="nb-genre-col">{{ item.genre }}</div>
          </div>
        </div>
      </section>

      <!-- Tickets Section -->
      <section id="tickets" class="nb-section">
        <div class="nb-sec-head">
          <h2 class="nb-sec-title">02 / PASSES 票务档位</h2>
          <div class="nb-qty-control">
            <span>数量 QTY:</span>
            <button class="nb-qty-btn" @click="ticketQty = Math.max(1, ticketQty - 1)">−</button>
            <span class="nb-qty-num">{{ ticketQty }}</span>
            <button class="nb-qty-btn" @click="ticketQty = Math.min(8, ticketQty + 1)">+</button>
          </div>
        </div>

        <div class="nb-tiers-grid">
          <div
            v-for="tier in tiers"
            :key="tier.id"
            :class="['nb-tier-card', { selected: selectedTier === tier.id }]"
            @click="selectedTier = tier.id"
          >
            <div class="nb-tier-top">
              <span class="nb-tier-badge">{{ tier.badge }}</span>
              <span class="nb-tier-price">¥{{ tier.price }}</span>
            </div>
            <h3 class="nb-tier-name">{{ tier.name }}</h3>
            <p class="nb-tier-zh">{{ tier.zh }}</p>
            <ul class="nb-perk-list">
              <li v-for="perk in tier.perks" :key="perk">✦ {{ perk }}</li>
            </ul>
            <button class="nb-select-btn">
              {{ selectedTier === tier.id ? '✓ 已选中此档位' : '选择此票种' }}
            </button>
          </div>
        </div>
      </section>

      <!-- Manifesto Banner -->
      <section id="manifesto" class="nb-manifesto">
        <div class="nb-manifesto-tag">MANIFESTO</div>
        <h2>
          厌倦了千篇一律的圆角渐变与礼貌克制？<br />
          我们用 <span class="nb-hl-pink">3PX 粗黑线</span> 和 <span class="nb-hl-blue">纯色油墨</span> 把真实感抢回来。
        </h2>
      </section>
    </main>

    <!-- Checkout Modal -->
    <div v-if="showPassModal" class="nb-modal-bg" @click.self="showPassModal = false">
      <div class="nb-modal">
        <div class="nb-modal-head">
          <h3>ORDER SUMMARY 订单确认</h3>
          <button class="nb-close-x" @click="showPassModal = false">✕</button>
        </div>
        <div class="nb-modal-body">
          <p><strong>票种：</strong>{{ currentTierObj.name }} ({{ currentTierObj.zh }})</p>
          <p><strong>数量：</strong>{{ ticketQty }} 张</p>
          <p><strong>场次：</strong>RAW//2026 · 10月16-18日 · 西岸旧船厂仓库</p>
          <div class="nb-total-bar">
            <span>TOTAL 合计</span>
            <span>¥{{ totalPrice }}</span>
          </div>
          <button class="nb-btn-black nb-full-w" @click="showPassModal = false">
            确认锁票（演示）✓
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.nb-root {
  min-height: 100vh;
  background-color: #fffdf5;
  background-image: radial-gradient(#0d0d0d 1px, transparent 1px);
  background-size: 20px 20px;
  color: #0d0d0d;
  font-family: 'IBM Plex Mono', 'Noto Sans SC', monospace;
  padding-bottom: 100px;
}

.nb-wrap {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 28px;
}

.nb-marquee {
  background: #0d0d0d;
  color: #ffe600;
  border-bottom: 3px solid #0d0d0d;
  overflow: hidden;
  white-space: nowrap;
  padding: 10px 0;
  font-family: 'Archivo Black', sans-serif;
  font-size: 13px;
  letter-spacing: 0.08em;
}

.nb-marquee-track {
  display: inline-flex;
  gap: 40px;
  animation: nb-scroll 24s linear infinite;
}

@keyframes nb-scroll {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}

.nb-header {
  background: #fffdf5;
  border-bottom: 3px solid #0d0d0d;
  position: sticky;
  top: 0;
  z-index: 15;
}

.nb-header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  padding-bottom: 16px;
  gap: 16px;
}

.nb-brand {
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-family: 'Archivo Black', sans-serif;
  font-size: 26px;
}

.nb-brand-box {
  background: #ffe600;
  border: 3px solid #0d0d0d;
  padding: 2px 10px;
  box-shadow: 4px 4px 0 #0d0d0d;
}

.nb-nav {
  display: flex;
  gap: 24px;
}

.nb-nav-link {
  text-decoration: none;
  font-weight: 700;
  font-size: 14px;
  padding: 4px 8px;
}

.nb-nav-link:hover {
  background: #ffe600;
  box-shadow: 3px 3px 0 #0d0d0d;
}

.nb-cta-sm {
  background: #ff2a6d;
  color: #fff;
  border: 3px solid #0d0d0d;
  padding: 10px 18px;
  font-weight: 700;
  font-size: 13px;
  box-shadow: 4px 4px 0 #0d0d0d;
  transition: transform 0.12s, box-shadow 0.12s;
}

.nb-cta-sm:hover {
  transform: translate(2px, 2px);
  box-shadow: 2px 2px 0 #0d0d0d;
}

.nb-hero {
  display: grid;
  grid-template-columns: minmax(0, 1.25fr) minmax(300px, 0.8fr);
  gap: 40px;
  padding: 54px 0 42px;
  align-items: center;
}

.nb-sticker {
  display: inline-block;
  border: 3px solid #0d0d0d;
  padding: 6px 14px;
  font-weight: 700;
  font-size: 13px;
  box-shadow: 5px 5px 0 #0d0d0d;
  transform: rotate(-2deg);
  margin-bottom: 22px;
}

.nb-sticker-pink {
  background: #ff2a6d;
  color: #fff;
}

.nb-hero-left {
  min-width: 0;
}

.nb-hero-title {
  margin: 0 0 22px;
  font-family: 'Archivo Black', 'Syne', sans-serif;
  font-size: clamp(38px, 4.6vw, 62px);
  line-height: 1.02;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.nb-highlight {
  background: #ffe600;
  padding: 0 12px;
  border: 4px solid #0d0d0d;
  display: inline-block;
  box-shadow: 6px 6px 0 #0d0d0d;
}

.nb-hero-desc {
  font-size: 16px;
  line-height: 1.75;
  max-width: 520px;
  background: #fff;
  border: 3px solid #0d0d0d;
  padding: 18px 20px;
  box-shadow: 6px 6px 0 #0d0d0d;
  margin-bottom: 28px;
}

.nb-hero-btns {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.nb-btn-black,
.nb-btn-yellow {
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 15px 26px;
  font-weight: 700;
  font-size: 15px;
  border: 3px solid #0d0d0d;
  box-shadow: 6px 6px 0 #0d0d0d;
  transition: transform 0.12s, box-shadow 0.12s;
}

.nb-btn-black {
  background: #0d0d0d;
  color: #ffe600;
}

.nb-btn-yellow {
  background: #ffe600;
  color: #0d0d0d;
}

.nb-btn-black:hover,
.nb-btn-yellow:hover {
  transform: translate(3px, 3px);
  box-shadow: 3px 3px 0 #0d0d0d;
}

.nb-poster {
  background: #0057ff;
  border: 4px solid #0d0d0d;
  box-shadow: 10px 10px 0 #0d0d0d;
  padding: 18px;
  color: #fff;
}

.nb-poster-top,
.nb-poster-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 700;
  font-size: 13px;
}

.nb-poster-top {
  margin-bottom: 14px;
}

.nb-poster-bottom {
  margin-top: 14px;
}

.nb-poster-graphic {
  border: 3px solid #0d0d0d;
  background: #0d0d0d;
}

.nb-svg {
  display: block;
  width: 100%;
  height: auto;
}

.nb-tag-blue {
  background: #ffe600;
  color: #0d0d0d;
  padding: 4px 10px;
  border: 2px solid #0d0d0d;
}

.nb-section {
  padding: 44px 0;
}

.nb-sec-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 24px;
}

.nb-sec-title {
  margin: 0;
  font-family: 'Archivo Black', 'Noto Sans SC', sans-serif;
  font-size: 30px;
  background: #0d0d0d;
  color: #fffdf5;
  padding: 8px 18px;
  box-shadow: 6px 6px 0 #ff2a6d;
}

.nb-tabs {
  display: flex;
  gap: 10px;
}

.nb-tab {
  background: #fff;
  border: 3px solid #0d0d0d;
  padding: 10px 18px;
  font-weight: 700;
  font-size: 14px;
  box-shadow: 4px 4px 0 #0d0d0d;
}

.nb-tab.active {
  background: #ffe600;
  transform: translate(2px, 2px);
  box-shadow: 2px 2px 0 #0d0d0d;
}

.nb-schedule-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.nb-schedule-row {
  display: grid;
  grid-template-columns: 110px 1.4fr 160px 150px;
  align-items: center;
  gap: 16px;
  background: #fff;
  border: 3px solid #0d0d0d;
  padding: 16px 20px;
  box-shadow: 6px 6px 0 #0d0d0d;
  transition: transform 0.14s, box-shadow 0.14s;
}

.nb-schedule-row:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0 #0d0d0d;
  background: #fff9cc;
}

.nb-time-pill {
  background: #0d0d0d;
  color: #ffe600;
  padding: 6px 10px;
  text-align: center;
  font-weight: 700;
}

.nb-artist-name {
  font-family: 'Syne', sans-serif;
  font-size: 22px;
  font-weight: 800;
}

.nb-stage-badge {
  display: inline-block;
  padding: 5px 10px;
  border: 2px solid #0d0d0d;
  font-weight: 700;
  font-size: 12px;
}

.nb-genre-col {
  font-weight: 700;
  text-align: right;
  font-size: 13px;
}

.nb-qty-control {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: #fff;
  border: 3px solid #0d0d0d;
  padding: 8px 14px;
  box-shadow: 4px 4px 0 #0d0d0d;
  font-weight: 700;
}

.nb-qty-btn {
  width: 32px;
  height: 32px;
  background: #ffe600;
  border: 2px solid #0d0d0d;
  font-weight: 800;
  font-size: 18px;
}

.nb-qty-num {
  min-width: 24px;
  text-align: center;
  font-size: 18px;
}

.nb-tiers-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.nb-tier-card {
  background: #fff;
  border: 3px solid #0d0d0d;
  padding: 24px;
  box-shadow: 7px 7px 0 #0d0d0d;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  transition: transform 0.14s, box-shadow 0.14s;
}

.nb-tier-card.selected {
  background: #ffe600;
  transform: translate(-3px, -3px);
  box-shadow: 10px 10px 0 #0d0d0d;
}

.nb-tier-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
}

.nb-tier-badge {
  background: #0d0d0d;
  color: #fff;
  padding: 4px 10px;
  font-size: 11px;
  font-weight: 700;
}

.nb-tier-price {
  font-family: 'Archivo Black', sans-serif;
  font-size: 30px;
}

.nb-tier-name {
  margin: 0 0 4px;
  font-family: 'Syne', sans-serif;
  font-size: 22px;
  font-weight: 800;
}

.nb-tier-zh {
  margin: 0 0 18px;
  font-weight: 700;
  color: #333;
}

.nb-perk-list {
  list-style: none;
  padding: 0;
  margin: 0 0 22px;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-size: 14px;
}

.nb-select-btn {
  width: 100%;
  padding: 12px;
  background: #0d0d0d;
  color: #fff;
  border: 3px solid #0d0d0d;
  font-weight: 700;
}

.nb-manifesto {
  margin-top: 32px;
  background: #0d0d0d;
  color: #fffdf5;
  border: 4px solid #0d0d0d;
  box-shadow: 10px 10px 0 #0057ff;
  padding: 44px 36px;
  position: relative;
}

.nb-manifesto-tag {
  display: inline-block;
  background: #ff2a6d;
  color: #fff;
  padding: 4px 12px;
  font-weight: 800;
  margin-bottom: 16px;
}

.nb-manifesto h2 {
  margin: 0;
  font-family: 'Archivo Black', 'Noto Sans SC', sans-serif;
  font-size: clamp(24px, 3.2vw, 38px);
  line-height: 1.45;
}

.nb-hl-pink {
  color: #ff2a6d;
}

.nb-hl-blue {
  color: #ffe600;
}

.nb-modal-bg {
  position: fixed;
  inset: 0;
  background: rgba(13, 13, 13, 0.7);
  z-index: 40;
  display: grid;
  place-items: center;
  padding: 20px;
}

.nb-modal {
  width: min(460px, 100%);
  background: #fffdf5;
  border: 4px solid #0d0d0d;
  box-shadow: 12px 12px 0 #ffe600;
}

.nb-modal-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  background: #ffe600;
  border-bottom: 3px solid #0d0d0d;
}

.nb-modal-head h3 {
  margin: 0;
}

.nb-close-x {
  background: #0d0d0d;
  color: #fff;
  border: none;
  width: 32px;
  height: 32px;
  font-weight: 700;
}

.nb-modal-body {
  padding: 22px 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.nb-total-bar {
  display: flex;
  justify-content: space-between;
  font-size: 24px;
  font-weight: 800;
  padding: 14px 0;
  border-top: 3px dashed #0d0d0d;
  border-bottom: 3px dashed #0d0d0d;
}

.nb-full-w {
  width: 100%;
}

@media (max-width: 900px) {
  .nb-hero,
  .nb-tiers-grid {
    grid-template-columns: 1fr;
  }
  .nb-schedule-row {
    grid-template-columns: 1fr 1fr;
  }
  .nb-nav {
    display: none;
  }
}
</style>
