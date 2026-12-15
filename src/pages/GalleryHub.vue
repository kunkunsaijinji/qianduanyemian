<script setup>
import { ref, computed } from 'vue'
import { stylesCatalog } from '../data/stylesCatalog.js'

const emit = defineEmits(['select'])

const filter = ref('all')
const filteredStyles = computed(() => {
  if (filter.value === 'all') return stylesCatalog
  return stylesCatalog.filter((s) => s.theme === filter.value)
})
const lightCount = computed(() => stylesCatalog.filter((s) => s.theme === 'light').length)
const darkCount = computed(() => stylesCatalog.filter((s) => s.theme === 'dark').length)
</script>

<template>
  <div class="gh-root">
    <div class="gh-wrap">
      <!-- Hero -->
      <header class="gh-hero">
        <div class="gh-hero-top">
          <span class="gh-kicker">STYLE ATLAS · {{ stylesCatalog.length }} DISTINCT FRONTEND SYSTEMS</span>
          <div class="gh-filters">
            <button :class="['gh-f-btn', { active: filter === 'all' }]" @click="filter = 'all'">
              全部 ({{ stylesCatalog.length }})
            </button>
            <button :class="['gh-f-btn', { active: filter === 'light' }]" @click="filter = 'light'">
              亮色主题 ({{ lightCount }})
            </button>
            <button :class="['gh-f-btn', { active: filter === 'dark' }]" @click="filter = 'dark'">
              暗色主题 ({{ darkCount }})
            </button>
          </div>
        </div>

        <h1 class="gh-title">
          {{ stylesCatalog.length }} 种前端视觉风格展厅
        </h1>
        <p class="gh-subtitle">
          每个页面均独立构建了专属色彩体系、字体配对、空间构图与真实 Vue 交互——从合成器、命令行、几何构图器、风味轮、金融 K 线、战术沙盘，到智慧医院预约、ICU 实时监护、用药安全核查、急救 CPR 节拍器、正念呼吸疗愈与基因组变异解读。点击任意卡片进入全屏体验，右下角悬浮面板可随时切换。
        </p>
      </header>

      <!-- 12-Card Exhibition Grid -->
      <section class="gh-grid">
        <article
          v-for="item in filteredStyles"
          :key="item.id"
          class="gh-card"
          @click="emit('select', item.id)"
        >
          <!-- Mini Live Visual Specimen Banner -->
          <div
            class="gh-preview"
            :style="{
              backgroundColor: item.bg,
              color: item.ink,
              borderColor: item.theme === 'dark' ? 'rgba(255,255,255,0.12)' : 'rgba(0,0,0,0.12)'
            }"
          >
            <div class="gh-preview-top">
              <span class="gh-num">{{ item.id }}</span>
              <span class="gh-theme-pill">{{ item.theme === 'dark' ? 'DARK' : 'LIGHT' }}</span>
            </div>

            <div class="gh-specimen">
              <strong class="gh-spec-title">{{ item.nameEn }}</strong>
              <div class="gh-swatches">
                <span
                  v-for="c in item.palette"
                  :key="c"
                  class="gh-dot"
                  :style="{ backgroundColor: c }"
                ></span>
              </div>
            </div>

            <div class="gh-accent-bar" :style="{ backgroundColor: item.accent }"></div>
          </div>

          <!-- Info Body -->
          <div class="gh-body">
            <div class="gh-title-row">
              <h2>{{ item.nameZh }}</h2>
              <span class="gh-arrow">→</span>
            </div>
            <p class="gh-archetype">{{ item.archetype }}</p>
            <p class="gh-tagline">{{ item.tagline }}</p>

            <div class="gh-meta-box">
              <div class="gh-mono">FONT: {{ item.fontPair }}</div>
              <div class="gh-mono">FILE: src/pages/{{ item.file }}</div>
            </div>

            <div class="gh-tags">
              <span v-for="t in item.tags" :key="t" class="gh-tag">{{ t }}</span>
            </div>
          </div>
        </article>
      </section>
    </div>
  </div>
</template>

<style scoped>
.gh-root {
  min-height: 100vh;
  background: #0f1115;
  color: #f3f4f6;
  font-family: 'Manrope', 'Noto Sans SC', sans-serif;
  padding: 44px 24px 100px;
}

.gh-wrap {
  max-width: 1280px;
  margin: 0 auto;
}

.gh-hero {
  padding-bottom: 36px;
  margin-bottom: 36px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.gh-hero-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 14px;
  margin-bottom: 20px;
}

.gh-kicker {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  letter-spacing: 0.14em;
  color: #9ca3af;
}

.gh-filters {
  display: flex;
  gap: 8px;
}

.gh-f-btn {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: #cbd5e1;
  padding: 8px 16px;
  border-radius: 999px;
  font-size: 13px;
  transition: all 0.2s;
}

.gh-f-btn.active,
.gh-f-btn:hover {
  background: #f3f4f6;
  color: #0f1115;
  font-weight: 700;
}

.gh-title {
  margin: 0 0 14px;
  font-family: 'Newsreader', 'Noto Serif SC', serif;
  font-size: clamp(34px, 4.8vw, 56px);
  font-weight: 600;
  line-height: 1.15;
}

.gh-subtitle {
  margin: 0;
  max-width: 780px;
  color: #9ca3af;
  font-size: 15.5px;
  line-height: 1.8;
}

.gh-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.gh-card {
  background: #171a21;
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 18px;
  overflow: hidden;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
}

.gh-card:hover {
  transform: translateY(-5px);
  border-color: rgba(255, 255, 255, 0.32);
  box-shadow: 0 22px 44px rgba(0, 0, 0, 0.45);
}

.gh-preview {
  position: relative;
  height: 148px;
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.gh-preview-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.gh-num {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  font-weight: 700;
  opacity: 0.75;
}

.gh-theme-pill {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  padding: 3px 8px;
  border-radius: 999px;
  border: 1px solid currentColor;
  opacity: 0.72;
}

.gh-specimen {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 10px;
}

.gh-spec-title {
  font-family: 'Newsreader', serif;
  font-size: 22px;
  line-height: 1.1;
}

.gh-swatches {
  display: flex;
  gap: 5px;
}

.gh-dot {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  border: 1px solid rgba(128, 128, 128, 0.35);
}

.gh-accent-bar {
  height: 4px;
  width: 48px;
  border-radius: 2px;
}

.gh-body {
  padding: 20px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.gh-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.gh-title-row h2 {
  margin: 0;
  font-size: 19px;
  font-weight: 700;
}

.gh-arrow {
  color: #9ca3af;
  transition: transform 0.2s;
}

.gh-card:hover .gh-arrow {
  transform: translateX(4px);
  color: #fff;
}

.gh-archetype {
  margin: 0 0 10px;
  font-size: 13px;
  color: #e2e8f0;
  font-weight: 500;
}

.gh-tagline {
  margin: 0 0 16px;
  font-size: 13.5px;
  line-height: 1.65;
  color: #9ca3af;
  flex: 1;
}

.gh-meta-box {
  background: rgba(0, 0, 0, 0.28);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 10px;
  padding: 10px 12px;
  margin-bottom: 14px;
}

.gh-mono {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #94a3b8;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.gh-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.gh-tag {
  font-size: 11.5px;
  padding: 4px 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.06);
  color: #cbd5e1;
}

@media (max-width: 1020px) {
  .gh-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 640px) {
  .gh-grid {
    grid-template-columns: 1fr;
  }
}
</style>
