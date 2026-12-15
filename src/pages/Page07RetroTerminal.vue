<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const phosphor = ref('green') // 'green' | 'amber'
const commandInput = ref('')
const uptime = ref(0)
const activeSat = ref('SAT-04 HELIOS')
const uplinkPower = ref(true)

const logs = ref([
  { type: 'sys', text: 'ORBITAL.OS KERNEL v4.2.19 INITIALIZED [OK]' },
  { type: 'sys', text: 'ESTABLISHED DEEP-SPACE LINK: DSN-GOLDSTONE -> 14.21 dBm' },
  { type: 'ok', text: '4 ORBITAL RELAYS LOCKED. TYPE "help" FOR COMMAND LIST.' },
])

let clockTimer = null

const executeCommand = () => {
  const raw = commandInput.value.trim()
  if (!raw) return
  const cmd = raw.toLowerCase()
  logs.value.push({ type: 'cmd', text: `root@orbital:~$ ${raw}` })

  if (cmd === 'help') {
    logs.value.push({ type: 'out', text: 'AVAILABLE COMMANDS:' })
    logs.value.push({ type: 'out', text: '  status  - 显示深空站遥测状态' })
    logs.value.push({ type: 'out', text: '  scan    - 扫描近地轨道扇区目标' })
    logs.value.push({ type: 'out', text: '  amber   - 切换磷光琥珀屏 (P3)' })
    logs.value.push({ type: 'out', text: '  green   - 切换磷光翠绿屏 (P1)' })
    logs.value.push({ type: 'out', text: '  clear   - 清空终端缓冲区' })
  } else if (cmd === 'status') {
    logs.value.push({ type: 'ok', text: `LINK: ${uplinkPower.value ? 'NOMINAL' : 'STANDBY'} | LATENCY: 38ms | TEMP: -41.2°C | ACTIVE: ${activeSat.value}` })
  } else if (cmd === 'scan') {
    logs.value.push({ type: 'warn', text: 'SCANNING SECTOR 07-G... 3 OBJECTS DETECTED: [HELIOS-04, KEPLER-9, VOYAGER-RELAY]' })
  } else if (cmd === 'amber') {
    phosphor.value = 'amber'
    logs.value.push({ type: 'ok', text: 'PHOSPHOR PROFILE SWITCHED TO P3 AMBER.' })
  } else if (cmd === 'green') {
    phosphor.value = 'green'
    logs.value.push({ type: 'ok', text: 'PHOSPHOR PROFILE SWITCHED TO P1 EMERALD.' })
  } else if (cmd === 'clear') {
    logs.value = []
  } else {
    logs.value.push({ type: 'err', text: `UNKNOWN COMMAND "${raw}". TYPE "help" TO LIST COMMANDS.` })
  }

  commandInput.value = ''
}

const quickRun = (cmd) => {
  commandInput.value = cmd
  executeCommand()
}

onMounted(() => {
  clockTimer = setInterval(() => {
    uptime.value += 1
  }, 1000)
})

onBeforeUnmount(() => {
  if (clockTimer) clearInterval(clockTimer)
})
</script>

