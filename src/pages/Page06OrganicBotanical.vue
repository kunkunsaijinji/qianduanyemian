<script setup>
import { ref, computed } from 'vue'

const selectedOrigin = ref(0)
const selectedGrind = ref('手冲中细研磨')
const bagWeight = ref('250g')
const bagAdded = ref(false)

const origins = [
  {
    name: '耶加雪菲 · 沃卡合作社',
    en: 'Ethiopia Yirgacheffe Worka',
    process: '水洗处理 · 浅度烘焙',
    altitude: '2,050m',
    price: 108,
    notes: ['白桃', '佛手柑', '茉莉花茶'],
    profile: { floral: 94, fruit: 86, sweet: 78, body: 58 },
    story: '清晨采摘全红熟果，经 72 小时高海拔山泉水洗与非洲高架床慢速日晒，冲煮时散发出宛如现剥白桃与清雅白茶的香气。',
  },
  {
    name: '巴拿马 · 波奎特艺伎',
    en: 'Panama Boquete Geisha',
    process: '日晒处理 · 浅中烘焙',
    altitude: '1,820m',
    price: 228,
    notes: ['橙花', '蜂蜜芒果', '乌龙茶韵'],
    profile: { floral: 98, fruit: 92, sweet: 90, body: 68 },
    story: '源自奇里基火山肥沃火山灰土壤，低温延长发展时间，呈现出饱满的熟芒果甜感与悠长的橙花蜜香。',
  },
  {
    name: '哥伦比亚 · 蕙兰粉红波旁',
    en: 'Colombia Huila Pink Bourbon',
    process: '厌氧蜜处理 · 中度烘焙',
    altitude: '1,920m',
    price: 138,
    notes: ['血橙', '焦糖布丁', '红茶醇厚'],
    profile: { floral: 72, fruit: 88, sweet: 95, body: 84 },
    story: '兼具红黄波旁基因的稀有品种，带皮厌氧发酵赋予其丝绸般的焦糖触感与明亮柑橘酸甜平衡。',
  },
]

const grinds = ['原豆不磨', '手冲中细研磨', '意式极细研磨', '冷萃粗研磨']
const weights = [
  { label: '250g', mult: 1 },
  { label: '500g', mult: 1.88 },
  { label: '1000g', mult: 3.55 },
]

const activeOrigin = computed(() => origins[selectedOrigin.value])
const activePrice = computed(() => {
  const w = weights.find((x) => x.label === bagWeight.value)
  return Math.round(activeOrigin.value.price * w.mult)
})

const addToBox = () => {
  bagAdded.value = true
  setTimeout(() => {
    bagAdded.value = false
  }, 2200)
}
</script>

