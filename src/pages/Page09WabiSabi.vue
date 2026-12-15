<script setup>
import { ref } from 'vue'

const duskMode = ref(false)
const activeWork = ref(0)

const works = [
  {
    id: '01',
    title: '轻井泽 · 杉木茶亭',
    en: 'Karuizawa Cedar Pavilion',
    year: '2026',
    location: '长野 · 日本',
    area: '148 m²',
    material: '吉野杉 / 唐津和纸 / 枯山水碎石',
    note: '以四枚极细钢柱托起悬挑屋檐，让清晨雾气穿过障子纸门，室内外界限在光影中消融。',
  },
  {
    id: '02',
    title: '京都 · 苔庭静宅',
    en: 'Kyoto Moss Courtyard',
    year: '2025',
    location: '京都 · 日本',
    area: '215 m²',
    material: '硅藻土 / 黑谷和纸 / 烧杉板',
    note: '围绕一株百年红枫重新组织动线，每间居室仅开一扇低窗，坐下时恰好望见苔藓与落水。',
  },
  {
    id: '03',
    title: '大理 · 石与光之廊',
    en: 'Dali Stone Gallery',
    year: '2024',
    location: '云南 · 中国',
    area: '310 m²',
    material: '手工凿面青石 / 原生胡桃木 / 素水泥',
    note: '保留石材手工劈裂的自然肌理，用一道 18 米长的天窗将苍山日光引入静谧展廊。',
  },
]
</script>

<template>
  <div :class="['ws-root', { 'ws-dusk': duskMode }]">
    <div class="ws-wrap">
      <!-- Minimalist Top Header -->
      <header class="ws-header">
        <div class="ws-brand">
          <span class="ws-kanji">間</span>
          <div>
            <strong>MA ARCHITECTURE</strong>
            <span>空間與器物設計事務所</span>
          </div>
        </div>

        <nav class="ws-nav">
          <a href="#works">作品輯 WORKS</a>
          <a href="#philosophy">哲思 ABOUT</a>
          <button class="ws-light-toggle" @click="duskMode = !duskMode">
            {{ duskMode ? '☾ 暮色 DUSK' : '☀ 晨光 DAYLIGHT' }}
          </button>
        </nav>
      </header>

      <!-- Vertical & Asymmetric Hero -->
      <section class="ws-hero">
        <div class="ws-vertical-rail" aria-hidden="true">
          <span>靜 謐 と 餘 白 の 建 築</span>
          <span class="ws-seal">間</span>
        </div>

        <div class="ws-hero-main">
          <p class="ws-index">二〇二六 · 東京 / 京都 / 上海</p>
          <h1 class="ws-title">
            以留白容納光陰，<br />
            讓材質安靜說話。
          </h1>
          <p class="ws-desc">
            我們相信空間不必填滿。一面會呼吸的硅藻土牆、一縷隨午後偏移的側光、以及指尖觸及原木時的溫潤，已足夠構成讓人安頓身心的場所。
          </p>
          <div class="ws-metrics">
            <div>
              <span>成立年份</span>
              <strong>2016</strong>
            </div>
            <div>
              <span>建成項目</span>
              <strong>38</strong>
            </div>
            <div>
              <span>國際獎項</span>
              <strong>14</strong>
            </div>
          </div>
        </div>

        <div class="ws-hero-study">
          <svg viewBox="0 0 280 340" class="ws-study-svg" aria-hidden="true">
            <rect x="20" y="20" width="240" height="300" fill="none" stroke="currentColor" stroke-width="0.7" />
            <line x1="20" y1="220" x2="260" y2="220" stroke="currentColor" stroke-width="0.8" />
            <path d="M52 220 L52 118 L228 118 L228 220" fill="none" stroke="currentColor" stroke-width="1.2" />
            <path d="M36 118 L244 118" stroke="currentColor" stroke-width="2" />
            <line x1="140" y1="118" x2="140" y2="220" stroke="currentColor" stroke-width="0.7" stroke-dasharray="3 4" />
            <circle cx="194" cy="72" r="22" fill="none" stroke="currentColor" stroke-width="0.7" />
            <path d="M52 220 Q88 238 124 220 Q160 238 196 220 Q220 232 240 220" fill="none" stroke="currentColor" stroke-width="0.7" />
          </svg>
          <span class="ws-study-cap">ELEVATION STUDY · 01</span>
        </div>
      </section>

      <!-- Selected Works Interactive Section -->
      <section id="works" class="ws-works">
        <div class="ws-sec-head">
          <span>SELECTED WORKS</span>
          <h2>精選空間作品</h2>
        </div>

        <div class="ws-works-grid">
          <div class="ws-work-tabs">
            <button
              v-for="(w, i) in works"
              :key="w.id"
              :class="['ws-work-btn', { active: activeWork === i }]"
              @click="activeWork = i"
            >
              <span class="ws-work-num">{{ w.id }}</span>
              <div>
                <strong>{{ w.title }}</strong>
                <small>{{ w.en }} · {{ w.year }}</small>
              </div>
            </button>
          </div>

          <article class="ws-work-card">
            <div class="ws-work-top">
              <span class="ws-work-loc">{{ works[activeWork].location }}</span>
              <span class="ws-work-area">{{ works[activeWork].area }}</span>
            </div>
            <h3>{{ works[activeWork].title }}</h3>
            <p class="ws-work-en">{{ works[activeWork].en }}</p>
            <p class="ws-work-note">{{ works[activeWork].note }}</p>
            <div class="ws-material-line">
              <span>主要材質 MATERIALS</span>
              <p>{{ works[activeWork].material }}</p>
            </div>
          </article>
        </div>
      </section>

      <!-- Philosophy -->
      <section id="philosophy" class="ws-philosophy">
        <div class="ws-phi-item">
          <span>一 · 借景</span>
          <p>不試圖佔有自然，而是以簷廊與窗框邀請四季陰晴走入室內。</p>
        </div>
        <div class="ws-phi-item">
          <span>二 · 素材</span>
          <p>尊重木材、陶土與石材隨時間氧化包漿的真實痕跡。</p>
        </div>
        <div class="ws-phi-item">
          <span>三 · 尺度</span>
          <p>以人的坐姿、步幅與呼吸節律，丈量每一處通道與窗台高度。</p>
        </div>
      </section>

      <footer class="ws-footer">
        <span>間 MA-ARCHITECTURE STUDIO · KYOTO &amp; SHANGHAI</span>
        <span>QUIET SPACES FOR SLOW LIVING</span>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.ws-root {
  --ws-bg: #f7f5f0;
  --ws-surface: #eeeae1;
  --ws-ink: #1f1f1d;
  --ws-muted: #6e685e;
  --ws-line: rgba(31, 31, 29, 0.16);
  min-height: 100vh;
  background: var(--ws-bg);
  color: var(--ws-ink);
  font-family: 'Shippori Mincho', 'Noto Serif SC', serif;
  transition: background 0.5s ease, color 0.5s ease;
  padding-bottom: 112px;
}

