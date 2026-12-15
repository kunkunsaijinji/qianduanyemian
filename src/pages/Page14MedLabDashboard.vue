<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// ---- Synthetic ECG waveform ----
const CYCLE_LEN = 72
const ecgCycle = []
for (let i = 0; i < CYCLE_LEN; i++) {
  const t = i / CYCLE_LEN
  let v = 0
  v += 0.12 * Math.exp(-Math.pow((t - 0.16) / 0.03, 2)) // P
  v -= 0.1 * Math.exp(-Math.pow((t - 0.24) / 0.012, 2)) // Q
  v += 1.0 * Math.exp(-Math.pow((t - 0.27) / 0.012, 2)) // R
  v -= 0.25 * Math.exp(-Math.pow((t - 0.3) / 0.014, 2)) // S
  v += 0.22 * Math.exp(-Math.pow((t - 0.45) / 0.05, 2)) // T
  ecgCycle.push(v)
}

const BUFFER = 150
const ecgBuffer = ref(Array.from({ length: BUFFER }, (_, i) => ecgCycle[i % CYCLE_LEN]))
let phase = 0
let ecgTimer = null

const W = 620
const H = 150
const ecgPoints = computed(() => {
  return ecgBuffer.value
    .map((v, i) => {
      const x = (i / (BUFFER - 1)) * W
      const y = H / 2 - v * (H / 2.6)
      return `${x.toFixed(1)},${y.toFixed(1)}`
    })
    .join(' ')
})

// ---- Patients & vitals ----
const patients = [
  { id: 'ICU-01', name: '床号 01 · 王建国', age: 67, hr: 78, spo2: 97, sbp: 132, dbp: 78, temp: 36.7 },
  { id: 'ICU-02', name: '床号 02 · 李秀兰', age: 54, hr: 92, spo2: 94, sbp: 148, dbp: 92, temp: 38.3 },
  { id: 'ICU-03', name: '床号 03 · 张淑芬', age: 71, hr: 64, spo2: 98, sbp: 118, dbp: 72, temp: 36.4 },
]
const activePatientIdx = ref(0)
const vitals = ref({ ...patients[0] })
let vitalsTimer = null

const switchPatient = (idx) => {
  activePatientIdx.value = idx
  vitals.value = { ...patients[idx] }
}

const hrStatus = computed(() => (vitals.value.hr > 100 ? '偏高' : vitals.value.hr < 60 ? '偏低' : '正常'))
const spo2Status = computed(() => (vitals.value.spo2 < 95 ? '危急' : vitals.value.spo2 < 97 ? '偏低' : '正常'))

// ---- Lab results ----
const labFilter = ref('全部')
const labs = [
  { name: '白细胞 WBC', value: 12.6, unit: '10^9/L', ref: '3.5–9.5', status: '偏高' },
  { name: '中性粒细胞%', value: 86.2, unit: '%', ref: '40–75', status: '偏高' },
  { name: '血红蛋白 HGB', value: 98, unit: 'g/L', ref: '115–150', status: '偏低' },
  { name: '血小板 PLT', value: 186, unit: '10^9/L', ref: '125–350', status: '正常' },
  { name: '肌钙蛋白 cTnI', value: 0.04, unit: 'ng/mL', ref: '<0.04', status: '正常' },
  { name: 'D-二聚体', value: 1.82, unit: 'mg/L', ref: '<0.5', status: '危急' },
  { name: 'C反应蛋白 CRP', value: 68.4, unit: 'mg/L', ref: '<8', status: '危急' },
]
const filteredLabs = computed(() => {
  if (labFilter.value === '全部') return labs
  return labs.filter((l) => l.status === labFilter.value)
})

// ---- Alerts ----
const alerts = ref([
  { id: 1, level: '危急', text: 'D-二聚体 1.82 mg/L 显著升高，建议立即排查肺栓塞。', time: '08:42' },
  { id: 2, level: '警告', text: '床号 02 体温 38.3℃，已触发发热预警。', time: '08:15' },
  { id: 3, level: '提示', text: '床号 01 血氧饱和度回落至 96%，请持续监测。', time: '07:58' },
])
const dismissAlert = (id) => {
  alerts.value = alerts.value.filter((a) => a.id !== id)
}

onMounted(() => {
  ecgTimer = setInterval(() => {
    phase = (phase + 1) % CYCLE_LEN
    ecgBuffer.value.push(ecgCycle[phase])
    if (ecgBuffer.value.length > BUFFER) ecgBuffer.value.shift()
  }, 60)
  vitalsTimer = setInterval(() => {
    const p = patients[activePatientIdx.value]
    vitals.value.hr = Math.round(Math.min(130, Math.max(50, p.hr + (Math.random() * 6 - 3))))
    vitals.value.spo2 = Math.min(100, Math.max(88, p.spo2 + (Math.random() < 0.3 ? (Math.random() * 2 - 1) : 0)))
  }, 1500)
})
onBeforeUnmount(() => {
  if (ecgTimer) clearInterval(ecgTimer)
  if (vitalsTimer) clearInterval(vitalsTimer)
})
</script>

