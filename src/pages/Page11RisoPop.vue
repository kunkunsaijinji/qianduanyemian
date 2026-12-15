<script setup>
import { ref } from 'vue'

const drumA = ref('#FF595E')
const drumB = ref('#1982C4')
const misregistration = ref(6)
const bag = ref([])
const drawerOpen = ref(false)

const risoInks = [
  { name: '荧光珊瑚 Fluorescent Coral', hex: '#FF595E' },
  { name: '孔版湖蓝 Riso Teal', hex: '#1982C4' },
  { name: '向日葵黄 Sunflower', hex: '#FFCA3A' },
  { name: '薄荷绿 Mint', hex: '#2EC4B6' },
  { name: '荧光紫罗兰 Violet', hex: '#8338EC' },
]

const zines = [
  { id: 1, code: 'Z-01', title: '城市野猫图鉴 ZINE', pages: '36P 两色孔版', price: 68, color: '#FFCA3A' },
  { id: 2, code: 'P-02', title: 'A3 植物波普丝网海报', pages: '240g 蛋壳纹艺术纸', price: 98, color: '#1982C4' },
  { id: 3, code: 'B-03', title: '荧光套印托特帆布包', pages: '14oz 未漂白原胚棉', price: 118, color: '#FF595E' },
]

const addToBag = (item) => {
  bag.value.push(item)
  drawerOpen.value = true
}

const removeFromBag = (idx) => {
  bag.value.splice(idx, 1)
}
</script>

<template>
  <div class="rp-root">
    <div class="rp-wrap">
      <!-- Header -->
      <header class="rp-header">
        <div class="rp-logo">
          <span class="rp-stamp">INKLAB</span>
          <span class="rp-logo-sub">PRESS &amp; ZINE SHOP</span>
        </div>
        <nav class="rp-nav">
          <a href="#lab">滚筒调色台</a>
          <a href="#shop">文创市集</a>
          <button class="rp-bag-pill" @click="drawerOpen = true">
            PRINT BAG ({{ bag.length }})
          </button>
        </nav>
      </header>

      <!-- Hero + Live Risograph Press Playground -->
      <section id="lab" class="rp-hero">
        <div class="rp-hero-left">
          <div class="rp-sticker-yellow">✦ 2-DRUM RISOGRAPH PRINT STUDIO</div>
          <h1 class="rp-title">
            INK SHIFT<br />
            <span class="rp-misprint">PRINT</span> CLUB
          </h1>
          <p class="rp-desc">
            迷恋大豆油墨的半调网点与 2 毫米手工套印错位。我们是一家独立孔版印刷工作室，印制插画海报、摄影书与限量艺术 Zine。
          </p>

          <!-- Interactive Drum Switcher -->
          <div class="rp-lab-box">
            <div class="rp-lab-head">LIVE RISO PRESS / 实时双滚筒试印机</div>
            <div class="rp-drum-row">
              <div>
                <span class="rp-lbl">滚筒 A (DRUM 1)</span>
                <div class="rp-inks">
                  <button
                    v-for="ink in risoInks"
                    :key="'a' + ink.hex"
                    :class="['rp-ink-dot', { active: drumA === ink.hex }]"
                    :style="{ background: ink.hex }"
                    @click="drumA = ink.hex"
                  ></button>
                </div>
              </div>
              <div>
                <span class="rp-lbl">滚筒 B (DRUM 2)</span>
                <div class="rp-inks">
                  <button
                    v-for="ink in risoInks"
                    :key="'b' + ink.hex"
                    :class="['rp-ink-dot', { active: drumB === ink.hex }]"
                    :style="{ background: ink.hex }"
                    @click="drumB = ink.hex"
                  ></button>
                </div>
              </div>
            </div>
            <div class="rp-shift-row">
              <span class="rp-lbl">套印错位量 OFFSET: {{ misregistration }}px</span>
              <input v-model="misregistration" type="range" min="0" max="18" class="rp-slider" />
            </div>
          </div>
        </div>

        <!-- Live Risograph Poster Preview -->
        <div class="rp-poster-wrap">
          <div
            class="rp-poster"
            :style="{
              '--drum-a': drumA,
              '--drum-b': drumB,
              '--offset': misregistration + 'px'
            }"
          >
            <div class="rp-poster-meta">
              <span>EDITION 088/200</span>
              <span>RISO MZ-770</span>
            </div>
            <div class="rp-graphic-stack">
              <svg viewBox="0 0 280 260" class="rp-layer rp-layer-a" aria-hidden="true">
                <circle cx="140" cy="116" r="78" fill="currentColor" />
                <path d="M36 226 L110 100 L184 226 Z" fill="currentColor" />
                <rect x="164" y="42" width="76" height="76" fill="currentColor" />
              </svg>
              <svg viewBox="0 0 280 260" class="rp-layer rp-layer-b" aria-hidden="true">
                <circle cx="140" cy="116" r="78" fill="none" stroke="currentColor" stroke-width="10" stroke-dasharray="12 8" />
                <path d="M96 226 L170 100 L244 226 Z" fill="currentColor" />
                <circle cx="202" cy="80" r="24" fill="currentColor" />
              </svg>
            </div>
            <div class="rp-poster-foot">
              <strong>INKLAB FAIR</strong>
              <span>TWO-DRUM SOY INK PRINT</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Print Shop Catalog -->
      <section id="shop" class="rp-shop">
        <div class="rp-shop-head">
          <h2>FRESH FROM THE PRESS / 新鲜出炉</h2>
          <span class="rp-halftone-pill"> soy ink · hand numbered </span>
        </div>

        <div class="rp-shop-grid">
          <article v-for="item in zines" :key="item.id" class="rp-item-card">
            <div class="rp-item-banner" :style="{ background: item.color }">
              <span>{{ item.code }}</span>
            </div>
            <div class="rp-item-body">
              <span class="rp-item-sub">{{ item.pages }}</span>
              <h3>{{ item.title }}</h3>
              <div class="rp-item-foot">
                <strong>¥{{ item.price }}</strong>
                <button class="rp-add-btn" @click="addToBag(item)">+ 装袋</button>
              </div>
            </div>
          </article>
        </div>
      </section>
    </div>

    <!-- Print Bag Drawer -->
    <div v-if="drawerOpen" class="rp-drawer-bg" @click.self="drawerOpen = false">
      <div class="rp-drawer">
        <div class="rp-drawer-head">
          <h3>PRINT BAG ({{ bag.length }})</h3>
          <button class="rp-close-btn" @click="drawerOpen = false">✕</button>
        </div>
        <div v-if="bag.length === 0" class="rp-empty">
          印袋还是空的，挑几本 Zine 或海报吧！
        </div>
        <div v-else class="rp-bag-list">
          <div v-for="(item, idx) in bag" :key="idx" class="rp-bag-row">
            <div>
              <strong>{{ item.title }}</strong>
              <span>¥{{ item.price }}</span>
            </div>
            <button class="rp-rm-btn" @click="removeFromBag(idx)">移除</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.rp-root {
  min-height: 100vh;
  background-color: #faf4e6;
  background-image: radial-gradient(rgba(25, 23, 37, 0.09) 1px, transparent 1px);
  background-size: 12px 12px;
  color: #191725;
  font-family: 'Rubik', 'Noto Sans SC', sans-serif;
  padding-bottom: 112px;
}