.ws-dusk {
  --ws-bg: #1c1b19;
  --ws-surface: #252320;
  --ws-ink: #ece7de;
  --ws-muted: #a19a8e;
  --ws-line: rgba(236, 231, 222, 0.16);
}

.ws-wrap {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 32px;
}

.ws-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 34px 0 26px;
  border-bottom: 1px solid var(--ws-line);
  flex-wrap: wrap;
  gap: 16px;
}

.ws-brand {
  display: flex;
  align-items: center;
  gap: 16px;
}

.ws-kanji {
  width: 44px;
  height: 44px;
  border: 1px solid var(--ws-line);
  display: grid;
  place-items: center;
  font-size: 22px;
}

.ws-brand strong {
  display: block;
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 14px;
  letter-spacing: 0.24em;
  font-weight: 500;
}

.ws-brand span {
  font-size: 12px;
  color: var(--ws-muted);
  letter-spacing: 0.14em;
}

.ws-nav {
  display: flex;
  align-items: center;
  gap: 28px;
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 13px;
}

.ws-nav a {
  text-decoration: none;
  color: var(--ws-muted);
  transition: color 0.25s;
}

.ws-nav a:hover {
  color: var(--ws-ink);
}

.ws-light-toggle {
  background: transparent;
  color: var(--ws-ink);
  border: 1px solid var(--ws-line);
  padding: 8px 16px;
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 12px;
  letter-spacing: 0.1em;
}

.ws-hero {
  display: grid;
  grid-template-columns: 64px 1.4fr 0.72fr;
  gap: 44px;
  padding: 64px 0 68px;
  border-bottom: 1px solid var(--ws-line);
  align-items: start;
}

.ws-vertical-rail {
  writing-mode: vertical-rl;
  display: flex;
  align-items: center;
  gap: 24px;
  font-size: 13px;
  letter-spacing: 0.4em;
  color: var(--ws-muted);
  padding-top: 8px;
}

