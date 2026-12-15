<script setup>
import { ref, onBeforeUnmount } from 'vue'

const tracks = [
  { id: '01', title: 'LIQUID_MERCURY.exe', artist: 'CYBERIA 99', bpm: 132, freq: 220, scale: [0, 3, 7, 10, 12], duration: '03:48' },
  { id: '02', title: 'NEON_DIALUP_56K', artist: 'KIRA // MODEM', bpm: 142, freq: 261.6, scale: [0, 2, 7, 9, 14], duration: '04:12' },
  { id: '03', title: 'SILVER_ORBITAL_2K', artist: 'VELVET PIXEL', bpm: 128, freq: 196, scale: [0, 5, 7, 12, 15], duration: '02:56' },
]

const currentTrackIdx = ref(0)
const isPlaying = ref(false)
const activeStep = ref(0)
const eqBars = ref([32, 58, 44, 76, 62, 28, 84, 52, 40, 68, 48, 30, 72, 56])
const cartCount = ref(0)

let audioCtx = null
let seqTimer = null

const playStep = () => {
  const track = tracks[currentTrackIdx.value]
  const noteSemitones = track.scale[activeStep.value % track.scale.length]
  const freq = track.freq * Math.pow(2, noteSemitones / 12)
  activeStep.value = (activeStep.value + 1) % 16

  eqBars.value = eqBars.value.map((_, idx) => {
    const wave = Math.sin((Date.now() / 140) + idx * 0.7) * 38 + 52
    return Math.max(14, Math.min(96, Math.round(wave)))
  })

  try {
    if (!audioCtx) {
      const Ctx = window.AudioContext || window.webkitAudioContext
      if (Ctx) audioCtx = new Ctx()
    }
    if (audioCtx && audioCtx.state === 'suspended') {
      audioCtx.resume()
    }
    if (audioCtx) {
      const osc = audioCtx.createOscillator()
      const gain = audioCtx.createGain()
      osc.type = activeStep.value % 4 === 0 ? 'sawtooth' : 'triangle'
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime)
      gain.gain.setValueAtTime(0.035, audioCtx.currentTime)
      gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.16)
      osc.connect(gain)
      gain.connect(audioCtx.destination)
      osc.start()
      osc.stop(audioCtx.currentTime + 0.17)
    }
  } catch {
    // Fallback gracefully if audio context blocked
  }
}

const togglePlay = () => {
  if (isPlaying.value) {
    stopSynth()
  } else {
    isPlaying.value = true
    playStep()
    seqTimer = setInterval(playStep, 185)
  }
}

const selectTrack = (idx) => {
  currentTrackIdx.value = idx
  activeStep.value = 0
  if (!isPlaying.value) {
    togglePlay()
  }
}

const stopSynth = () => {
  isPlaying.value = false
  if (seqTimer) {
    clearInterval(seqTimer)
    seqTimer = null
  }
}

onBeforeUnmount(() => {
  stopSynth()
  if (audioCtx) audioCtx.close()
})
</script>