<template>
  <div :class="['tm-root', phosphor === 'amber' ? 'tm-amber' : 'tm-green']">
    <div class="tm-scanlines" aria-hidden="true"></div>

    <div class="tm-wrap">
      <!-- Top Status Bar -->
      <header class="tm-bar">
        <div class="tm-bar-left">
          <span class="tm-led"></span>
          <strong>ORBITAL.OS // v4.2</strong>
          <span>[DEEP SPACE TELEMETRY CONSOLE]</span>
        </div>
        <div class="tm-bar-right">
          <button class="tm-btn" @click="phosphor = phosphor === 'green' ? 'amber' : 'green'">
            PHOSPHOR: {{ phosphor.toUpperCase() }}
          </button>
          <span>UPTIME: {{ String(uptime).padStart(4, '0') }}s</span>
        </div>
      </header>

      <!-- Main Telemetry Grid -->
      <div class="tm-grid">
        <!-- Left: Orbital Radar -->
        <section class="tm-panel">
          <div class="tm-panel-head">
            <span>01 // ORBITAL RADAR</span>
            <span>SECTOR 07-G</span>
          </div>
          <div class="tm-radar-box">
            <svg viewBox="0 0 260 260" class="tm-radar-svg" aria-hidden="true">
              <circle cx="130" cy="130" r="115" fill="none" stroke="currentColor" stroke-opacity="0.25" />
              <circle cx="130" cy="130" r="78" fill="none" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="4 4" />
              <circle cx="130" cy="130" r="40" fill="none" stroke="currentColor" stroke-opacity="0.25" />
              <line x1="130" y1="15" x2="130" y2="245" stroke="currentColor" stroke-opacity="0.2" />
              <line x1="15" y1="130" x2="245" y2="130" stroke="currentColor" stroke-opacity="0.2" />
              <g class="tm-sweep">
                <path d="M130 130 L130 15 A115 115 0 0 1 215 52 Z" fill="currentColor" fill-opacity="0.16" />
                <line x1="130" y1="130" x2="130" y2="15" stroke="currentColor" stroke-width="1.8" />
              </g>
              <circle cx="176" cy="82" r="4.5" fill="currentColor" />
              <circle cx="86" cy="172" r="4" fill="currentColor" opacity="0.7" />
              <circle cx="192" cy="164" r="5" fill="var(--tm-warn)" />
            </svg>
          </div>
          <div class="tm-sat-list">
            <button
              v-for="sat in ['SAT-04 HELIOS', 'SAT-09 KEPLER', 'SAT-12 RELAY-X']"
              :key="sat"
              :class="['tm-sat-btn', { active: activeSat === sat }]"
              @click="activeSat = sat"
            >
              <span>&gt; {{ sat }}</span>
              <span>{{ sat === activeSat ? 'LOCKED' : 'IDLE' }}</span>
            </button>
          </div>
        </section>

        <!-- Right: Metrics + Interactive CLI -->
        <div class="tm-right-col">
          <section class="tm-kpi-row">
            <div class="tm-kpi">
              <span class="tm-kpi-label">SIGNAL GAIN</span>
              <strong class="tm-kpi-val">14.28 dBm</strong>
              <span class="tm-kpi-sub">SNR 98.4% · LOCKED</span>
            </div>
            <div class="tm-kpi">
              <span class="tm-kpi-label">ORBIT VELOCITY</span>
              <strong class="tm-kpi-val">7.66 km/s</strong>
              <span class="tm-kpi-sub">ALT 418.4 KM · LEO</span>
            </div>
            <div class="tm-kpi">
              <span class="tm-kpi-label">UPLINK BEACON</span>
              <strong class="tm-kpi-val">{{ uplinkPower ? 'ONLINE' : 'MUTED' }}</strong>
              <button class="tm-btn tm-mt" @click="uplinkPower = !uplinkPower">
                TOGGLE LINK
              </button>
            </div>
          </section>

          <!-- Interactive Terminal -->
          <section class="tm-panel tm-cli-panel">
            <div class="tm-panel-head">
              <span>02 // INTERACTIVE COMMAND SHELL</span>
              <span>TTY0 // 9600 BAUD</span>
            </div>

            <div class="tm-logs">
              <div v-for="(entry, idx) in logs" :key="idx" :class="['tm-line', 'tm-' + entry.type]">
                {{ entry.text }}
              </div>
            </div>

            <div class="tm-quick-cmds">
              <span>QUICK:</span>
              <button class="tm-btn" @click="quickRun('status')">status</button>
              <button class="tm-btn" @click="quickRun('scan')">scan</button>
              <button class="tm-btn" @click="quickRun('amber')">amber</button>
              <button class="tm-btn" @click="quickRun('green')">green</button>
              <button class="tm-btn" @click="quickRun('clear')">clear</button>
            </div>

            <form class="tm-input-form" @submit.prevent="executeCommand">
              <span class="tm-prompt">root@orbital:~$</span>
              <input
                v-model="commandInput"
                type="text"
                placeholder="输入 help / status / scan / amber..."
                class="tm-input"
                autofocus
              />
              <button type="submit" class="tm-btn">EXEC</button>
            </form>
          </section>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tm-root {
  --tm-fg: #33ff88;
  --tm-dim: #19663a;
  --tm-bg: #060a07;
  --tm-panel: #0a140d;
  --tm-warn: #ffb020;
  --tm-err: #ff5252;
  min-height: 100vh;
  background: var(--tm-bg);
  color: var(--tm-fg);
  font-family: 'JetBrains Mono', 'Noto Sans SC', monospace;
  position: relative;
  padding-bottom: 110px;
  text-shadow: 0 0 8px color-mix(in srgb, var(--tm-fg) 42%, transparent);
}

