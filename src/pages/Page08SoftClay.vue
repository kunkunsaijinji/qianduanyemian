<script setup>
import { ref, onBeforeUnmount } from 'vue'

const moods = [
  { emoji: '☀️', label: '元气满满', color: '#FFE08A' },
  { emoji: '🌿', label: '平静专注', color: '#A8E6CF' },
  { emoji: '🍑', label: '温柔灵感', color: '#FFB5A7' },
  { emoji: '🌙', label: '慢慢放空', color: '#B8C0FF' },
]
const activeMood = ref(0)

const habits = ref([
  { id: 1, title: '喝满 8 杯温水', time: '全天', done: true, tint: '#A8E6CF' },
  { id: 2, title: '阅读设计书籍 25 分钟', time: '午后', done: false, tint: '#FFE08A' },
  { id: 3, title: '户外散步晒太阳', time: '傍晚', done: false, tint: '#FFB5A7' },
  { id: 4, title: '整理灵感剪贴簿', time: '睡前', done: true, tint: '#B8C0FF' },
])

const focusMinutes = ref(25)
const secondsLeft = ref(25 * 60)
const timerRunning = ref(false)
const cheers = ref(18)
let interval = null

const toggleTimer = () => {
  if (timerRunning.value) {
    clearInterval(interval)
    timerRunning.value = false
  } else {
    timerRunning.value = true
    interval = setInterval(() => {
      if (secondsLeft.value > 0) {
        secondsLeft.value--
      } else {
        cheers.value++
        secondsLeft.value = focusMinutes.value * 60
        clearInterval(interval)
        timerRunning.value = false
      }
    }, 1000)
  }
}

const setPreset = (min) => {
  clearInterval(interval)
  timerRunning.value = false
  focusMinutes.value = min
  secondsLeft.value = min * 60
}

const toggleHabit = (id) => {
  const h = habits.value.find((x) => x.id === id)
  if (h) {
    h.done = !h.done
    if (h.done) cheers.value++
  }
}

const formatTime = (sec) => {
  const m = Math.floor(sec / 60)
  const s = sec % 60
  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
}

onBeforeUnmount(() => {
  if (interval) clearInterval(interval)
})
</script>

<template>
  <div class="cl-root">
    <div class="cl-wrap">
      <!-- Header -->
      <header class="cl-header">
        <div class="cl-brand">
          <div class="cl-mochi-badge">🍡</div>
          <div>
            <h1>Mochi Studio</h1>
            <p>软绵绵专注与日常手账</p>
          </div>
        </div>
        <div class="cl-cheer-pill">
          ✨ 今日鼓掌值 <strong>{{ cheers }}</strong>
        </div>
      </header>

      <!-- Main Bento Grid -->
      <main class="cl-grid">
        <!-- Pomodoro Clay Clock -->
        <section class="cl-card cl-timer-card">
          <div class="cl-card-head">
            <span class="cl-pill-tag">FOCUS TIMER</span>
            <div class="cl-preset-row">
              <button
                v-for="m in [15, 25, 45]"
                :key="m"
                :class="['cl-mini-pill', { active: focusMinutes === m }]"
                @click="setPreset(m)"
              >
                {{ m }}m
              </button>
            </div>
          </div>

          <div class="cl-clock-orb">
            <span class="cl-time-readout">{{ formatTime(secondsLeft) }}</span>
            <span class="cl-time-sub">{{ timerRunning ? '正在温柔专注中...' : '准备好了就开始吧' }}</span>
          </div>

          <div class="cl-timer-actions">
            <button class="cl-btn-peach" @click="toggleTimer">
              {{ timerRunning ? '⏸ 暂停一下' : '▶ 开始专注' }}
            </button>
            <button class="cl-btn-mint" @click="setPreset(focusMinutes)">
              ↺ 重置
            </button>
          </div>
        </section>

        <!-- Mood Check-in -->
        <section class="cl-card cl-mood-card">
          <span class="cl-pill-tag cl-tag-lav">TODAY'S MOOD</span>
          <h2>此刻的心情是？</h2>
          <p class="cl-selected-mood">
            已记录：<strong>{{ moods[activeMood].emoji }} {{ moods[activeMood].label }}</strong>
          </p>
          <div class="cl-mood-grid">
            <button
              v-for="(m, idx) in moods"
              :key="m.label"
              :class="['cl-mood-btn', { active: activeMood === idx }]"
              :style="{ '--clay-tint': m.color }"
              @click="activeMood = idx; cheers++"
            >
              <span class="cl-emoji">{{ m.emoji }}</span>
              <span>{{ m.label }}</span>
            </button>
          </div>
        </section>

        <!-- Habit Checklist -->
        <section class="cl-card cl-habits-card">
          <div class="cl-card-head">
            <div>
              <span class="cl-pill-tag cl-tag-mint">DAILY HABITS</span>
              <h2>今日温柔清单</h2>
            </div>
            <span class="cl-progress-badge">
              {{ habits.filter((h) => h.done).length }} / {{ habits.length }} 完成
            </span>
          </div>

          <div class="cl-habit-list">
            <button
              v-for="h in habits"
              :key="h.id"
              :class="['cl-habit-row', { done: h.done }]"
              @click="toggleHabit(h.id)"
            >
              <span class="cl-check-circle" :style="{ background: h.done ? h.tint : '#EFE7DF' }">
                {{ h.done ? '✓' : '' }}
              </span>
              <span class="cl-habit-title">{{ h.title }}</span>
              <span class="cl-habit-time">{{ h.time }}</span>
            </button>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<style scoped>