<template>
  <div class="ob-root">
    <div class="ob-wrap">
      <!-- Header -->
      <header class="ob-nav">
        <div class="ob-brand">
          <svg viewBox="0 0 36 36" class="ob-leaf-icon" aria-hidden="true">
            <path d="M6 28 C8 12, 22 6, 30 6 C30 16, 24 28, 6 28 Z" fill="none" stroke="#243B2B" stroke-width="1.8" />
            <path d="M6 28 L26 10" stroke="#C65D3B" stroke-width="1.5" />
          </svg>
          <div>
            <strong>VERDANT &amp; CLAY</strong>
            <span>微批次手冲烘焙工坊</span>
          </div>
        </div>
        <nav class="ob-links">
          <a href="#origins">当季微批次</a>
          <a href="#craft">烘焙哲学</a>
          <a href="#subscribe">月度风味盒</a>
        </nav>
      </header>

      <!-- Hero -->
      <section class="ob-hero">
        <div class="ob-hero-copy">
          <span class="ob-pill">SMALL-BATCH ROASTERY · AUTUMN / WINTER</span>
          <h1 class="ob-title">
            把山野的风土，<br />
            烘焙进每一杯<em>温润日常</em>
          </h1>
          <p class="ob-desc">
            每周二与周五小锅现烘，48 小时养豆后直发。我们只挑选高海拔可持续庄园的当季微批次生豆，以克制的火力保留花果本味。
          </p>
          <div class="ob-hero-actions">
            <a href="#origins" class="ob-btn-terracotta">挑选当季风味豆 ↓</a>
            <span class="ob-fresh-note">✦ 现烘批次：2026.12.14 出炉</span>
          </div>
        </div>

        <div class="ob-hero-art">
          <div class="ob-arch-card">
            <svg viewBox="0 0 320 360" class="ob-botanical-svg" aria-hidden="true">
              <rect width="320" height="360" rx="160" fill="#EFE7D8" />
              <circle cx="160" cy="170" r="92" fill="#243B2B" />
              <path d="M160 250 C120 218, 92 172, 114 124 C132 88, 160 88, 160 88 C160 88, 188 88, 206 124 C228 172, 200 218, 160 250 Z" fill="#8EA38C" fill-opacity="0.55" />
              <path d="M160 264 L160 96" stroke="#F6F1E7" stroke-width="2" />
              <path d="M160 210 Q126 196 118 172" fill="none" stroke="#F6F1E7" stroke-width="1.6" />
              <path d="M160 184 Q194 170 202 146" fill="none" stroke="#F6F1E7" stroke-width="1.6" />
              <path d="M160 156 Q128 144 122 126" fill="none" stroke="#F6F1E7" stroke-width="1.6" />
              <circle cx="234" cy="242" r="24" fill="#C65D3B" />
              <circle cx="96" cy="256" r="14" fill="#DF9E42" />
            </svg>
            <div class="ob-arch-badge">
              <span>ROAST CURVE</span>
              <strong>Light — Medium</strong>
            </div>
          </div>
        </div>
      </section>

      <!-- Interactive Origin Explorer -->
      <section id="origins" class="ob-origins">
        <div class="ob-sec-head">
          <span class="ob-kicker">SEASONAL SINGLE ORIGINS</span>
          <h2>当季微批次风味图鉴</h2>
        </div>

        <div class="ob-explorer-grid">
          <div class="ob-origin-tabs">
            <button
              v-for="(item, i) in origins"
              :key="item.name"
              :class="['ob-origin-btn', { active: selectedOrigin === i }]"
              @click="selectedOrigin = i"
            >
              <div class="ob-origin-top">
                <strong>{{ item.name }}</strong>
                <span class="ob-alt">{{ item.altitude }}</span>
              </div>
              <span class="ob-origin-proc">{{ item.process }}</span>
            </button>
          </div>

          <div class="ob-detail-card">
            <div class="ob-detail-head">
              <div>
                <span class="ob-kicker">{{ activeOrigin.en }}</span>
                <h3>{{ activeOrigin.name }}</h3>
              </div>
              <div class="ob-price-tag">¥{{ activePrice }}</div>
            </div>

            <p class="ob-story">{{ activeOrigin.story }}</p>

            <div class="ob-notes-row">
              <span v-for="n in activeOrigin.notes" :key="n" class="ob-note-chip">{{ n }}</span>
            </div>

            <div class="ob-bars">
              <div class="ob-bar-item">
                <span>花香 Floral</span>
                <div class="ob-track"><div class="ob-fill ob-fill-moss" :style="{ width: activeOrigin.profile.floral + '%' }"></div></div>
              </div>
              <div class="ob-bar-item">
                <span>果韵 Fruit</span>
                <div class="ob-track"><div class="ob-fill ob-fill-terra" :style="{ width: activeOrigin.profile.fruit + '%' }"></div></div>
              </div>
              <div class="ob-bar-item">
                <span>甜感 Sweet</span>
                <div class="ob-track"><div class="ob-fill ob-fill-honey" :style="{ width: activeOrigin.profile.sweet + '%' }"></div></div>
              </div>
              <div class="ob-bar-item">
                <span>醇厚 Body</span>
                <div class="ob-track"><div class="ob-fill ob-fill-sage" :style="{ width: activeOrigin.profile.body + '%' }"></div></div>
              </div>
            </div>

            <div class="ob-config-grid">
              <div>
                <label class="ob-cfg-label">研磨方式</label>
                <div class="ob-chip-group">
                  <button
                    v-for="g in grinds"
                    :key="g"
                    :class="['ob-chip-btn', { active: selectedGrind === g }]"
                    @click="selectedGrind = g"
                  >
                    {{ g }}
                  </button>
                </div>
              </div>
              <div>
                <label class="ob-cfg-label">克重规格</label>
                <div class="ob-chip-group">
                  <button
                    v-for="w in weights"
                    :key="w.label"
                    :class="['ob-chip-btn', { active: bagWeight === w.label }]"
                    @click="bagWeight = w.label"
                  >
                    {{ w.label }}
                  </button>
                </div>
              </div>
            </div>

            <div class="ob-buy-row">
              <button class="ob-btn-terracotta" @click="addToBox">
                {{ bagAdded ? '✓ 已加入手冲风味盒' : `加入风味盒 · ¥${activePrice}` }}
              </button>
              <span class="ob-grind-summary">当前：{{ bagWeight }} / {{ selectedGrind }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Craftsmanship Cards -->
      <section id="craft" class="ob-craft">
        <div class="ob-craft-card">
          <span class="ob-craft-num">01</span>
          <h3>直采可追溯庄园</h3>
          <p>每一袋咖啡均附带庄园海拔、处理法与采摘批次编号，确保高于公平贸易标准的采购回馈。</p>
        </div>
        <div class="ob-craft-card">
          <span class="ob-craft-num">02</span>
          <h3>热风精准浅烘</h3>
          <p>使用 5kg 铸铁半热风烘焙机，实时监测升温率 RoR，避免焦苦碳化，完整保留花果精油。</p>
        </div>
        <div class="ob-craft-card">
          <span class="ob-craft-num">03</span>
          <h3>可降解牛皮纸包装</h3>
          <p>采用植物纤维单向排气阀与无塑牛皮纸袋，保留咖啡香气的同时温柔对待土地。</p>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.ob-root {
  min-height: 100vh;
  background:
    radial-gradient(circle at 12% 18%, rgba(142, 163, 140, 0.22), transparent 45%),
    radial-gradient(circle at 86% 78%, rgba(198, 93, 59, 0.14), transparent 45%),
    #f6f1e7;
  color: #243b2b;
  font-family: 'Jost', 'Noto Sans SC', sans-serif;
  padding-bottom: 108px;
}

.ob-wrap {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 28px;
}

.ob-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 26px 0;
  border-bottom: 1px solid rgba(36, 59, 43, 0.14);
  flex-wrap: wrap;
  gap: 14px;
}

