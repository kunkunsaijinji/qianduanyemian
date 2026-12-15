<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// ---- 4-7-8 breathing ----
const phases = [
  { name: '吸气', secs: 4, scale: 1.35, label: '用鼻子缓缓吸气…' },
  { name: '屏息', secs: 7, scale: 1.35, label: '轻轻屏住呼吸…' },
  { name: '呼气', secs: 8, scale: 0.85, label: '用嘴巴缓慢呼出…' },
]
const phaseIdx = ref(0)
const remaining = ref(phases[0].secs)
const breathing = ref(false)
const cycles = ref(0)
let breathTimer = null

const currentPhase = computed(() => phases[phaseIdx.value])
const orbScale = computed(() => (breathing.value ? currentPhase.value.scale : 1))

const startBreathing = () => {
  breathing.value = true
  phaseIdx.value = 0
  remaining.value = phases[0].secs
  runPhase()
}
const runPhase = () => {
  breathTimer = setInterval(() => {
    remaining.value--
    if (remaining.value <= 0) {
      const next = (phaseIdx.value + 1) % phases.length
      if (next === 0) cycles.value++
      phaseIdx.value = next
      remaining.value = phases[next].secs
    }
  }, 1000)
}
const stopBreathing = () => {
  breathing.value = false
  clearInterval(breathTimer)
  phaseIdx.value = 0
  remaining.value = phases[0].secs
}
const toggleBreathing = () => (breathing.value ? stopBreathing() : startBreathing())

// ---- Mood check-in ----
const moods = [
  { icon: '😌', label: '平静' },
  { icon: '🙂', label: '不错' },
  { icon: '😐', label: '一般' },
  { icon: '😔', label: '低落' },
  { icon: '😣', label: '焦虑' },
]
const selectedMood = ref(null)
const journal = ref('')
const entries = ref([
  { mood: '😌', text: '傍晚散步了二十分钟，感觉放松了一些。', time: '昨天 21:14' },
  { mood: '😐', text: '工作有点忙，但睡前做了呼吸练习。', time: '前天 22:40' },
])
const saveEntry = () => {
  if (!selectedMood.value && !journal.value.trim()) return
  const m = moods.find((x) => x.label === selectedMood.value)
  entries.value.unshift({
    mood: m ? m.icon : '📝',
    text: journal.value.trim() || `今日心情：${selectedMood.value}`,
    time: '刚刚',
  })
  journal.value = ''
  selectedMood.value = null
}

// ---- Care cards ----
const careCards = [
  { title: '睡前放松', desc: '远离屏幕，用 4-7-8 呼吸法平缓心率，帮助入睡。', icon: '🌙' },
  { title: '正念冥想', desc: '关注当下呼吸与身体感受，减少反刍思维。', icon: '🧘' },
  { title: '情绪书写', desc: '把念头写下来，梳理情绪，释放心理负担。', icon: '✍️' },
  { title: '温和运动', desc: '散步、瑜伽或拉伸，促进内啡肽分泌。', icon: '🚶' },
]

onBeforeUnmount(() => clearInterval(breathTimer))
</script>

