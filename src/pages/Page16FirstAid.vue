<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const situations = [
  {
    id: 'cpr',
    icon: '♥',
    title: '心脏骤停',
    subtitle: 'CPR 心肺复苏',
    urgent: true,
    steps: [
      '确认环境安全，轻拍双肩大声呼唤判断意识。',
      '立即拨打 120，并请人取来 AED。',
      '置于硬质平面，按压两乳头连线中点（胸骨下半部）。',
      '双手交叠，手臂伸直，用上身力量垂直下压 5–6 厘米。',
      '按压频率 100–120 次/分，每次让胸廓完全回弹。',
      '每 30 次按压后进行 2 次人工呼吸（未经培训可只做持续按压）。',
    ],
  },
  {
    id: 'heimlich',
    icon: '⤴',
    title: '气道梗阻',
    subtitle: '海姆立克急救法',
    urgent: true,
    steps: [
      '患者能咳嗽、说话时，鼓励其用力咳嗽，不要拍背。',
      '若完全梗阻无法发声，立即从其背后环抱。',
      '一手握拳，拳眼抵住肚脐上两横指（剑突下）。',
      '另一手包住拳头，快速向内向上冲击腹部。',
      '反复冲击直至异物排出或患者失去意识。',
      '失去意识后立即开始 CPR 并拨打 120。',
    ],
  },
  {
    id: 'bleed',
    icon: '🩸',
    title: '大出血',
    subtitle: '直接压迫止血',
    urgent: true,
    steps: [
      '佩戴手套或使用塑料袋做好自我防护。',
      '用干净纱布或敷料直接用力压住伤口。',
      '持续用力按压至少 10 分钟，不要反复揭开查看。',
      '血液渗透时，在上面叠加敷料，不要移除底层。',
      '四肢出血可在肢体近端使用止血带并记录时间。',
      '抬高伤肢高于心脏水平，尽快送医。',
    ],
  },
  {
    id: 'burn',
    icon: '🔥',
    title: '烫伤',
    subtitle: '冲脱泡盖送',
    urgent: false,
    steps: [
      '立即用流动冷水冲洗伤处 20 分钟以上。',
      '小心移除伤处附近的衣物、饰品，粘连处不要硬扯。',
      '将伤处浸泡在冷水中继续降温止痛。',
      '用干净纱布或保鲜膜 loosely 覆盖，不要涂抹牙膏酱油。',
      '不要挑破水泡，避免感染。',
      '重度烫伤（面积大、发白炭化）立即送医。',
    ],
  },
  {
    id: 'heat',
    icon: '☀',
    title: '中暑',
    subtitle: '降温与补液',
    urgent: false,
    steps: [
      '迅速将患者移至阴凉通风处平卧。',
      '解开或脱去多余衣物，帮助散热。',
      '用湿毛巾、冷水或风扇进行物理降温。',
      '清醒者小口补充淡盐水或运动饮料。',
      '意识模糊、抽搐、体温超 40℃ 为热射病，立即拨打 120。',
      '降温过程中持续观察意识与呼吸。',
    ],
  },
]

const active = ref('cpr')
const currentSituation = computed(() => situations.find((s) => s.id === active.value))

// ---- CPR metronome ----
const running = ref(false)
const beat = ref(false)
const compressions = ref(0)
const breaths = ref(0)
let beatTimer = null
const BPM = 110
const intervalMs = Math.round(60000 / BPM)

const toggleMetronome = () => {
  running.value = !running.value
  if (running.value) {
    compressions.value = 0
    breaths.value = 0
    startBeat()
  } else {
    clearInterval(beatTimer)
    beat.value = false
  }
}

const startBeat = () => {
  beatTimer = setInterval(() => {
    beat.value = !beat.value
  }, intervalMs / 2)
}

let countTimer = null

onMounted(() => {
  // separate compression counter while running
  countTimer = setInterval(() => {
    if (running.value) compressions.value++
  }, intervalMs)
})
onBeforeUnmount(() => {
  if (beatTimer) clearInterval(beatTimer)
  if (countTimer) clearInterval(countTimer)
})

const emergencyNumbers = [
  { num: '120', label: '医疗急救', desc: '突发疾病、外伤、心脏骤停' },
  { num: '119', label: '火警救援', desc: '火灾、危化品泄漏、救援' },
  { num: '110', label: '报警求助', desc: '治安事件、危险情形' },
]
</script>