<template>
  <div class="y2k-root">
    <div class="y2k-scanlines" aria-hidden="true"></div>
    <div class="y2k-orb y2k-orb-a" aria-hidden="true"></div>
    <div class="y2k-orb y2k-orb-b" aria-hidden="true"></div>

    <div class="y2k-wrap">
      <!-- Top Bar -->
      <header class="y2k-nav">
        <div class="y2k-logo">
          <span class="y2k-star">✦</span>
          <span>CHROME://999</span>
        </div>
        <div class="y2k-status-pill">
          <span class="y2k-dot"></span>
          SYS.AUDIO // {{ isPlaying ? 'TRANSMITTING' : 'STANDBY' }}
        </div>
        <button class="y2k-bag-btn" @click="cartCount++">
          ARCHIVE BOX [{{ cartCount }}]
        </button>
      </header>

      <!-- Hero -->
      <section class="y2k-hero">
        <div class="y2k-hero-text">
          <div class="y2k-pixel-tag">Y2K // CYBER-SONIC DROP 2026</div>
          <h1 class="y2k-title">
            LIQUID<br />
            <span class="y2k-chrome-text">CHROME</span><br />
            FUTURE
          </h1>
          <p class="y2k-desc">
            实验电子音乐厂牌与数字先锋服饰胶囊企划。融合液态金属反射、像素终端与 2000 年代未来主义想象，打造高能赛博声场。
          </p>
          <div class="y2k-actions">
            <button class="y2k-chrome-btn" @click="togglePlay">
              {{ isPlaying ? '■ STOP SYNTH' : '▶ PLAY SYNTH PREVIEW' }}
            </button>
            <button class="y2k-ghost-btn" @click="cartCount++">
              + ADD VINYL TO BOX (¥268)
            </button>
          </div>
        </div>

        <!-- Chrome CD / Orbital Visualizer -->
        <div class="y2k-disc-stage">
          <div class="y2k-chrome-card">
            <div class="y2k-card-head">
              <span>CD-R // 999</span>
              <span>{{ tracks[currentTrackIdx].bpm }} BPM</span>
            </div>
            <div :class="['y2k-cd-disc', { spinning: isPlaying }]">
              <div class="y2k-cd-sheen"></div>
              <div class="y2k-cd-hole"></div>
            </div>
            <div class="y2k-track-now">
              <div class="y2k-pixel-sub">NOW LOADED</div>
              <strong>{{ tracks[currentTrackIdx].title }}</strong>
              <span>{{ tracks[currentTrackIdx].artist }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Interactive WebAudio Synth Deck -->
      <section class="y2k-deck">
        <div class="y2k-deck-top">
          <div>
            <span class="y2k-pixel-sub">INTERACTIVE WEB-AUDIO SYNTHESIZER</span>
            <h2>TRIPLE TRACK DECK // 试听合成器</h2>
          </div>
          <button :class="['y2k-play-pill', { active: isPlaying }]" @click="togglePlay">
            {{ isPlaying ? 'PAUSE' : 'LAUNCH AUDIO' }}
          </button>
        </div>

        <div class="y2k-eq" aria-hidden="true">
          <div
            v-for="(bar, i) in eqBars"
            :key="i"
            class="y2k-eq-bar"
            :style="{ height: (isPlaying ? bar : 18 + ((i * 13) % 24)) + '%' }"
          ></div>
        </div>

        <div class="y2k-track-grid">
          <button
            v-for="(t, i) in tracks"
            :key="t.id"
            :class="['y2k-track-row', { active: currentTrackIdx === i }]"
            @click="selectTrack(i)"
          >
            <span class="y2k-track-id">{{ t.id }}</span>
            <div class="y2k-track-meta">
              <strong>{{ t.title }}</strong>
              <span>{{ t.artist }}</span>
            </div>
            <span class="y2k-mono">{{ t.bpm }} BPM</span>
            <span class="y2k-mono">{{ t.duration }}</span>
          </button>
        </div>
      </section>

      <!-- Drop Specs -->
      <section class="y2k-capsules">
        <div class="y2k-cap-card">
          <span class="y2k-cap-num">01</span>
          <h3>CHROME 999 LP</h3>
          <p>180g 银镜面半透明彩胶 + 镭射烫银压纹封套，限量发行 500 张。</p>
          <button class="y2k-mini-add" @click="cartCount++">加入收藏箱 +</button>
        </div>
        <div class="y2k-cap-card">
          <span class="y2k-cap-num">02</span>
          <h3>LIQUID METAL TEE</h3>
          <p>320g 重磅液氨丝光棉，胸前酸性金属 3M 反光转印图形。</p>
          <button class="y2k-mini-add" @click="cartCount++">加入收藏箱 +</button>
        </div>
        <div class="y2k-cap-card">
          <span class="y2k-cap-num">03</span>
          <h3>CYBER SONIC PASS</h3>
          <p>解锁 24-bit WAV 无损分轨、采样包与线上虚拟俱乐部入场密钥。</p>
          <button class="y2k-mini-add" @click="cartCount++">加入收藏箱 +</button>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.y2k-root {
  position: relative;
  min-height: 100vh;
  background: #050507;
  color: #dce3ec;
  font-family: 'Unbounded', 'Noto Sans SC', sans-serif;
  overflow-x: hidden;
  padding-bottom: 110px;
}

.y2k-scanlines {
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 1;
  background: repeating-linear-gradient(
    to bottom,
    rgba(255, 255, 255, 0.025) 0px,
    rgba(255, 255, 255, 0.025) 1px,
    transparent 1px,
    transparent 4px
  );
}

.y2k-orb {
  position: fixed;
  border-radius: 50%;
  filter: blur(110px);
  pointer-events: none;
  opacity: 0.34;
}

.y2k-orb-a {
  width: 440px;
  height: 440px;
  background: #00f0ff;
  top: -120px;
  right: -80px;
}

.y2k-orb-b {
  width: 380px;
  height: 380px;
  background: #b8ff00;
  bottom: 80px;
  left: -140px;
  opacity: 0.2;
}

.y2k-wrap {
  position: relative;
  z-index: 2;
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 28px;
}

.y2k-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 0;
  border-bottom: 1px solid rgba(220, 227, 236, 0.2);
  gap: 12px;
  flex-wrap: wrap;
}