.cl-root {
  min-height: 100vh;
  background: #fdf8f4;
  color: #352f44;
  font-family: 'Quicksand', 'Noto Sans SC', sans-serif;
  padding: 28px 24px 112px;
}

.cl-wrap {
  max-width: 1120px;
  margin: 0 auto;
}

.cl-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 32px;
}

.cl-brand {
  display: flex;
  align-items: center;
  gap: 16px;
}

.cl-mochi-badge {
  width: 56px;
  height: 56px;
  border-radius: 20px;
  background: #ffb5a7;
  display: grid;
  place-items: center;
  font-size: 28px;
  box-shadow:
    8px 8px 18px rgba(215, 166, 152, 0.45),
    -5px -5px 12px rgba(255, 255, 255, 0.95),
    inset 2px 2px 5px rgba(255, 255, 255, 0.65),
    inset -3px -3px 7px rgba(205, 118, 102, 0.35);
}

.cl-brand h1 {
  margin: 0;
  font-family: 'Fredoka', sans-serif;
  font-size: 28px;
  line-height: 1.1;
}

.cl-brand p {
  margin: 4px 0 0;
  font-size: 13.5px;
  color: #7b748c;
}

.cl-cheer-pill {
  background: #ffffff;
  padding: 12px 22px;
  border-radius: 999px;
  font-weight: 700;
  font-size: 14px;
  box-shadow:
    8px 8px 18px rgba(188, 174, 165, 0.32),
    -6px -6px 14px rgba(255, 255, 255, 0.95),
    inset 2px 2px 4px rgba(255, 255, 255, 0.8);
}

.cl-grid {
  display: grid;
  grid-template-columns: 1.08fr 0.92fr;
  gap: 28px;
}

.cl-card {
  background: #fffdfb;
  border-radius: 34px;
  padding: 30px;
  box-shadow:
    14px 14px 28px rgba(195, 179, 168, 0.34),
    -10px -10px 22px rgba(255, 255, 255, 0.95),
    inset 2px 2px 6px rgba(255, 255, 255, 0.85),
    inset -4px -4px 10px rgba(226, 211, 200, 0.25);
}

.cl-card-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

.cl-card h2 {
  margin: 6px 0 0;
  font-family: 'Fredoka', 'Noto Sans SC', sans-serif;
  font-size: 24px;
}