.tm-amber {
  --tm-fg: #ffb020;
  --tm-dim: #6b450b;
  --tm-bg: #0b0804;
  --tm-panel: #150f07;
}

.tm-scanlines {
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 2;
  background:
    linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.22) 50%),
    radial-gradient(circle at center, transparent 58%, rgba(0, 0, 0, 0.65) 100%);
  background-size: 100% 4px, 100% 100%;
}

.tm-wrap {
  position: relative;
  z-index: 3;
  max-width: 1220px;
  margin: 0 auto;
  padding: 24px 28px;
}

.tm-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  border: 1px solid var(--tm-fg);
  padding: 12px 18px;
  background: var(--tm-panel);
  margin-bottom: 20px;
  font-size: 13px;
}

.tm-bar-left,
.tm-bar-right {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.tm-led {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--tm-fg);
  box-shadow: 0 0 10px var(--tm-fg);
  animation: tm-blink 1.4s infinite;
}

@keyframes tm-blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.35; }
}

.tm-grid {
  display: grid;
  grid-template-columns: 360px 1fr;
  gap: 20px;
}

.tm-panel {
  border: 1px solid var(--tm-dim);
  background: var(--tm-panel);
  padding: 16px;
  box-shadow: inset 0 0 24px rgba(0, 0, 0, 0.65);
}

.tm-panel-head {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  padding-bottom: 10px;
  margin-bottom: 14px;
  border-bottom: 1px dashed var(--tm-dim);
}

.tm-radar-box {
  display: grid;
  place-items: center;
  padding: 8px 0 14px;
}

.tm-radar-svg {
  width: 248px;
  height: 248px;
}

.tm-sweep {
  transform-origin: 130px 130px;
  animation: tm-rot 5.5s linear infinite;
}

@keyframes tm-rot {
  to { transform: rotate(360deg); }
}

.tm-sat-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.tm-sat-btn {
  display: flex;
  justify-content: space-between;
  background: transparent;
  border: 1px solid var(--tm-dim);
  padding: 9px 12px;
  color: var(--tm-fg);
  font-family: inherit;
  font-size: 12.5px;
}

.tm-sat-btn.active,
.tm-sat-btn:hover {
  background: color-mix(in srgb, var(--tm-fg) 16%, transparent);
  border-color: var(--tm-fg);
}

.tm-right-col {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.tm-kpi-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.tm-kpi {
  border: 1px solid var(--tm-dim);
  background: var(--tm-panel);
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.tm-kpi-label {
  font-size: 11px;
  opacity: 0.72;
}

.tm-kpi-val {
  font-family: 'VT323', monospace;
  font-size: 40px;
  line-height: 0.95;
}

.tm-kpi-sub {
  font-size: 11px;
  color: var(--tm-warn);
}

.tm-btn {
  background: transparent;
  color: var(--tm-fg);
  border: 1px solid var(--tm-fg);
  padding: 5px 11px;
  font-family: inherit;
  font-size: 11.5px;
}

.tm-btn:hover {
  background: var(--tm-fg);
  color: var(--tm-bg);
  text-shadow: none;
}

.tm-mt {
  margin-top: 6px;
  align-self: flex-start;
}

.tm-cli-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.tm-logs {
  min-height: 230px;
  max-height: 290px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 7px;
  font-size: 13px;
  margin-bottom: 16px;
  padding: 10px;
  background: rgba(0, 0, 0, 0.38);
  border: 1px solid var(--tm-dim);
}

.tm-cmd { opacity: 0.95; }
.tm-ok { color: var(--tm-fg); }
.tm-warn { color: var(--tm-warn); }
.tm-err { color: var(--tm-err); }
.tm-out { opacity: 0.84; }

.tm-quick-cmds {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 12px;
  font-size: 12px;
}

.tm-input-form {
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid var(--tm-fg);
  padding: 8px 12px;
  background: rgba(0, 0, 0, 0.55);
}

.tm-prompt {
  font-weight: 700;
  white-space: nowrap;
}

.tm-input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  color: var(--tm-fg);
  font-family: inherit;
  font-size: 13.5px;
}

@media (max-width: 920px) {
  .tm-grid,
  .tm-kpi-row {
    grid-template-columns: 1fr;
  }
}
</style>
