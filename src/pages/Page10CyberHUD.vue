<script setup>
import { ref, computed } from 'vue'

const mode = ref('PATROL')
const drones = [
  { id: 'UAV-01', callsign: 'FALCON-ALPHA', x: 150, y: 110, battery: 88, alt: '420m', speed: '64 km/h', status: 'NOMINAL', sector: 'SECTOR N-02' },
  { id: 'UAV-02', callsign: 'VIPER-BRAVO', x: 320, y: 180, battery: 64, alt: '580m', speed: '82 km/h', status: 'TRACKING', sector: 'SECTOR E-07' },
  { id: 'UAV-03', callsign: 'KESTREL-CHARLIE', x: 240, y: 80, battery: 92, alt: '350m', speed: '48 km/h', status: 'NOMINAL', sector: 'SECTOR C-01' },
  { id: 'UAV-04', callsign: 'RAVEN-DELTA', x: 390, y: 270, battery: 31, alt: '210m', speed: '52 km/h', status: 'RTB LOW BAT', sector: 'SECTOR S-04' },
]

const selectedDroneId = ref('UAV-01')
const activeDrone = computed(() => drones.find((d) => d.id === selectedDroneId.value))
</script>

<template>
  <div class="hud-root">
    <div class="hud-grid-bg" aria-hidden="true"></div>

    <div class="hud-wrap">
      <!-- Top Command Header -->
      <header class="hud-header">
        <div class="hud-title-block">
          <div class="hud-hex"></div>
          <div>
            <h1>AEGIS-X // AUTONOMOUS FLEET HUD</h1>
            <p>SPATIAL TELEMETRY · SWARM PROTOCOL v9.4 · ENCRYPTED</p>
          </div>
        </div>

        <div class="hud-mode-bar">
          <button
            v-for="m in ['PATROL', 'INTERCEPT', 'STEALTH']"
            :key="m"
            :class="['hud-mode-btn', { active: mode === m }]"
            @click="mode = m"
          >
            {{ m }}
          </button>
        </div>
      </header>

      <!-- Main Tactical Layout -->
      <div class="hud-main-grid">
        <!-- Center Tactical Map -->
        <section class="hud-panel hud-map-panel">
          <div class="hud-panel-label">
            <span>LIVE TACTICAL THEATER // SECTOR 09</span>
            <span class="hud-cyan">MODE: {{ mode }}</span>
          </div>

          <div class="hud-map-stage">
            <svg viewBox="0 0 520 360" class="hud-map-svg">
              <!-- Concentric Radar Rings -->
              <circle cx="260" cy="180" r="150" fill="none" stroke="#00E5FF" stroke-opacity="0.16" />
              <circle cx="260" cy="180" r="100" fill="none" stroke="#00E5FF" stroke-opacity="0.16" stroke-dasharray="5 5" />
              <circle cx="260" cy="180" r="50" fill="none" stroke="#00E5FF" stroke-opacity="0.22" />
              <line x1="20" y1="180" x2="500" y2="180" stroke="#00E5FF" stroke-opacity="0.12" />
              <line x1="260" y1="15" x2="260" y2="345" stroke="#00E5FF" stroke-opacity="0.12" />

              <!-- Flight Corridor Paths -->
              <polyline
                points="90,260 150,110 240,80 320,180 390,270"
                fill="none"
                stroke="#00E5FF"
                stroke-width="1.4"
                stroke-dasharray="6 4"
                stroke-opacity="0.55"
              />

              <!-- Clickable Drone Nodes -->
              <g
                v-for="d in drones"
                :key="d.id"
                class="hud-node"
                @click="selectedDroneId = d.id"
              >
                <circle
                  :cx="d.x"
                  :cy="d.y"
                  :r="selectedDroneId === d.id ? 22 : 14"
                  fill="none"
                  :stroke="d.battery < 35 ? '#FF4D6D' : '#00E5FF'"
                  :stroke-width="selectedDroneId === d.id ? 2 : 1"
                  stroke-dasharray="4 3"
                />
                <polygon
                  :points="`${d.x},${d.y - 8} ${d.x + 8},${d.y + 6} ${d.x - 8},${d.y + 6}`"
                  :fill="d.battery < 35 ? '#FF4D6D' : '#00E5FF'"
                />
                <text
                  :x="d.x + 14"
                  :y="d.y + 4"
                  fill="#E2F4FF"
                  font-family="JetBrains Mono, monospace"
                  font-size="11"
                >
                  {{ d.id }}
                </text>
              </g>
            </svg>

            <!-- Targeting Reticle Corners -->
            <span class="hud-reticle hud-r-tl"></span>
            <span class="hud-reticle hud-r-tr"></span>
            <span class="hud-reticle hud-r-bl"></span>
            <span class="hud-reticle hud-r-br"></span>
          </div>
        </section>

        <!-- Right Inspector Column -->
        <aside class="hud-side-col">
          <section class="hud-panel">
            <div class="hud-panel-label">
              <span>UNIT TELEMETRY</span>
              <span :class="activeDrone.battery < 35 ? 'hud-coral' : 'hud-cyan'">
                {{ activeDrone.status }}
              </span>
            </div>
            <h2 class="hud-callsign">{{ activeDrone.callsign }}</h2>
            <p class="hud-sector">ID: {{ activeDrone.id }} · {{ activeDrone.sector }}</p>

            <div class="hud-stat-grid">
              <div class="hud-stat">
                <span>ALTITUDE 高度</span>
                <strong>{{ activeDrone.alt }}</strong>
              </div>
              <div class="hud-stat">
                <span>AIRSPEED 航速</span>
                <strong>{{ activeDrone.speed }}</strong>
              </div>
              <div class="hud-stat">
                <span>BATTERY 电量</span>
                <strong :class="{ 'hud-coral': activeDrone.battery < 35 }">
                  {{ activeDrone.battery }}%
                </strong>
              </div>
              <div class="hud-stat">
                <span>LINK PING</span>
                <strong>11 ms</strong>
              </div>
            </div>

            <div class="hud-bat-bar">
              <div
                class="hud-bat-fill"
                :style="{
                  width: activeDrone.battery + '%',
                  background: activeDrone.battery < 35 ? '#FF4D6D' : '#00E5FF'
                }"
              ></div>
            </div>
          </section>

          <section class="hud-panel">
            <div class="hud-panel-label">
              <span>SWARM ROSTER (CLICK NODE)</span>
              <span>4 ACTIVE</span>
            </div>
            <div class="hud-roster">
              <button
                v-for="d in drones"
                :key="d.id"
                :class="['hud-roster-btn', { active: selectedDroneId === d.id }]"
                @click="selectedDroneId = d.id"
              >
                <span>{{ d.id }} · {{ d.callsign }}</span>
                <span :class="d.battery < 35 ? 'hud-coral' : 'hud-amber'">{{ d.battery }}%</span>
              </button>
            </div>
          </section>
        </aside>
      </div>

      <!-- Bottom Telemetry Ribbon -->
      <section class="hud-ribbon">
        <div class="hud-rib-cell">
          <span>WIND VECTOR</span>
          <strong>285° / 14 KTS</strong>
        </div>
        <div class="hud-rib-cell">
          <span>OPTICAL LOCK</span>
          <strong class="hud-cyan">99.4% CONFIDENCE</strong>
        </div>
        <div class="hud-rib-cell">
          <span>THERMAL CORE</span>
          <strong>38.2 °C</strong>
        </div>
        <div class="hud-rib-cell">
          <span>ENCRYPTION</span>
          <strong class="hud-amber">AES-512 MESH</strong>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.hud-root {
  position: relative;
  min-height: 100vh;
  background: #060c18;
  color: #e2f4ff;
  font-family: 'Chakra Petch', 'Noto Sans SC', sans-serif;
  overflow-x: hidden;
  padding-bottom: 112px;
}