.ob-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.ob-leaf-icon {
  width: 34px;
  height: 34px;
}

.ob-brand strong {
  display: block;
  font-family: 'Fraunces', serif;
  font-size: 20px;
  letter-spacing: 0.04em;
}

.ob-brand span {
  font-size: 12px;
  color: #5e6d5e;
}

.ob-links {
  display: flex;
  gap: 28px;
}

.ob-links a {
  text-decoration: none;
  font-size: 15px;
  color: #354b38;
}

.ob-links a:hover {
  color: #c65d3b;
}

.ob-hero {
  display: grid;
  grid-template-columns: 1.2fr 0.85fr;
  gap: 48px;
  padding: 52px 0 56px;
  align-items: center;
}

.ob-pill {
  display: inline-block;
  padding: 7px 16px;
  border-radius: 999px;
  background: #e7dfd0;
  color: #243b2b;
  font-size: 12px;
  letter-spacing: 0.12em;
  margin-bottom: 20px;
}

.ob-title {
  margin: 0 0 20px;
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: clamp(38px, 5vw, 62px);
  line-height: 1.18;
  font-weight: 600;
}

.ob-title em {
  color: #c65d3b;
  font-style: italic;
}

.ob-desc {
  margin: 0 0 28px;
  font-size: 16.5px;
  line-height: 1.85;
  color: #495a4b;
  max-width: 520px;
}