<template>
  <div class="ml-root">
    <header class="ml-header">
      <div class="ml-brand">
        <span class="ml-pulse"></span>
        <div>
          <strong>MedLab Analytics</strong>
          <span>ICU 临床数据中枢 · 实时监护</span>
        </div>
      </div>
      <div class="ml-patient-switch">
        <button
          v-for="(p, i) in patients"
          :key="p.id"
          :class="['ml-patient-btn', { active: activePatientIdx === i }]"
          @click="switchPatient(i)"
        >
          {{ p.name }}
        </button>
      </div>
      <div class="ml-clock">
        <span class="ml-live-dot"></span> LIVE · {{ vitals.id }}
      </div>
    </header>

    <main class="ml-main">
      <!-- ECG + vitals -->
      <section class="ml-ecg-panel">
        <div class="ml-panel-head">
          <span>ECG · 心电波形（II 导联）</span>
          <span class="ml-cyan">RATE {{ vitals.hr }} BPM · {{ hrStatus }}</span>
        </div>
        <svg :viewBox="`0 0 ${W} ${H}`" class="ml-ecg-svg">
          <line x1="0" :y1="H / 2" :x2="W" :y2="H / 2" stroke="rgba(34,211,238,0.15)" />
          <polyline :points="ecgPoints" fill="none" stroke="#22D3EE" stroke-width="1.8" stroke-linejoin="round" />
        </svg>
        <div class="ml-vitals">
          <div class="ml-vital">
            <span>心率 HR</span>
            <strong :class="vitals.hr > 100 ? 'ml-red' : ''">{{ vitals.hr }}<small>bpm</small></strong>
          </div>
          <div class="ml-vital">
            <span>血氧 SpO₂</span>
            <strong :class="spo2Status === '危急' ? 'ml-red' : spo2Status === '偏低' ? 'ml-amber' : ''">{{ vitals.spo2 }}<small>%</small></strong>
          </div>
          <div class="ml-vital">
            <span>血压 NIBP</span>
            <strong>{{ vitals.sbp }}/{{ vitals.dbp }}<small>mmHg</small></strong>
          </div>
          <div class="ml-vital">
            <span>体温 TEMP</span>
            <strong :class="vitals.temp >= 38 ? 'ml-amber' : ''">{{ vitals.temp }}<small>℃</small></strong>
          </div>
        </div>
      </section>

      <!-- Lab results -->
      <section class="ml-lab-panel">
        <div class="ml-panel-head">
          <span>检验指标 LABS</span>
          <div class="ml-lab-filters">
            <button
              v-for="f in ['全部', '正常', '偏高', '偏低', '危急']"
              :key="f"
              :class="['ml-filter', { active: labFilter === f }]"
              @click="labFilter = f"
            >{{ f }}</button>
          </div>
        </div>
        <table class="ml-table">
          <thead>
            <tr><th>项目</th><th>结果</th><th>单位</th><th>参考范围</th><th>状态</th></tr>
          </thead>
          <tbody>
            <tr v-for="lab in filteredLabs" :key="lab.name">
              <td>{{ lab.name }}</td>
              <td class="ml-num">{{ lab.value }}</td>
              <td class="ml-muted">{{ lab.unit }}</td>
              <td class="ml-muted">{{ lab.ref }}</td>
              <td><span :class="['ml-status', 'ml-' + lab.status]">{{ lab.status }}</span></td>
            </tr>
          </tbody>
        </table>
      </section>

      <!-- Alerts -->
      <section class="ml-alert-panel">
        <div class="ml-panel-head"><span>预警事件 ALERTS</span><span>{{ alerts.length }} 条未处理</span></div>
        <div class="ml-alert-list">
          <div v-for="a in alerts" :key="a.id" class="ml-alert" :class="'ml-al-' + a.level">
            <div class="ml-alert-body">
              <span class="ml-alert-level">{{ a.level }}</span>
              <p>{{ a.text }}</p>
            </div>
            <div class="ml-alert-side">
              <span class="ml-alert-time">{{ a.time }}</span>
              <button class="ml-dismiss" @click="dismissAlert(a.id)">处理</button>
            </div>
          </div>
          <div v-if="alerts.length === 0" class="ml-empty">当前无未处理预警。</div>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.ml-root {
  min-height: 100vh;
  background: #0a1118;
  color: #e6f1f8;
  font-family: 'Red Hat Mono', 'Noto Sans SC', monospace;
  padding-bottom: 100px;
}
.ml-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1240px; margin: 0 auto; padding: 20px 28px;
  border-bottom: 1px solid rgba(34,211,238,0.2); flex-wrap: wrap; gap: 14px;
}
.ml-brand { display: flex; align-items: center; gap: 12px; }
.ml-pulse { width: 12px; height: 12px; border-radius: 50%; background: #22d3ee; box-shadow: 0 0 12px #22d3ee; animation: mlblink 1.2s infinite; }
@keyframes mlblink { 50% { opacity: 0.3; } }
.ml-brand strong { display: block; font-size: 17px; letter-spacing: 0.04em; }
.ml-brand span { font-size: 11.5px; color: #7da3b8; }
.ml-patient-switch { display: flex; gap: 8px; flex-wrap: wrap; }
.ml-patient-btn { background: rgba(34,211,238,0.06); border: 1px solid rgba(34,211,238,0.25); color: #9fc3d6; padding: 7px 13px; border-radius: 8px; font-size: 12px; }
.ml-patient-btn.active { background: #22d3ee; color: #06121a; font-weight: 700; }
.ml-clock { display: flex; align-items: center; gap: 8px; font-size: 12px; color: #7da3b8; }
.ml-live-dot { width: 8px; height: 8px; border-radius: 50%; background: #34d399; }

.ml-main { max-width: 1240px; margin: 0 auto; padding: 24px 28px; display: grid; grid-template-columns: 1.3fr 1fr; gap: 20px; }
.ml-ecg-panel { grid-column: 1 / -1; }
.ml-panel-head { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; font-size: 12.5px; color: #7da3b8; margin-bottom: 14px; }
.ml-cyan { color: #22d3ee; }
.ml-ecg-panel, .ml-lab-panel, .ml-alert-panel {
  background: #101b26; border: 1px solid rgba(34,211,238,0.18); border-radius: 14px; padding: 18px;
}
.ml-ecg-svg { width: 100%; height: auto; display: block; background: rgba(6,14,20,0.6); border-radius: 10px; }
.ml-vitals { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 14px; }
.ml-vital { background: rgba(6,14,20,0.6); border: 1px solid rgba(34,211,238,0.12); border-radius: 10px; padding: 12px 14px; }
.ml-vital span { display: block; font-size: 11px; color: #7da3b8; margin-bottom: 6px; }
.ml-vital strong { font-size: 26px; }
.ml-vital small { font-size: 12px; color: #7da3b8; margin-left: 4px; }
.ml-red { color: #f87171; }
.ml-amber { color: #fbbf24; }

.ml-lab-filters { display: flex; gap: 6px; flex-wrap: wrap; }
.ml-filter { background: transparent; border: 1px solid rgba(34,211,238,0.25); color: #9fc3d6; padding: 4px 10px; border-radius: 6px; font-size: 11.5px; }
.ml-filter.active { background: #22d3ee; color: #06121a; font-weight: 700; }
.ml-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.ml-table th { text-align: left; color: #7da3b8; font-weight: 500; padding: 8px 10px; border-bottom: 1px solid rgba(34,211,238,0.15); }
.ml-table td { padding: 9px 10px; border-bottom: 1px solid rgba(34,211,238,0.08); }
.ml-num { font-weight: 700; }
.ml-muted { color: #7da3b8; }
.ml-status { padding: 3px 9px; border-radius: 999px; font-size: 11.5px; }
.ml-正常 { background: rgba(52,211,153,0.15); color: #34d399; }
.ml-偏高 { background: rgba(251,191,36,0.15); color: #fbbf24; }
.ml-偏低 { background: rgba(96,165,250,0.15); color: #60a5fa; }
.ml-危急 { background: rgba(248,113,113,0.18); color: #f87171; }

.ml-alert-list { display: flex; flex-direction: column; gap: 10px; }
.ml-alert { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 12px 14px; border-radius: 10px; border-left: 3px solid; background: rgba(6,14,20,0.5); }
.ml-al-危急 { border-color: #f87171; }
.ml-al-警告 { border-color: #fbbf24; }
.ml-al-提示 { border-color: #60a5fa; }
.ml-alert-level { font-size: 11px; padding: 2px 8px; border-radius: 999px; margin-right: 8px; }
.ml-al-危急 .ml-alert-level { background: rgba(248,113,113,0.2); color: #f87171; }
.ml-al-警告 .ml-alert-level { background: rgba(251,191,36,0.2); color: #fbbf24; }
.ml-al-提示 .ml-alert-level { background: rgba(96,165,250,0.2); color: #60a5fa; }
.ml-alert-body p { margin: 6px 0 0; font-size: 13px; line-height: 1.6; }
.ml-alert-side { display: flex; flex-direction: column; align-items: flex-end; gap: 8px; flex-shrink: 0; }
.ml-alert-time { font-size: 11px; color: #7da3b8; }
.ml-dismiss { background: transparent; border: 1px solid rgba(34,211,238,0.3); color: #9fc3d6; padding: 4px 10px; border-radius: 6px; font-size: 11.5px; }
.ml-empty { color: #7da3b8; font-size: 13px; padding: 12px; }

@media (max-width: 900px) {
  .ml-main { grid-template-columns: 1fr; }
  .ml-vitals { grid-template-columns: 1fr 1fr; }
}
</style>