.rp-wrap {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 28px;
}

.rp-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 0;
  border-bottom: 3px solid #191725;
  flex-wrap: wrap;
  gap: 14px;
}

.rp-logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.rp-stamp {
  background: #ff595e;
  color: #fffdf7;
  padding: 6px 14px;
  font-family: 'Bungee', sans-serif;
  font-size: 20px;
  box-shadow: -4px 4px 0 #1982c4;
  transform: rotate(-2deg);
  display: inline-block;
}

.rp-logo-sub {
  font-family: 'Bungee', sans-serif;
  font-size: 13px;
  letter-spacing: 0.06em;
}

.rp-nav {
  display: flex;
  align-items: center;
  gap: 22px;
}

.rp-nav a {
  text-decoration: none;
  font-weight: 700;
  font-size: 14px;
}

.rp-bag-pill {
  background: #ffca3a;
  color: #191725;
  border: 2.5px solid #191725;
  padding: 9px 18px;
  border-radius: 999px;
  font-family: 'Bungee', sans-serif;
  font-size: 12px;
  box-shadow: -4px 4px 0 #ff595e;
}

.rp-hero {
  display: grid;
  grid-template-columns: 1.18fr 0.85fr;
  gap: 44px;
  padding: 48px 0 54px;
  align-items: center;
}

.rp-sticker-yellow {
  display: inline-block;
  background: #ffca3a;
  border: 2.5px solid #191725;
  padding: 6px 14px;
  border-radius: 999px;
  font-weight: 700;
  font-size: 12px;
  margin-bottom: 18px;
  box-shadow: -4px 4px 0 #1982c4;
}

.rp-title {
  margin: 0 0 18px;
  font-family: 'Bungee', sans-serif;
  font-size: clamp(42px, 6.2vw, 76px);
  line-height: 1.02;
}

.rp-misprint {
  color: #ff595e;
  text-shadow: -4px 4px 0 #1982c4;
}