.ws-seal {
  border: 1.5px solid #a44935;
  color: #a44935;
  padding: 4px 3px;
  font-size: 14px;
  letter-spacing: 0;
}

.ws-index {
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 12px;
  letter-spacing: 0.24em;
  color: var(--ws-muted);
  margin: 0 0 28px;
}

.ws-title {
  margin: 0 0 28px;
  font-size: clamp(32px, 4.2vw, 52px);
  font-weight: 400;
  line-height: 1.48;
  letter-spacing: 0.06em;
}

.ws-desc {
  margin: 0 0 42px;
  font-size: 15.5px;
  line-height: 2.15;
  color: var(--ws-muted);
  max-width: 560px;
}

.ws-metrics {
  display: flex;
  gap: 46px;
  padding-top: 24px;
  border-top: 1px solid var(--ws-line);
}

.ws-metrics span {
  display: block;
  font-size: 12px;
  color: var(--ws-muted);
  letter-spacing: 0.14em;
  margin-bottom: 6px;
}

.ws-metrics strong {
  font-family: 'Cormorant Garamond', serif;
  font-size: 34px;
  font-weight: 400;
}

.ws-hero-study {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.ws-study-svg {
  width: 100%;
  max-width: 260px;
  color: var(--ws-ink);
  opacity: 0.78;
}

.ws-study-cap {
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 11px;
  letter-spacing: 0.2em;
  color: var(--ws-muted);
}

.ws-works {
  padding: 64px 0;
  border-bottom: 1px solid var(--ws-line);
}

.ws-sec-head span {
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 11px;
  letter-spacing: 0.26em;
  color: var(--ws-muted);
}

.ws-sec-head h2 {
  margin: 8px 0 34px;
  font-size: 30px;
  font-weight: 400;
  letter-spacing: 0.14em;
}

.ws-works-grid {
  display: grid;
  grid-template-columns: 0.92fr 1.18fr;
  gap: 44px;
}

.ws-work-tabs {
  display: flex;
  flex-direction: column;
}

.ws-work-btn {
  display: flex;
  gap: 20px;
  align-items: baseline;
  text-align: left;
  background: transparent;
  border: none;
  border-bottom: 1px solid var(--ws-line);
  padding: 22px 10px;
  color: var(--ws-muted);
  transition: color 0.25s, padding-left 0.25s;
}

.ws-work-btn.active,
.ws-work-btn:hover {
  color: var(--ws-ink);
  padding-left: 18px;
}

.ws-work-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
}

.ws-work-btn strong {
  display: block;
  font-size: 19px;
  font-weight: 400;
  margin-bottom: 4px;
}

.ws-work-btn small {
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 12px;
  letter-spacing: 0.1em;
}

.ws-work-card {
  background: var(--ws-surface);
  padding: 40px;
  transition: background 0.5s ease;
}

.ws-work-top {
  display: flex;
  justify-content: space-between;
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 12px;
  letter-spacing: 0.16em;
  color: var(--ws-muted);
  margin-bottom: 18px;
}

.ws-work-card h3 {
  margin: 0 0 8px;
  font-size: 30px;
  font-weight: 400;
}

.ws-work-en {
  margin: 0 0 24px;
  font-family: 'Cormorant Garamond', serif;
  font-style: italic;
  font-size: 19px;
  color: var(--ws-muted);
}

.ws-work-note {
  margin: 0 0 32px;
  line-height: 2;
  font-size: 15px;
}

.ws-material-line {
  padding-top: 20px;
  border-top: 1px solid var(--ws-line);
}

.ws-material-line span {
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 11px;
  letter-spacing: 0.18em;
  color: var(--ws-muted);
}

.ws-material-line p {
  margin: 6px 0 0;
  font-size: 14px;
}

.ws-philosophy {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 36px;
  padding: 58px 0;
  border-bottom: 1px solid var(--ws-line);
}

.ws-phi-item span {
  display: block;
  font-size: 17px;
  margin-bottom: 14px;
  letter-spacing: 0.18em;
}

.ws-phi-item p {
  margin: 0;
  color: var(--ws-muted);
  line-height: 2;
  font-size: 14.5px;
}

.ws-footer {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  padding-top: 28px;
  font-family: 'Zen Kaku Gothic New', sans-serif;
  font-size: 11px;
  letter-spacing: 0.2em;
  color: var(--ws-muted);
}

@media (max-width: 900px) {
  .ws-hero,
  .ws-works-grid,
  .ws-philosophy {
    grid-template-columns: 1fr;
  }
  .ws-vertical-rail {
    writing-mode: horizontal-tb;
  }
}
</style>