.cl-pill-tag {
  display: inline-block;
  padding: 6px 14px;
  border-radius: 999px;
  background: #ffe08a;
  color: #4f4122;
  font-size: 11.5px;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.cl-tag-lav { background: #c7ceff; color: #2f3564; }
.cl-tag-mint { background: #a8e6cf; color: #1f4f3c; }

.cl-preset-row {
  display: flex;
  gap: 8px;
}

.cl-mini-pill {
  border: none;
  background: #f4ece6;
  color: #5b536b;
  padding: 7px 14px;
  border-radius: 999px;
  font-weight: 700;
  font-size: 12.5px;
  box-shadow: inset 2px 2px 5px rgba(188, 170, 158, 0.35), inset -2px -2px 5px #fff;
}

.cl-mini-pill.active {
  background: #a8e6cf;
  color: #1f4f3c;
  box-shadow: 4px 4px 10px rgba(135, 194, 168, 0.45), -2px -2px 6px #fff;
}

.cl-clock-orb {
  width: 230px;
  height: 230px;
  margin: 14px auto 26px;
  border-radius: 50%;
  background: linear-gradient(145deg, #fff5f2, #ffe4dc);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow:
    14px 14px 28px rgba(214, 165, 152, 0.42),
    -10px -10px 22px rgba(255, 255, 255, 0.95),
    inset 4px 4px 10px rgba(255, 255, 255, 0.85),
    inset -6px -6px 14px rgba(212, 134, 118, 0.35);
}

.cl-time-readout {
  font-family: 'Fredoka', sans-serif;
  font-size: 56px;
  font-weight: 600;
  line-height: 1;
  color: #352f44;
}

.cl-time-sub {
  font-size: 13px;
  margin-top: 10px;
  color: #776c88;
}

.cl-timer-actions {
  display: flex;
  justify-content: center;
  gap: 14px;
}

.cl-btn-peach,
.cl-btn-mint {
  border: none;
  padding: 14px 28px;
  border-radius: 999px;
  font-weight: 700;
  font-size: 15px;
  transition: transform 0.14s ease, box-shadow 0.14s ease;
}

.cl-btn-peach {
  background: #ffb5a7;
  color: #4a2620;
  box-shadow:
    7px 7px 16px rgba(214, 134, 118, 0.45),
    -4px -4px 10px #ffffff,
    inset 2px 2px 5px rgba(255, 255, 255, 0.65),
    inset -3px -3px 7px rgba(196, 105, 90, 0.4);
}

.cl-btn-mint {
  background: #a8e6cf;
  color: #1f4f3c;
  box-shadow:
    7px 7px 16px rgba(128, 191, 164, 0.42),
    -4px -4px 10px #ffffff,
    inset 2px 2px 5px rgba(255, 255, 255, 0.65),
    inset -3px -3px 7px rgba(72, 152, 122, 0.35);
}

.cl-btn-peach:active,
.cl-btn-mint:active {
  transform: scale(0.95);
}

.cl-selected-mood {
  color: #6b647d;
  margin: 8px 0 20px;
}

.cl-mood-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.cl-mood-btn {
  border: none;
  background: #f9f3ee;
  border-radius: 24px;
  padding: 18px 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  color: #463f58;
  box-shadow:
    6px 6px 14px rgba(198, 182, 172, 0.35),
    -5px -5px 12px #ffffff,
    inset 2px 2px 4px rgba(255, 255, 255, 0.8);
  transition: transform 0.18s ease, background 0.2s ease;
}

.cl-mood-btn.active {
  background: var(--clay-tint);
  transform: translateY(-3px);
}

.cl-emoji {
  font-size: 28px;
}

.cl-habits-card {
  grid-column: 1 / -1;
}

.cl-progress-badge {
  background: #f3ece6;
  padding: 8px 16px;
  border-radius: 999px;
  font-weight: 700;
  font-size: 13px;
}

.cl-habit-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.cl-habit-row {
  display: flex;
  align-items: center;
  gap: 14px;
  border: none;
  text-align: left;
  background: #f8f2ec;
  padding: 16px 20px;
  border-radius: 22px;
  color: #352f44;
  box-shadow:
    6px 6px 14px rgba(198, 182, 172, 0.32),
    -5px -5px 12px #ffffff,
    inset 2px 2px 4px rgba(255, 255, 255, 0.75);
  transition: transform 0.15s;
}

.cl-habit-row.done {
  opacity: 0.78;
}

.cl-habit-row.done .cl-habit-title {
  text-decoration: line-through;
}

.cl-check-circle {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 800;
  color: #243b2b;
  flex-shrink: 0;
  box-shadow: inset 2px 2px 4px rgba(0, 0, 0, 0.12);
}

.cl-habit-title {
  flex: 1;
  font-weight: 700;
  font-size: 15px;
}

.cl-habit-time {
  font-size: 12px;
  color: #7d768e;
  background: #fff;
  padding: 4px 10px;
  border-radius: 999px;
}

@media (max-width: 820px) {
  .cl-grid,
  .cl-habit-list {
    grid-template-columns: 1fr;
  }
}
</style>