<template>
  <div class="fa-root">
    <!-- Emergency banner -->
    <div class="fa-banner">
      <span class="fa-siren"></span>
      紧急情况请立即拨打 <strong>120</strong> · 保持冷静，按步骤施救
    </div>

    <header class="fa-header">
      <div class="fa-brand">
        <span class="fa-cross">✚</span>
        <div>
          <strong>FirstAid 急救指南</strong>
          <span>EMERGENCY RESPONSE GUIDE</span>
        </div>
      </div>
      <div class="fa-numbers">
        <span v-for="n in emergencyNumbers" :key="n.num" class="fa-num-chip">
          <b>{{ n.num }}</b> {{ n.label }}
        </span>
      </div>
    </header>

    <main class="fa-wrap">
      <!-- Situation selector -->
      <section class="fa-situations">
        <button
          v-for="s in situations"
          :key="s.id"
          :class="['fa-sit', { active: active === s.id }]"
          @click="active = s.id"
        >
          <span class="fa-sit-icon">{{ s.icon }}</span>
          <span class="fa-sit-title">{{ s.title }}</span>
          <span class="fa-sit-sub">{{ s.subtitle }}</span>
        </button>
      </section>

      <!-- Guide for active situation -->
      <section class="fa-guide">
        <div class="fa-guide-head">
          <div>
            <span class="fa-guide-eyebrow">施救步骤 · STEP BY STEP</span>
            <h2>{{ currentSituation.title }} · {{ currentSituation.subtitle }}</h2>
          </div>
          <span v-if="currentSituation.urgent" class="fa-urgent-badge">⚠ 分秒必争</span>
        </div>
        <ol class="fa-steps">
          <li v-for="(step, i) in currentSituation.steps" :key="i" class="fa-step">
            <span class="fa-step-num">{{ String(i + 1).padStart(2, '0') }}</span>
            <p>{{ step }}</p>
          </li>
        </ol>
      </section>

      <!-- CPR metronome -->
      <section class="fa-metronome">
        <div class="fa-meta-copy">
          <span class="fa-guide-eyebrow">CPR 节拍器</span>
          <h2>按压节奏 · 100–120 次/分</h2>
          <p>跟随闪烁节奏进行胸外按压。每 30 次按压为一组，随后进行 2 次人工通气；未经培训者可仅持续按压。</p>
          <div class="fa-counter">
            <div class="fa-count-item">
              <strong>{{ compressions % 30 }}</strong>
              <span>本组按压 / 30</span>
            </div>
            <div class="fa-count-item">
              <strong>{{ compressions }}</strong>
              <span>总按压次数</span>
            </div>
            <div class="fa-count-item">
              <strong>{{ BPM }}</strong>
              <span>目标 BPM</span>
            </div>
          </div>
        </div>
        <div class="fa-beat-zone">
          <div class="fa-heart" :class="{ pulsing: running, beat: beat && running }">
            <span>♥</span>
          </div>
          <button class="fa-start-btn" :class="{ running }" @click="toggleMetronome">
            {{ running ? '停止节拍' : '开始节拍' }}
          </button>
          <p class="fa-hint">{{ running ? '跟随闪烁按压胸口' : '点击开始，跟随节奏' }}</p>
        </div>
      </section>
    </main>

    <footer class="fa-footer">
      FirstAid · 急救科普演示 · 不能替代专业医疗救治，请第一时间呼叫 120
    </footer>
  </div>
</template>