.hud-grid-bg {
  pointer-events: none;
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(0, 229, 255, 0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 229, 255, 0.06) 1px, transparent 1px);
  background-size: 36px 36px;
}

.hud-wrap {
  position: relative;
  z-index: 2;
  max-width: 1240px;
  margin: 0 auto;
  padding: 24px 28px;
}

.hud-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  padding-bottom: 18px;
  margin-bottom: 22px;
  border-bottom: 1px solid rgba(0, 229, 255, 0.25);
}

.hud-title-block {
  display: flex;
  align-items: center;
  gap: 14px;
}

.hud-hex {
  width: 24px;
  height: 24px;
  background: #00e5ff;
  clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  box-shadow: 0 0 18px #00e5ff;
}

.hud-title-block h1 {
  margin: 0;
  font-family: 'Orbitron', sans-serif;
  font-size: 20px;
  letter-spacing: 0.14em;
}

.hud-title-block p {
  margin: 4px 0 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #7ea3be;
}

.hud-mode-bar {
  display: flex;
  gap: 8px;
}

.hud-mode-btn {
  background: rgba(0, 229, 255, 0.06);
  border: 1px solid rgba(0, 229, 255, 0.35);
  color: #9ed9ec;
  padding: 8px 18px;
  font-family: 'Orbitron', sans-serif;
  font-size: 11.5px;
  letter-spacing: 0.12em;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
}