.ob-hero-actions {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.ob-btn-terracotta {
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #c65d3b;
  color: #fffaf3;
  border: none;
  padding: 14px 28px;
  border-radius: 999px;
  font-size: 15px;
  font-weight: 500;
  transition: background 0.2s, transform 0.2s;
}

.ob-btn-terracotta:hover {
  background: #ad4b2b;
  transform: translateY(-1px);
}

.ob-fresh-note {
  font-size: 13.5px;
  color: #6b5842;
}

.ob-arch-card {
  position: relative;
  max-width: 340px;
  margin: 0 auto;
}

.ob-botanical-svg {
  width: 100%;
  height: auto;
  display: block;
  box-shadow: 0 22px 48px rgba(36, 59, 43, 0.12);
}

.ob-arch-badge {
  position: absolute;
  bottom: 18px;
  left: -18px;
  background: #fffdf8;
  padding: 12px 18px;
  border-radius: 18px;
  box-shadow: 0 12px 28px rgba(36, 59, 43, 0.12);
}

.ob-arch-badge span {
  display: block;
  font-size: 10.5px;
  letter-spacing: 0.14em;
  color: #7d6e5d;
}

.ob-arch-badge strong {
  font-family: 'Fraunces', serif;
  color: #243b2b;
}

.ob-sec-head {
  margin-bottom: 26px;
}

.ob-kicker {
  font-size: 12px;
  letter-spacing: 0.14em;
  color: #8a6c4e;
}

.ob-sec-head h2 {
  margin: 6px 0 0;
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: 34px;
}

.ob-explorer-grid {
  display: grid;
  grid-template-columns: 0.85fr 1.25fr;
  gap: 28px;
  align-items: start;
}

.ob-origin-tabs {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ob-origin-btn {
  text-align: left;
  background: #efe7d8;
  border: 1.5px solid transparent;
  border-radius: 22px;
  padding: 20px 22px;
  color: #243b2b;
  transition: all 0.2s;
}

.ob-origin-btn.active,
.ob-origin-btn:hover {
  background: #fffdf8;
  border-color: #c65d3b;
  box-shadow: 0 12px 28px rgba(36, 59, 43, 0.08);
}

.ob-origin-top {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 6px;
}

.ob-origin-top strong {
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: 19px;
}

.ob-alt {
  font-size: 12.5px;
  color: #8b6a4e;
}

.ob-origin-proc {
  font-size: 13.5px;
  color: #5b6a5c;
}

.ob-detail-card {
  background: #fffdf8;
  border-radius: 28px;
  padding: 32px;
  box-shadow: 0 18px 44px rgba(36, 59, 43, 0.08);
}

.ob-detail-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}

.ob-detail-head h3 {
  margin: 6px 0 0;
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: 28px;
}

.ob-price-tag {
  font-family: 'Fraunces', serif;
  font-size: 30px;
  color: #c65d3b;
  font-weight: 600;
}

.ob-story {
  color: #4f5e51;
  line-height: 1.8;
  margin: 0 0 18px;
}

.ob-notes-row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 22px;
}

.ob-note-chip {
  background: #f3eadc;
  color: #7a4930;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 500;
}

.ob-bars {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px 24px;
  margin-bottom: 24px;
}

.ob-bar-item span {
  display: block;
  font-size: 12.5px;
  margin-bottom: 6px;
  color: #5b6a5c;
}

.ob-track {
  height: 8px;
  background: #efe7d8;
  border-radius: 999px;
  overflow: hidden;
}

.ob-fill {
  height: 100%;
  border-radius: 999px;
  transition: width 0.35s ease;
}

.ob-fill-moss { background: #243b2b; }
.ob-fill-terra { background: #c65d3b; }
.ob-fill-honey { background: #df9e42; }
.ob-fill-sage { background: #8ea38c; }

.ob-config-grid {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 20px;
  margin-bottom: 24px;
}

.ob-cfg-label {
  display: block;
  font-size: 12.5px;
  color: #6b7b6c;
  margin-bottom: 8px;
}

.ob-chip-group {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.ob-chip-btn {
  background: #f4eee3;
  border: 1px solid rgba(36, 59, 43, 0.14);
  padding: 7px 12px;
  border-radius: 999px;
  font-size: 13px;
  color: #243b2b;
}

.ob-chip-btn.active {
  background: #243b2b;
  color: #f6f1e7;
}

.ob-buy-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding-top: 18px;
  border-top: 1px solid rgba(36, 59, 43, 0.1);
}

.ob-grind-summary {
  font-size: 13px;
  color: #6b7b6c;
}

.ob-craft {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
  margin-top: 52px;
}

.ob-craft-card {
  background: #efe7d8;
  border-radius: 26px;
  padding: 28px;
}

.ob-craft-num {
  font-family: 'Fraunces', serif;
  font-style: italic;
  color: #c65d3b;
  font-size: 20px;
}

.ob-craft-card h3 {
  margin: 10px 0 10px;
  font-family: 'Fraunces', 'Noto Serif SC', serif;
  font-size: 21px;
}

.ob-craft-card p {
  margin: 0;
  line-height: 1.8;
  color: #4d5d4f;
  font-size: 14.5px;
}

@media (max-width: 920px) {
  .ob-hero,
  .ob-explorer-grid,
  .ob-bars,
  .ob-config-grid,
  .ob-craft {
    grid-template-columns: 1fr;
  }
}
</style>