<style scoped>
.fa-root {
  min-height: 100vh;
  background: #ffffff;
  color: #111111;
  font-family: 'Oswald', 'Noto Sans SC', sans-serif;
  padding-bottom: 96px;
}
.fa-banner {
  background: #e11d48; color: #fff; text-align: center; padding: 10px 16px;
  font-size: 14px; font-weight: 600; letter-spacing: 0.04em;
  display: flex; align-items: center; justify-content: center; gap: 10px;
}
.fa-banner strong { font-size: 18px; }
.fa-siren { width: 10px; height: 10px; border-radius: 50%; background: #fff; animation: faflash 0.8s infinite; }
@keyframes faflash { 50% { opacity: 0.2; } }

.fa-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1100px; margin: 0 auto; padding: 22px 28px;
  border-bottom: 4px solid #111; flex-wrap: wrap; gap: 14px;
}
.fa-brand { display: flex; align-items: center; gap: 12px; }
.fa-cross {
  width: 44px; height: 44px; background: #e11d48; color: #fff;
  display: grid; place-items: center; font-size: 24px; font-weight: 700;
}
.fa-brand strong { display: block; font-size: 20px; text-transform: uppercase; letter-spacing: 0.03em; }
.fa-brand span { font-size: 11px; color: #666; letter-spacing: 0.14em; }
.fa-numbers { display: flex; gap: 10px; flex-wrap: wrap; }
.fa-num-chip { border: 2px solid #111; padding: 6px 12px; font-size: 13px; }
.fa-num-chip b { color: #e11d48; font-size: 16px; margin-right: 4px; }

.fa-wrap { max-width: 1100px; margin: 0 auto; padding: 0 28px; }

.fa-situations { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; padding: 34px 0; }
.fa-sit {
  border: 3px solid #111; background: #fff; padding: 18px 12px; text-align: center;
  display: flex; flex-direction: column; align-items: center; gap: 6px; transition: all 0.15s;
}
.fa-sit:hover { transform: translateY(-3px); }
.fa-sit.active { background: #111; color: #fff; }
.fa-sit-icon { font-size: 30px; }
.fa-sit-title { font-size: 18px; font-weight: 700; }
.fa-sit-sub { font-size: 12px; opacity: 0.7; }

.fa-guide { border: 3px solid #111; padding: 28px; margin-bottom: 34px; }
.fa-guide-head { display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 12px; margin-bottom: 22px; }
.fa-guide-eyebrow { font-size: 12px; letter-spacing: 0.16em; color: #e11d48; font-weight: 600; }
.fa-guide-head h2 { margin: 8px 0 0; font-size: 28px; text-transform: uppercase; }
.fa-urgent-badge { background: #e11d48; color: #fff; padding: 8px 16px; font-size: 14px; font-weight: 700; }
.fa-steps { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.fa-step { display: flex; gap: 16px; align-items: flex-start; border-bottom: 1px dashed #ccc; padding-bottom: 12px; }
.fa-step:last-child { border-bottom: none; }
.fa-step-num {
  font-size: 22px; font-weight: 700; color: #e11d48; flex-shrink: 0; width: 40px;
}
.fa-step p { margin: 2px 0 0; font-size: 15.5px; line-height: 1.6; font-family: 'Noto Sans SC', sans-serif; }

.fa-metronome {
  display: grid; grid-template-columns: 1.2fr 0.8fr; gap: 30px; align-items: center;
  background: #111; color: #fff; padding: 34px; margin-bottom: 34px;
}
.fa-meta-copy h2 { margin: 8px 0 12px; font-size: 26px; text-transform: uppercase; }
.fa-meta-copy p { font-family: 'Noto Sans SC', sans-serif; color: #bbb; line-height: 1.7; font-size: 14.5px; }
.fa-counter { display: flex; gap: 24px; margin-top: 20px; }
.fa-count-item strong { display: block; font-size: 34px; color: #e11d48; }
.fa-count-item span { font-size: 12px; color: #999; font-family: 'Noto Sans SC', sans-serif; }

.fa-beat-zone { display: flex; flex-direction: column; align-items: center; gap: 16px; }
.fa-heart {
  width: 130px; height: 130px; border-radius: 50%; background: #e11d48;
  display: grid; place-items: center; font-size: 56px; color: #fff;
  transition: transform 0.1s;
}
.fa-heart.pulsing { animation: fabeat 0.545s infinite; }
@keyframes fabeat {
  0%, 100% { transform: scale(1); }
  15% { transform: scale(1.18); }
  30% { transform: scale(1); }
}
.fa-start-btn {
  background: #e11d48; color: #fff; border: none; padding: 14px 34px;
  font-size: 16px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.06em;
}
.fa-start-btn.running { background: #fff; color: #111; }
.fa-hint { font-size: 12.5px; color: #999; font-family: 'Noto Sans SC', sans-serif; margin: 0; }

.fa-footer { text-align: center; padding: 24px; color: #666; font-size: 13px; border-top: 4px solid #111; margin-top: 20px; font-family: 'Noto Sans SC', sans-serif; }

@media (max-width: 900px) {
  .fa-situations { grid-template-columns: repeat(2, 1fr); }
  .fa-metronome { grid-template-columns: 1fr; text-align: center; }
  .fa-counter { justify-content: center; }
}
@media (max-width: 560px) {
  .fa-situations { grid-template-columns: 1fr; }
}
</style>