.hud-mode-btn.active {
  background: #00e5ff;
  color: #060c18;
  font-weight: 700;
}

.hud-main-grid {
  display: grid;
  grid-template-columns: 1.45fr 0.85fr;
  gap: 22px;
  margin-bottom: 22px;
}

.hud-panel {
  background: rgba(11, 23, 42, 0.78);
  border: 1px solid rgba(0, 229, 255, 0.32);
  padding: 20px;
  backdrop-filter: blur(8px);
  clip-path: polygon(16px 0, 100% 0, 100% calc(100% - 16px), calc(100% - 16px) 100%, 0 100%, 0 16px);
}

.hud-panel-label {
  display: flex;
  justify-content: space-between;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11.5px;
  color: #88aec9;
  margin-bottom: 14px;
}

.hud-cyan { color: #00e5ff; }
.hud-coral { color: #ff4d6d; }
.hud-amber { color: #ffc857; }

.hud-map-stage {
  position: relative;
  border: 1px solid rgba(0, 229, 255, 0.2);
  background: radial-gradient(circle at center, rgba(0, 229, 255, 0.09), rgba(4, 9, 18, 0.95));
}

.hud-map-svg {
  width: 100%;
  height: auto;
  display: block;
}

.hud-node {
  cursor: pointer;
}

.hud-reticle {
  position: absolute;
  width: 18px;
  height: 18px;
  border-color: #00e5ff;
  border-style: solid;
  pointer-events: none;
}

.hud-r-tl { top: 8px; left: 8px; border-width: 2px 0 0 2px; }
.hud-r-tr { top: 8px; right: 8px; border-width: 2px 2px 0 0; }
.hud-r-bl { bottom: 8px; left: 8px; border-width: 0 0 2px 2px; }
.hud-r-br { bottom: 8px; right: 8px; border-width: 0 2px 2px 0; }

.hud-side-col {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.hud-callsign {
  margin: 0 0 4px;
  font-family: 'Orbitron', sans-serif;
  font-size: 26px;
}

.hud-sector {
  margin: 0 0 18px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  color: #7ea3be;
}

.hud-stat-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 16px;
}

.hud-stat {
  background: rgba(0, 229, 255, 0.06);
  border: 1px solid rgba(0, 229, 255, 0.18);
  padding: 12px;
}

.hud-stat span {
  display: block;
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px;
  color: #82a6c2;
  margin-bottom: 6px;
}

.hud-stat strong {
  font-family: 'Orbitron', sans-serif;
  font-size: 18px;
}

.hud-bat-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  overflow: hidden;
}

.hud-bat-fill {
  height: 100%;
  transition: width 0.3s ease;
}

.hud-roster {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.hud-roster-btn {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(0, 229, 255, 0.2);
  padding: 11px 14px;
  color: #e2f4ff;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
}

.hud-roster-btn.active,
.hud-roster-btn:hover {
  background: rgba(0, 229, 255, 0.14);
  border-color: #00e5ff;
}

.hud-ribbon {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.hud-rib-cell {
  background: rgba(11, 23, 42, 0.78);
  border-top: 2px solid #00e5ff;
  padding: 14px 18px;
}

.hud-rib-cell span {
  display: block;
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: #82a6c2;
  margin-bottom: 6px;
}

.hud-rib-cell strong {
  font-family: 'Orbitron', sans-serif;
  font-size: 15px;
}

@media (max-width: 920px) {
  .hud-main-grid,
  .hud-ribbon {
    grid-template-columns: 1fr;
  }
}
</style>
