<script setup>
import { ref } from 'vue'
import { stylesCatalog } from '../data/stylesCatalog.js'

const props = defineProps({
  currentId: { type: String, default: '' },
})

const emit = defineEmits(['navigate'])

const expanded = ref(false)
const hidden = ref(false)

const go = (id) => {
  emit('navigate', id)
  expanded.value = false
}

const step = (delta) => {
  if (!props.currentId) {
    go('01')
    return
  }
  const idx = stylesCatalog.findIndex((s) => s.id === props.currentId)
  const nextIdx = (idx + delta + stylesCatalog.length) % stylesCatalog.length
  go(stylesCatalog[nextIdx].id)
}
</script>

<template>
  <div class="sw-dock-wrap">
    <button v-if="hidden" class="sw-reopen" title="展开风格切换面板" @click="hidden = false">
      {{ stylesCatalog.length }} Styles
    </button>

    <div v-else class="sw-container">
      <!-- Expandable Quick Picker -->
      <div v-if="expanded" class="sw-drawer">
        <div class="sw-drawer-head">
          <span>切换风格 ({{ currentId || '总览' }} / {{ stylesCatalog.length }})</span>
          <button class="sw-mini-link" @click="go(''); expanded = false">返回展厅</button>
        </div>
        <div class="sw-drawer-grid">
          <button
            v-for="item in stylesCatalog"
            :key="item.id"
            :class="['sw-item', { active: item.id === currentId }]"
            @click="go(item.id)"
          >
            <span class="sw-dot" :style="{ backgroundColor: item.accent }"></span>
            <span class="sw-item-id">{{ item.id }}</span>
            <span class="sw-item-name">{{ item.nameZh }}</span>
          </button>
        </div>
      </div>

      <!-- Compact Pill Bar -->
      <div class="sw-pill">
        <button class="sw-btn" title="返回12风格展厅" @click="go('')">⊞ 展厅</button>
        <button class="sw-btn" title="上一个风格" @click="step(-1)">←</button>
        <button class="sw-btn sw-main-btn" @click="expanded = !expanded">
          {{ currentId ? `${currentId}/${stylesCatalog.length} 风格` : `${stylesCatalog.length} 风格列表` }}
          <span>{{ expanded ? '▾' : '▴' }}</span>
        </button>
        <button class="sw-btn" title="下一个风格" @click="step(1)">→</button>
        <button class="sw-btn sw-hide-btn" title="暂时隐藏面板" @click="hidden = true; expanded = false">✕</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sw-dock-wrap {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 60;
  font-family: 'Manrope', 'Noto Sans SC', sans-serif;
}

.sw-reopen {
  background: rgba(15, 17, 21, 0.88);
  color: #f3f4f6;
  border: 1px solid rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(12px);
  padding: 8px 14px;
  border-radius: 999px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
}

.sw-container {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 10px;
}

.sw-drawer {
  width: min(370px, calc(100vw - 40px));
  background: rgba(16, 18, 24, 0.94);
  color: #f3f4f6;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 16px;
  padding: 14px;
  backdrop-filter: blur(18px);
  box-shadow: 0 24px 56px rgba(0, 0, 0, 0.55);
}

.sw-drawer-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  color: #9ca3af;
  margin-bottom: 10px;
}

.sw-mini-link {
  background: rgba(255, 255, 255, 0.08);
  color: #f3f4f6;
  border: none;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 11.5px;
}

.sw-drawer-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.sw-item {
  display: flex;
  align-items: center;
  gap: 7px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  color: #e5e7eb;
  padding: 7px 9px;
  border-radius: 10px;
  font-size: 12px;
  text-align: left;
}

.sw-item:hover,
.sw-item.active {
  background: rgba(255, 255, 255, 0.16);
  border-color: rgba(255, 255, 255, 0.36);
  color: #fff;
}

.sw-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.sw-item-id {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #9ca3af;
}

.sw-item-name {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sw-pill {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 5px;
  background: rgba(16, 18, 24, 0.9);
  color: #f3f4f6;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 999px;
  backdrop-filter: blur(16px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.42);
}

.sw-btn {
  background: transparent;
  color: #e5e7eb;
  border: none;
  padding: 7px 11px;
  border-radius: 999px;
  font-size: 12.5px;
  font-weight: 600;
}

.sw-btn:hover {
  background: rgba(255, 255, 255, 0.12);
}

.sw-main-btn {
  background: #f3f4f6;
  color: #0f1115;
  padding: 7px 14px;
}

.sw-main-btn:hover {
  background: #ffffff;
}

.sw-hide-btn {
  opacity: 0.65;
}

.sw-hide-btn:hover {
  opacity: 1;
}
</style>