.rp-desc {
  font-size: 16px;
  line-height: 1.8;
  max-width: 520px;
  margin: 0 0 26px;
  color: #363347;
}

.rp-lab-box {
  background: #fffdf7;
  border: 2.5px solid #191725;
  padding: 20px;
  box-shadow: -6px 6px 0 #ffca3a;
}

.rp-lab-head {
  font-family: 'Bungee', 'Noto Sans SC', sans-serif;
  font-size: 13px;
  margin-bottom: 14px;
  color: #1982c4;
}

.rp-drum-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 14px;
}

.rp-lbl {
  display: block;
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 8px;
}

.rp-inks {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.rp-ink-dot {
  width: 26px;
  height: 26px;
  border-radius: 50%;
  border: 2px solid #191725;
}

.rp-ink-dot.active {
  outline: 2.5px solid #191725;
  outline-offset: 2px;
}

.rp-shift-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding-top: 10px;
  border-top: 1.5px dashed rgba(25, 23, 37, 0.25);
}

.rp-slider {
  width: 170px;
  accent-color: #ff595e;
}

.rp-poster {
  background: #fffdf7;
  border: 3px solid #191725;
  padding: 22px;
  box-shadow: -10px 10px 0 var(--drum-a), 10px -10px 0 var(--drum-b);
}

.rp-poster-meta,
.rp-poster-foot {
  display: flex;
  justify-content: space-between;
  font-family: 'Bungee', sans-serif;
  font-size: 11px;
}

.rp-graphic-stack {
  position: relative;
  margin: 12px 0;
}

.rp-layer {
  width: 100%;
  height: auto;
  display: block;
}

.rp-layer-a {
  color: var(--drum-a);
}

.rp-layer-b {
  position: absolute;
  inset: 0;
  color: var(--drum-b);
  mix-blend-mode: multiply;
  transform: translate(var(--offset), calc(var(--offset) * -0.6));
}

.rp-poster-foot {
  border-top: 2px solid #191725;
  padding-top: 10px;
}

.rp-shop {
  padding-top: 24px;
}

.rp-shop-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 22px;
}

.rp-shop-head h2 {
  margin: 0;
  font-family: 'Bungee', 'Noto Sans SC', sans-serif;
  font-size: 24px;
}

.rp-halftone-pill {
  background: #1982c4;
  color: #fff;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
}

.rp-shop-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.rp-item-card {
  background: #fffdf7;
  border: 2.5px solid #191725;
  box-shadow: -6px 6px 0 #1982c4;
  overflow: hidden;
}

.rp-item-banner {
  height: 112px;
  border-bottom: 2.5px solid #191725;
  display: flex;
  align-items: flex-end;
  padding: 14px;
  font-family: 'Bungee', sans-serif;
  font-size: 26px;
  color: #fffdf7;
  text-shadow: -2px 2px 0 #191725;
}

.rp-item-body {
  padding: 18px;
}

.rp-item-sub {
  font-size: 12px;
  font-weight: 700;
  color: #6b677d;
}

.rp-item-body h3 {
  margin: 6px 0 18px;
  font-size: 19px;
}

.rp-item-foot {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.rp-item-foot strong {
  font-family: 'Bungee', sans-serif;
  font-size: 20px;
}

.rp-add-btn {
  background: #191725;
  color: #ffca3a;
  border: none;
  padding: 8px 16px;
  border-radius: 999px;
  font-weight: 700;
}

.rp-drawer-bg {
  position: fixed;
  inset: 0;
  background: rgba(25, 23, 37, 0.55);
  z-index: 40;
  display: flex;
  justify-content: flex-end;
}

.rp-drawer {
  width: min(380px, 100%);
  background: #fffdf7;
  border-left: 3px solid #191725;
  padding: 24px;
}

.rp-drawer-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 14px;
  border-bottom: 2px solid #191725;
  margin-bottom: 16px;
}

.rp-close-btn {
  background: #191725;
  color: #fff;
  border: none;
  width: 30px;
  height: 30px;
}

.rp-bag-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.rp-bag-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background: #faf4e6;
  border: 2px solid #191725;
}

.rp-bag-row strong {
  display: block;
  font-size: 14px;
}

.rp-bag-row span {
  font-size: 13px;
  color: #ff595e;
  font-weight: 700;
}

.rp-rm-btn {
  background: transparent;
  border: 1.5px solid #191725;
  padding: 4px 10px;
  font-size: 12px;
}

@media (max-width: 900px) {
  .rp-hero,
  .rp-shop-grid,
  .rp-drum-row {
    grid-template-columns: 1fr;
  }
}
</style>