<template>
  <div class="mh-root">
    <div class="mh-stars"></div>

    <header class="mh-header">
      <div class="mh-brand">
        <span class="mh-moon">☾</span>
        <div>
          <strong>MindHaven</strong>
          <span>心理疗愈夜晚 · Mindful Night</span>
        </div>
      </div>
      <nav class="mh-nav">
        <a href="#breathe">呼吸练习</a>
        <a href="#mood">情绪记录</a>
        <a href="#care">自我关怀</a>
      </nav>
    </header>

    <main class="mh-wrap">
      <section class="mh-hero">
        <span class="mh-eyebrow">TAKE A BREATH · 此刻安住</span>
        <h1>把夜晚，<br />还给自己。</h1>
        <p class="mh-lead">一次深长的呼吸，就是一次对自己的温柔照料。跟随光环的节奏，让身心慢慢沉静下来。</p>
      </section>

      <!-- Breathing orb -->
      <section id="breathe" class="mh-breathe">
        <div class="mh-orb-stage">
          <div class="mh-orb" :style="{ transform: `scale(${orbScale})` }">
            <div class="mh-orb-core">
              <span class="mh-phase">{{ breathing ? currentPhase.name : '准备' }}</span>
              <span class="mh-count" v-if="breathing">{{ remaining }}</span>
            </div>
          </div>
          <div class="mh-orb-ring"></div>
        </div>
        <div class="mh-breathe-side">
          <p class="mh-phase-hint">{{ breathing ? currentPhase.label : '点击开始，跟随 4-7-8 节奏呼吸' }}</p>
          <button class="mh-breath-btn" :class="{ active: breathing }" @click="toggleBreathing">
            {{ breathing ? '结束练习' : '开始呼吸' }}
          </button>
          <div class="mh-cycle-stat">
            <strong>{{ cycles }}</strong>
            <span>已完成循环</span>
          </div>
          <div class="mh-phase-legend">
            <span v-for="(p, i) in phases" :key="i" :class="{ on: breathing && phaseIdx === i }">
              {{ p.name }} {{ p.secs }}s
            </span>
          </div>
        </div>
      </section>

      <!-- Mood check-in -->
      <section id="mood" class="mh-mood">
        <div class="mh-sec-head">
          <h2>今日心情记录</h2>
          <span>写下来，就是一种释放</span>
        </div>
        <div class="mh-mood-box">
          <div class="mh-mood-picker">
            <button
              v-for="m in moods"
              :key="m.label"
              :class="['mh-mood-chip', { active: selectedMood === m.label }]"
              @click="selectedMood = m.label"
            >
              <span class="mh-mood-icon">{{ m.icon }}</span>
              {{ m.label }}
            </button>
          </div>
          <textarea v-model="journal" class="mh-journal" placeholder="此刻的想法、感受，或想对自己说的一句话…" rows="3"></textarea>
          <button class="mh-save-btn" @click="saveEntry">保存记录</button>
        </div>
        <div class="mh-entries">
          <div v-for="(e, i) in entries" :key="i" class="mh-entry">
            <span class="mh-entry-icon">{{ e.mood }}</span>
            <div class="mh-entry-body">
              <p>{{ e.text }}</p>
              <span class="mh-entry-time">{{ e.time }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Care cards -->
      <section id="care" class="mh-care">
        <div class="mh-sec-head">
          <h2>自我关怀练习</h2>
          <span>挑一个，今晚就试试</span>
        </div>
        <div class="mh-care-grid">
          <div v-for="c in careCards" :key="c.title" class="mh-care-card">
            <span class="mh-care-icon">{{ c.icon }}</span>
            <h3>{{ c.title }}</h3>
            <p>{{ c.desc }}</p>
          </div>
        </div>
      </section>
    </main>

    <footer class="mh-footer">MindHaven · 心理疗愈演示 · 如长期情绪困扰，请寻求专业心理支持</footer>
  </div>
</template>

<style scoped>
.mh-root {
  min-height: 100vh;
  background: radial-gradient(ellipse at 50% -10%, #2a2350 0%, #12101f 55%, #0b0916 100%);
  color: #e9e5f5;
  font-family: 'Comfortaa', 'Noto Sans SC', sans-serif;
  padding-bottom: 96px;
  position: relative;
  overflow: hidden;
}
.mh-stars {
  position: absolute; inset: 0; pointer-events: none;
  background-image:
    radial-gradient(1.5px 1.5px at 20% 30%, rgba(255,255,255,0.5), transparent),
    radial-gradient(1px 1px at 70% 20%, rgba(255,255,255,0.4), transparent),
    radial-gradient(1.5px 1.5px at 85% 60%, rgba(255,255,255,0.35), transparent),
    radial-gradient(1px 1px at 40% 70%, rgba(255,255,255,0.3), transparent),
    radial-gradient(1.5px 1.5px at 60% 45%, rgba(255,255,255,0.4), transparent);
}
.mh-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1000px; margin: 0 auto; padding: 24px 28px; position: relative; z-index: 2;
  flex-wrap: wrap; gap: 14px;
}
.mh-brand { display: flex; align-items: center; gap: 12px; }
.mh-moon { font-size: 30px; color: #a78bfa; }
.mh-brand strong { display: block; font-size: 19px; letter-spacing: 0.03em; }
.mh-brand span { font-size: 12px; color: #9a92c0; }
.mh-nav { display: flex; gap: 24px; }
.mh-nav a { text-decoration: none; color: #b3aad6; font-size: 14px; }
.mh-nav a:hover { color: #a78bfa; }

.mh-wrap { max-width: 1000px; margin: 0 auto; padding: 0 28px; position: relative; z-index: 2; }
.mh-hero { padding: 44px 0 30px; text-align: center; }
.mh-eyebrow { font-size: 12px; letter-spacing: 0.2em; color: #a78bfa; }
.mh-hero h1 { margin: 16px 0; font-size: clamp(32px, 5vw, 52px); line-height: 1.2; font-weight: 700; }
.mh-lead { max-width: 480px; margin: 0 auto; color: #a79fce; line-height: 1.9; font-size: 15px; }

.mh-breathe {
  display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: center;
  padding: 40px 0;
}
.mh-orb-stage { position: relative; display: grid; place-items: center; min-height: 320px; }
.mh-orb {
  width: 220px; height: 220px; border-radius: 50%;
  background: radial-gradient(circle at 35% 30%, #c4b5fd, #7c5cf0 60%, #4c3a99);
  display: grid; place-items: center;
  transition: transform 1s ease-in-out;
  box-shadow: 0 0 60px rgba(167,139,250,0.4), inset 0 0 40px rgba(255,255,255,0.15);
}
.mh-orb-core { text-align: center; color: #fff; }
.mh-phase { display: block; font-size: 22px; font-weight: 700; }
.mh-count { display: block; font-size: 40px; font-weight: 700; margin-top: 4px; }
.mh-orb-ring {
  position: absolute; width: 280px; height: 280px; border-radius: 50%;
  border: 1px solid rgba(167,139,250,0.3);
  animation: mhspin 18s linear infinite;
}
@keyframes mhspin { to { transform: rotate(360deg); } }

.mh-breathe-side { text-align: left; }
.mh-phase-hint { color: #b3aad6; font-size: 15px; line-height: 1.7; margin: 0 0 20px; }
.mh-breath-btn {
  background: #a78bfa; color: #1a1530; border: none; padding: 14px 34px; border-radius: 999px;
  font-size: 15px; font-weight: 700; font-family: inherit;
}
.mh-breath-btn.active { background: transparent; color: #a78bfa; border: 1.5px solid #a78bfa; }
.mh-cycle-stat { margin: 24px 0 16px; }
.mh-cycle-stat strong { font-size: 34px; color: #a78bfa; display: block; }
.mh-cycle-stat span { font-size: 13px; color: #9a92c0; }
.mh-phase-legend { display: flex; gap: 10px; flex-wrap: wrap; }
.mh-phase-legend span {
  font-size: 12.5px; padding: 6px 12px; border-radius: 999px;
  background: rgba(167,139,250,0.1); color: #9a92c0; border: 1px solid transparent;
}
.mh-phase-legend span.on { background: rgba(167,139,250,0.25); color: #fff; border-color: #a78bfa; }

.mh-sec-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 18px; flex-wrap: wrap; gap: 8px; }
.mh-sec-head h2 { margin: 0; font-size: 24px; font-weight: 700; }
.mh-sec-head span { color: #9a92c0; font-size: 13px; }
.mh-mood, .mh-care { padding: 34px 0; }

.mh-mood-box {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(167,139,250,0.2);
  border-radius: 20px; padding: 24px;
}
.mh-mood-picker { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 16px; }
.mh-mood-chip {
  display: flex; align-items: center; gap: 6px; background: rgba(255,255,255,0.05);
  border: 1px solid rgba(167,139,250,0.2); color: #c9c2e6; padding: 8px 16px; border-radius: 999px;
  font-size: 14px; font-family: inherit;
}
.mh-mood-chip.active { background: #a78bfa; color: #1a1530; border-color: #a78bfa; }
.mh-mood-icon { font-size: 18px; }
.mh-journal {
  width: 100%; background: rgba(0,0,0,0.25); border: 1px solid rgba(167,139,250,0.2);
  border-radius: 14px; padding: 14px; color: #e9e5f5; font-family: inherit; font-size: 14px;
  resize: vertical; outline: none; line-height: 1.7;
}
.mh-journal:focus { border-color: #a78bfa; }
.mh-save-btn {
  margin-top: 14px; background: #a78bfa; color: #1a1530; border: none; padding: 12px 28px;
  border-radius: 999px; font-size: 14px; font-weight: 700; font-family: inherit;
}
.mh-entries { margin-top: 20px; display: flex; flex-direction: column; gap: 10px; }
.mh-entry {
  display: flex; gap: 14px; background: rgba(255,255,255,0.03); border-radius: 14px; padding: 14px 16px;
  border: 1px solid rgba(167,139,250,0.12);
}
.mh-entry-icon { font-size: 24px; }
.mh-entry-body p { margin: 0 0 6px; font-size: 14px; line-height: 1.6; color: #d6d0ea; }
.mh-entry-time { font-size: 12px; color: #8a82ad; }

.mh-care-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; }
.mh-care-card {
  background: rgba(255,255,255,0.04); border: 1px solid rgba(167,139,250,0.15);
  border-radius: 18px; padding: 22px 18px; text-align: center;
}
.mh-care-icon { font-size: 32px; display: block; margin-bottom: 12px; }
.mh-care-card h3 { margin: 0 0 8px; font-size: 16px; font-weight: 700; }
.mh-care-card p { margin: 0; font-size: 13px; color: #a79fce; line-height: 1.7; }

.mh-footer { text-align: center; padding: 24px; color: #8a82ad; font-size: 12.5px; border-top: 1px solid rgba(167,139,250,0.15); margin-top: 20px; position: relative; z-index: 2; }

@media (max-width: 860px) {
  .mh-breathe { grid-template-columns: 1fr; text-align: center; }
  .mh-breathe-side { text-align: center; }
  .mh-phase-legend { justify-content: center; }
  .mh-care-grid { grid-template-columns: 1fr 1fr; }
  .mh-nav { display: none; }
}
@media (max-width: 520px) {
  .mh-care-grid { grid-template-columns: 1fr; }
}
</style>