.y2k-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
  font-size: 17px;
  letter-spacing: 0.08em;
}

.y2k-star {
  color: #b8ff00;
  font-size: 22px;
}

.y2k-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 7px 14px;
  border-radius: 999px;
  border: 1px solid rgba(220, 227, 236, 0.3);
  background: rgba(255, 255, 255, 0.04);
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
}

.y2k-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #b8ff00;
  box-shadow: 0 0 10px #b8ff00;
}

.y2k-bag-btn {
  background: linear-gradient(135deg, #ffffff 0%, #99a5b8 45%, #eef4ff 65%, #657084 100%);
  color: #050507;
  border: none;
  padding: 10px 18px;
  border-radius: 999px;
  font-family: 'Silkscreen', monospace;
  font-size: 12px;
  font-weight: 700;
}

.y2k-hero {
  display: grid;
  grid-template-columns: 1.2fr 0.85fr;
  gap: 44px;
  padding: 54px 0 46px;
  align-items: center;
}

.y2k-pixel-tag {
  display: inline-block;
  padding: 6px 12px;
  border: 1px solid #00f0ff;
  color: #00f0ff;
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  margin-bottom: 18px;
  background: rgba(0, 240, 255, 0.08);
}

.y2k-title {
  margin: 0 0 20px;
  font-size: clamp(44px, 6.8vw, 82px);
  line-height: 0.96;
  font-weight: 800;
  letter-spacing: -0.03em;
}

.y2k-chrome-text {
  background: linear-gradient(180deg, #ffffff 0%, #c8d6e8 32%, #4a5568 54%, #e2f1ff 74%, #00f0ff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 6px 24px rgba(0, 240, 255, 0.3));
}

.y2k-desc {
  font-family: 'Noto Sans SC', sans-serif;
  color: #a4b0c2;
  line-height: 1.8;
  font-size: 15.5px;
  max-width: 500px;
  margin: 0 0 28px;
}

.y2k-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.y2k-chrome-btn {
  background: linear-gradient(180deg, #ffffff 0%, #c6d0df 48%, #7f8a9c 52%, #eef5ff 100%);
  color: #050507;
  border: 1px solid #fff;
  padding: 14px 24px;
  border-radius: 999px;
  font-family: 'Silkscreen', monospace;
  font-size: 12px;
  font-weight: 700;
  box-shadow: 0 0 24px rgba(0, 240, 255, 0.25);
}

.y2k-ghost-btn {
  background: rgba(255, 255, 255, 0.04);
  color: #b8ff00;
  border: 1px solid #b8ff00;
  padding: 14px 22px;
  border-radius: 999px;
  font-family: 'Silkscreen', 'Noto Sans SC', monospace;
  font-size: 12px;
}

.y2k-chrome-card {
  border-radius: 28px;
  padding: 26px;
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.14) 0%, rgba(20, 24, 34, 0.88) 45%, rgba(0, 240, 255, 0.14) 100%);
  border: 1.5px solid rgba(255, 255, 255, 0.28);
  box-shadow: 0 28px 60px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.45);
  text-align: center;
}

.y2k-card-head {
  display: flex;
  justify-content: space-between;
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  color: #c2d0e2;
  margin-bottom: 18px;
}

.y2k-cd-disc {
  width: 210px;
  height: 210px;
  margin: 0 auto 20px;
  border-radius: 50%;
  background: conic-gradient(
    from 0deg,
    #f8fbff,
    #697589,
    #d7e5f8,
    #1d232f,
    #00f0ff,
    #f8fbff,
    #8c98ab,
    #b8ff00,
    #f8fbff
  );
  display: grid;
  place-items: center;
  position: relative;
  box-shadow: 0 0 36px rgba(0, 240, 255, 0.32), inset 0 0 0 3px rgba(255, 255, 255, 0.6);
}

.y2k-cd-disc.spinning {
  animation: y2k-spin 4.5s linear infinite;
}

@keyframes y2k-spin {
  to { transform: rotate(360deg); }
}

.y2k-cd-hole {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: #0b0d12;
  border: 4px solid rgba(255, 255, 255, 0.75);
}

.y2k-track-now strong {
  display: block;
  font-size: 16px;
  margin: 4px 0;
  color: #fff;
}

.y2k-track-now span {
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  color: #00f0ff;
}

.y2k-pixel-sub {
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  color: #b8ff00;
  letter-spacing: 0.08em;
}

.y2k-deck {
  margin-top: 20px;
  padding: 28px;
  border-radius: 24px;
  background: rgba(16, 20, 29, 0.85);
  border: 1px solid rgba(220, 227, 236, 0.22);
  backdrop-filter: blur(14px);
}

.y2k-deck-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 22px;
}

.y2k-deck-top h2 {
  margin: 6px 0 0;
  font-size: 22px;
}

.y2k-play-pill {
  background: #b8ff00;
  color: #050507;
  border: none;
  padding: 11px 22px;
  border-radius: 999px;
  font-family: 'Silkscreen', monospace;
  font-size: 12px;
  font-weight: 700;
}

.y2k-play-pill.active {
  background: #ff2a6d;
  color: #fff;
}

.y2k-eq {
  height: 92px;
  display: grid;
  grid-template-columns: repeat(14, 1fr);
  gap: 8px;
  align-items: end;
  padding: 12px 16px;
  background: #07090d;
  border-radius: 14px;
  border: 1px solid rgba(0, 240, 255, 0.25);
  margin-bottom: 20px;
}

.y2k-eq-bar {
  border-radius: 4px 4px 0 0;
  background: linear-gradient(180deg, #b8ff00 0%, #00f0ff 60%, #48566b 100%);
  transition: height 0.16s ease;
}

.y2k-track-grid {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.y2k-track-row {
  display: grid;
  grid-template-columns: 44px 1fr 90px 70px;
  align-items: center;
  gap: 12px;
  padding: 14px 18px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #dce3ec;
  text-align: left;
  transition: border-color 0.2s, background 0.2s;
}

.y2k-track-row.active,
.y2k-track-row:hover {
  border-color: #00f0ff;
  background: rgba(0, 240, 255, 0.1);
}

.y2k-track-id {
  font-family: 'Silkscreen', monospace;
  color: #b8ff00;
}

.y2k-track-meta strong {
  display: block;
  font-size: 14px;
}

.y2k-track-meta span {
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  color: #8c99ad;
}

.y2k-mono {
  font-family: 'Silkscreen', monospace;
  font-size: 11px;
  text-align: right;
}

.y2k-capsules {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 28px;
}

.y2k-cap-card {
  padding: 24px;
  border-radius: 20px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.08), rgba(14, 17, 24, 0.92));
  border: 1px solid rgba(255, 255, 255, 0.16);
}

.y2k-cap-num {
  font-family: 'Silkscreen', monospace;
  color: #00f0ff;
  font-size: 13px;
}

.y2k-cap-card h3 {
  margin: 10px 0 8px;
  font-size: 18px;
}

.y2k-cap-card p {
  margin: 0 0 18px;
  font-family: 'Noto Sans SC', sans-serif;
  color: #a4b0c2;
  font-size: 14px;
  line-height: 1.7;
}

.y2k-mini-add {
  background: transparent;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 999px;
  padding: 8px 16px;
  font-family: 'Silkscreen', 'Noto Sans SC', monospace;
  font-size: 12px;
}

.y2k-mini-add:hover {
  border-color: #b8ff00;
  color: #b8ff00;
}

@media (max-width: 900px) {
  .y2k-hero,
  .y2k-capsules {
    grid-template-columns: 1fr;
  }
}
</style>
