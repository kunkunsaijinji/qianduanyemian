<script setup>
import { ref } from 'vue'

const activeTab = ref('cocktails')
const selectedDrink = ref(0)
const reservationOpen = ref(false)
const reservedDone = ref(false)
const guestName = ref('')
const guestDate = ref('2026-12-20')
const guestSlot = ref('21:00 · 爵士四重奏现场')

const cocktails = [
  {
    name: 'MIDNIGHT SUNBURST',
    zh: '午夜日冕',
    base: '陈年干邑 · 苦艾酒 · 烟熏橙皮',
    price: '¥168',
    abv: '24% ABV',
    notes: { smoke: 88, citrus: 45, sweet: 30, oak: 92 },
    desc: '装入镌刻棱纹水晶杯，搭配烘烤肉桂火光轻熏，尾韵带有烤杏仁与黑樱桃可可的深邃回响。',
  },
  {
    name: 'GILDED VELOUR',
    zh: '鎏金天鹅绒',
    base: '植物学家金酒 · 接骨木花 · 24K 食用金箔',
    price: '¥182',
    abv: '19% ABV',
    notes: { smoke: 20, citrus: 72, sweet: 64, oak: 15 },
    desc: '澄清乳脂洗工艺赋予酒体丝缎般的澄澈质感，入口如香槟气泡般细腻舒展。',
  },
  {
    name: 'EMERALD NOCTURNE',
    zh: '祖母绿夜曲',
    base: '绿查特酒 · 龙舌兰 Reposado · 青柠油',
    price: '¥176',
    abv: '26% ABV',
    notes: { smoke: 68, citrus: 82, sweet: 40, oak: 58 },
    desc: '灵感源自 1927 年装饰艺术祖母绿胸针，草本辛香与微陈龙舌兰交织出清冽的夜晚张力。',
  },
  {
    name: 'VELVET BRASS',
    zh: '黄铜旧梦',
    base: '黑麦波本 · 无花果苦精 · 枫糖核桃',
    price: '¥165',
    abv: '28% ABV',
    notes: { smoke: 76, citrus: 30, sweet: 70, oak: 95 },
    desc: '手凿老冰缓慢融化，致敬爵士黄金年代的萨克斯风手，浓烈而温润。',
  },
]

const champagnes = [
  { name: 'KRUG GRANDE CUVÉE 171ÈME', zh: '库克陈年香槟', price: '¥580 / 杯', note: '烤榛子、蜂蜜布里欧修与青苹果酸度' },
  { name: 'DOM PÉRIGNON VINTAGE 2013', zh: '唐培里侬 2013', price: '¥620 / 杯', note: '白松露、尤加利叶与精准矿物感' },
  { name: 'BELLE ÉPOQUE ROSÉ', zh: '巴黎之花美好年代桃红', price: '¥490 / 杯', note: '红醋栗、白桃与玫瑰花瓣余韵' },
]

const currentDrink = () => cocktails[selectedDrink.value]

const submitReservation = () => {
  if (!guestName.value.trim()) return
  reservedDone.value = true
}
</script>

<template>
  <div class="ad-root">
    <!-- Decorative Top Frame -->
    <div class="ad-frame">
      <div class="ad-corner ad-tl"></div>
      <div class="ad-corner ad-tr"></div>
      <div class="ad-corner ad-bl"></div>
      <div class="ad-corner ad-br"></div>

      <!-- Nav -->
      <header class="ad-nav">
        <div class="ad-nav-links">
          <a href="#cellar">酒单 CELLAR</a>
          <a href="#jazz">爵士现场 LIVE</a>
        </div>
        <div class="ad-monogram">
          <svg viewBox="0 0 120 72" class="ad-emblem" aria-hidden="true">
            <path d="M60 4 L108 66 L12 66 Z" fill="none" stroke="#D4AF37" stroke-width="1.2" />
            <path d="M60 15 L96 60 L24 60 Z" fill="none" stroke="#D4AF37" stroke-width="0.9" />
            <circle cx="60" cy="44" r="10" fill="none" stroke="#D4AF37" stroke-width="1.2" />
            <circle cx="60" cy="44" r="3" fill="#D4AF37" />
          </svg>
        </div>
        <div class="ad-nav-right">
          <button class="ad-reserve-btn" @click="reservationOpen = true; reservedDone = false">
            预订席位 RESERVE
          </button>
        </div>
      </header>

      <!-- Hero -->
      <section class="ad-hero">
        <div class="ad-sunburst" aria-hidden="true">
          <svg viewBox="0 0 600 280" class="ad-sunburst-svg">
            <g stroke="#D4AF37" stroke-opacity="0.24" stroke-width="1">
              <line v-for="n in 19" :key="n" x1="300" y1="270" :x2="30 + (n - 1) * 30" y2="10" />
            </g>
            <path d="M180 270 A120 120 0 0 1 420 270" fill="none" stroke="#D4AF37" stroke-width="1.6" />
            <path d="M210 270 A90 90 0 0 1 390 270" fill="none" stroke="#D4AF37" stroke-width="1" stroke-dasharray="4 4" />
          </svg>
        </div>

        <p class="ad-eyebrow">EST. 1928 · PRIVATE JAZZ &amp; COCKTAIL SALON</p>
        <h1 class="ad-title">LE SOLEIL NOIR</h1>
        <div class="ad-divider">
          <span></span>
          <i>◆</i>
          <span></span>
        </div>
        <p class="ad-subtitle">
          隐匿于外滩历史建筑地下金库的装饰艺术酒廊。黑曜石吧台、手工切割水晶杯与低吟的大贝斯，为您留存午夜后的鎏金时刻。
        </p>
        <div class="ad-hero-cta">
          <a href="#cellar" class="ad-gold-btn">探索酒窖名单</a>
          <button class="ad-outline-btn" @click="reservationOpen = true; reservedDone = false">
            私人卡座预约
          </button>
        </div>
      </section>

      <!-- Cellar Section -->
      <section id="cellar" class="ad-section">
        <div class="ad-sec-header">
          <span class="ad-eyebrow">CURATED LIBATIONS</span>
          <h2 class="ad-sec-title">酒单与珍藏 CELLAR</h2>
          <div class="ad-switcher">
            <button
              :class="['ad-sw-btn', { active: activeTab === 'cocktails' }]"
              @click="activeTab = 'cocktails'"
            >
              招牌特调 SIGNATURES
            </button>
            <button
              :class="['ad-sw-btn', { active: activeTab === 'champagne' }]"
              @click="activeTab = 'champagne'"
            >
              稀有香槟 CHAMPAGNE
            </button>
          </div>
        </div>

        <div v-if="activeTab === 'cocktails'" class="ad-cellar-grid">
          <div class="ad-drink-list">
            <button
              v-for="(item, idx) in cocktails"
              :key="item.name"
              :class="['ad-drink-item', { active: selectedDrink === idx }]"
              @click="selectedDrink = idx"
            >
              <div>
                <div class="ad-drink-zh">{{ item.zh }}</div>
                <div class="ad-drink-en">{{ item.name }}</div>
              </div>
              <span class="ad-drink-price">{{ item.price }}</span>
            </button>
          </div>

          <div class="ad-tasting-card">
            <div class="ad-tasting-head">
              <div>
                <span class="ad-badge">{{ currentDrink().abv }}</span>
                <h3 class="ad-tasting-title">{{ currentDrink().zh }}</h3>
                <p class="ad-tasting-en">{{ currentDrink().name }}</p>
              </div>
              <span class="ad-tasting-price">{{ currentDrink().price }}</span>
            </div>
            <p class="ad-tasting-base">基酒配方：{{ currentDrink().base }}</p>
            <p class="ad-tasting-desc">{{ currentDrink().desc }}</p>

            <div class="ad-meters">
              <div class="ad-meter-row">
                <span>烟熏木桶 OAK</span>
                <div class="ad-meter-track"><div class="ad-meter-fill" :style="{ width: currentDrink().notes.oak + '%' }"></div></div>
              </div>
              <div class="ad-meter-row">
                <span>烟熏层次 SMOKE</span>
                <div class="ad-meter-track"><div class="ad-meter-fill" :style="{ width: currentDrink().notes.smoke + '%' }"></div></div>
              </div>
              <div class="ad-meter-row">
                <span>柑橘清冽 CITRUS</span>
                <div class="ad-meter-track"><div class="ad-meter-fill" :style="{ width: currentDrink().notes.citrus + '%' }"></div></div>
              </div>
              <div class="ad-meter-row">
                <span>醇甜尾韵 SWEET</span>
                <div class="ad-meter-track"><div class="ad-meter-fill" :style="{ width: currentDrink().notes.sweet + '%' }"></div></div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="ad-champagne-list">
          <div v-for="c in champagnes" :key="c.name" class="ad-champ-row">
            <div>
              <h3 class="ad-champ-zh">{{ c.zh }}</h3>
              <p class="ad-champ-en">{{ c.name }}</p>
              <p class="ad-champ-note">{{ c.note }}</p>
            </div>
            <div class="ad-champ-price">{{ c.price }}</div>
          </div>
        </div>
      </section>

      <!-- Live Jazz Schedule -->
      <section id="jazz" class="ad-section">
        <div class="ad-jazz-panel">
          <div class="ad-jazz-left">
            <span class="ad-eyebrow">THIS WEEKEND · 现场演出</span>
            <h2 class="ad-sec-title">午夜四重奏</h2>
            <p class="ad-jazz-copy">
              每周四至周日晚间 20:30 起，于黑丝绒主厅呈献原声爵士黑胶与现场即兴三重奏。着装建议：鸡尾酒礼服或复古正装。
            </p>
          </div>
          <div class="ad-jazz-right">
            <div class="ad-event-row">
              <span class="ad-event-date">DEC 18 · THU</span>
              <span>Lin Quartet — 蓝调唱片致敬夜</span>
              <span class="ad-event-time">21:00</span>
            </div>
            <div class="ad-event-row">
              <span class="ad-event-date">DEC 19 · FRI</span>
              <span>Claire Moreau Trio — 巴黎香颂爵士</span>
              <span class="ad-event-time">21:30</span>
            </div>
            <div class="ad-event-row">
              <span class="ad-event-date">DEC 20 · SAT</span>
              <span>The Gatsby Brass — 跨年摇摆大乐队</span>
              <span class="ad-event-time">22:00</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="ad-footer">
        <span>LE SOLEIL NOIR · SHANGHAI BUND VAULT B2</span>
        <span>TUE — SUN · 19:00 TO 02:30</span>
      </footer>
    </div>

    <!-- Reservation Modal -->
    <div v-if="reservationOpen" class="ad-modal-bg" @click.self="reservationOpen = false">
      <div class="ad-modal">
        <button class="ad-modal-close" @click="reservationOpen = false">✕</button>
        <span class="ad-eyebrow">PRIVATE CONCIERGE</span>
        <h3 class="ad-modal-title">预订私密卡座</h3>

        <div v-if="reservedDone" class="ad-done-box">
          <p>尊贵的 {{ guestName }}，您的席位已预留成功。</p>
          <p class="ad-muted-gold">{{ guestDate }} · {{ guestSlot }}</p>
          <button class="ad-gold-btn" @click="reservationOpen = false">确认关闭</button>
        </div>

        <form v-else class="ad-form" @submit.prevent="submitReservation">
          <label class="ad-label">
            您的称呼
            <input v-model="guestName" required placeholder="例如：陈先生 / Ms. Lin" class="ad-input" />
          </label>
          <label class="ad-label">
            预约日期
            <input v-model="guestDate" type="date" class="ad-input" />
          </label>
          <label class="ad-label">
            场次时段
            <select v-model="guestSlot" class="ad-input">
              <option>20:00 · 主吧台黄金席位</option>
              <option>21:00 · 爵士四重奏现场</option>
              <option>22:30 · 深夜威士忌品鉴</option>
            </select>
          </label>
          <button type="submit" class="ad-gold-btn ad-full">提交预约请求</button>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ad-root {
  min-height: 100vh;
  background:
    radial-gradient(circle at 50% 0%, rgba(212, 175, 55, 0.14), transparent 52%),
    linear-gradient(180deg, #0b0b0d 0%, #111015 55%, #08080a 100%);
  color: #f3e9d2;
  font-family: 'Bodoni Moda', 'Noto Serif SC', serif;
  padding: 28px 24px 104px;
}

.ad-frame {
  position: relative;
  max-width: 1180px;
  margin: 0 auto;
  border: 1px solid rgba(212, 175, 55, 0.45);
  padding: 28px 42px 36px;
  background: rgba(12, 12, 15, 0.72);
}

.ad-corner {
  position: absolute;
  width: 18px;
  height: 18px;
  border-color: #d4af37;
  border-style: solid;
}

.ad-tl { top: -5px; left: -5px; border-width: 2px 0 0 2px; }
.ad-tr { top: -5px; right: -5px; border-width: 2px 2px 0 0; }
.ad-bl { bottom: -5px; left: -5px; border-width: 0 0 2px 2px; }
.ad-br { bottom: -5px; right: -5px; border-width: 0 2px 2px 0; }

.ad-nav {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  padding-bottom: 24px;
  border-bottom: 1px solid rgba(212, 175, 55, 0.28);
}

.ad-nav-links {
  display: flex;
  gap: 28px;
  font-family: 'Cinzel', serif;
  font-size: 12px;
  letter-spacing: 0.2em;
}

.ad-nav-links a {
  text-decoration: none;
  color: #d9cca8;
  transition: color 0.2s;
}

.ad-nav-links a:hover {
  color: #d4af37;
}

.ad-emblem {
  width: 92px;
  height: auto;
  display: block;
}

.ad-nav-right {
  display: flex;
  justify-content: flex-end;
}

.ad-reserve-btn {
  background: transparent;
  color: #d4af37;
  border: 1px solid #d4af37;
  padding: 10px 20px;
  font-family: 'Cinzel', serif;
  font-size: 11.5px;
  letter-spacing: 0.18em;
  transition: background 0.25s, color 0.25s;
}

.ad-reserve-btn:hover {
  background: #d4af37;
  color: #0b0b0d;
}

.ad-hero {
  position: relative;
  text-align: center;
  padding: 58px 16px 64px;
  overflow: hidden;
}

.ad-sunburst {
  position: absolute;
  inset: 0;
  display: flex;
  justify-content: center;
  pointer-events: none;
}

.ad-sunburst-svg {
  width: 600px;
  max-width: 100%;
  height: auto;
}

.ad-eyebrow {
  position: relative;
  font-family: 'Cinzel', serif;
  font-size: 11.5px;
  letter-spacing: 0.34em;
  color: #d4af37;
  margin: 0 0 14px;
}

.ad-title {
  position: relative;
  margin: 0;
  font-family: 'Cinzel', 'Poiret One', serif;
  font-size: clamp(44px, 6.8vw, 86px);
  font-weight: 600;
  letter-spacing: 0.18em;
  background: linear-gradient(180deg, #fff6d9 0%, #d4af37 52%, #9a771f 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.ad-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin: 18px auto 22px;
  max-width: 340px;
  color: #d4af37;
}

.ad-divider span {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, #d4af37, transparent);
}

.ad-subtitle {
  position: relative;
  max-width: 600px;
  margin: 0 auto 32px;
  font-size: 16px;
  line-height: 1.85;
  color: #cfc3a6;
}

.ad-hero-cta {
  position: relative;
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
}

.ad-gold-btn,
.ad-outline-btn {
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 13px 28px;
  font-family: 'Cinzel', 'Noto Serif SC', serif;
  font-size: 13px;
  letter-spacing: 0.16em;
  transition: all 0.25s;
}

.ad-gold-btn {
  background: linear-gradient(135deg, #ebd07c 0%, #c69c2b 100%);
  color: #0b0b0d;
  border: 1px solid #ebd07c;
  font-weight: 700;
}

.ad-gold-btn:hover {
  filter: brightness(1.08);
  transform: translateY(-1px);
}

.ad-outline-btn {
  background: rgba(212, 175, 55, 0.06);
  color: #f3e9d2;
  border: 1px solid rgba(212, 175, 55, 0.55);
}

.ad-outline-btn:hover {
  border-color: #d4af37;
  color: #d4af37;
}

.ad-section {
  padding: 48px 0;
  border-top: 1px solid rgba(212, 175, 55, 0.22);
}

.ad-sec-header {
  text-align: center;
  margin-bottom: 34px;
}

.ad-sec-title {
  margin: 0 0 20px;
  font-family: 'Cinzel', 'Noto Serif SC', serif;
  font-size: 32px;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: #f8eed7;
}

.ad-switcher {
  display: inline-flex;
  border: 1px solid rgba(212, 175, 55, 0.4);
}

.ad-sw-btn {
  background: transparent;
  color: #b7aa8c;
  border: none;
  padding: 10px 22px;
  font-family: 'Cinzel', 'Noto Serif SC', serif;
  font-size: 12px;
  letter-spacing: 0.14em;
}

.ad-sw-btn.active {
  background: #d4af37;
  color: #0b0b0d;
  font-weight: 700;
}

.ad-cellar-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.15fr;
  gap: 32px;
  align-items: start;
}

.ad-drink-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ad-drink-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  text-align: left;
  padding: 18px 22px;
  background: #141318;
  border: 1px solid rgba(212, 175, 55, 0.22);
  color: #f3e9d2;
  transition: all 0.22s;
}

.ad-drink-item.active,
.ad-drink-item:hover {
  border-color: #d4af37;
  background: linear-gradient(90deg, rgba(212, 175, 55, 0.14), rgba(20, 19, 24, 0.9));
}

.ad-drink-zh {
  font-size: 19px;
  font-weight: 600;
}

.ad-drink-en {
  font-family: 'Poiret One', sans-serif;
  font-size: 12px;
  letter-spacing: 0.22em;
  color: #c7a95a;
  margin-top: 3px;
}

.ad-drink-price {
  font-family: 'Cinzel', serif;
  color: #d4af37;
  font-size: 16px;
}

.ad-tasting-card {
  padding: 30px;
  background: linear-gradient(160deg, #17151b 0%, #0e0d11 100%);
  border: 1px solid rgba(212, 175, 55, 0.45);
  box-shadow: inset 0 0 0 6px #0e0d11, inset 0 0 0 7px rgba(212, 175, 55, 0.2);
}

.ad-tasting-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}

.ad-badge {
  display: inline-block;
  padding: 3px 10px;
  background: rgba(23, 72, 59, 0.65);
  border: 1px solid rgba(212, 175, 55, 0.45);
  font-family: 'Cinzel', serif;
  font-size: 11px;
  letter-spacing: 0.15em;
  color: #ebd07c;
}

.ad-tasting-title {
  margin: 10px 0 4px;
  font-size: 28px;
}

.ad-tasting-en {
  margin: 0;
  font-family: 'Poiret One', sans-serif;
  letter-spacing: 0.24em;
  color: #bfa35c;
  font-size: 13px;
}

.ad-tasting-price {
  font-family: 'Cinzel', serif;
  font-size: 24px;
  color: #d4af37;
}

.ad-tasting-base {
  color: #ebd07c;
  font-size: 14px;
  margin: 12px 0;
}

.ad-tasting-desc {
  color: #cfc3a6;
  line-height: 1.8;
  margin: 0 0 24px;
}

.ad-meters {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ad-meter-row {
  display: grid;
  grid-template-columns: 140px 1fr;
  align-items: center;
  gap: 14px;
  font-family: 'Cinzel', 'Noto Serif SC', serif;
  font-size: 12px;
  color: #d6c8a8;
}

.ad-meter-track {
  height: 5px;
  background: rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

.ad-meter-fill {
  height: 100%;
  background: linear-gradient(90deg, #9a771f, #f1d88a);
  transition: width 0.4s ease;
}

.ad-champagne-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.ad-champ-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 22px 26px;
  border: 1px solid rgba(212, 175, 55, 0.28);
  background: #131217;
}

.ad-champ-zh {
  margin: 0 0 4px;
  font-size: 20px;
}

.ad-champ-en {
  margin: 0 0 6px;
  font-family: 'Cinzel', serif;
  font-size: 12px;
  letter-spacing: 0.18em;
  color: #d4af37;
}

.ad-champ-note {
  margin: 0;
  color: #b7aa8c;
  font-size: 14px;
}

.ad-champ-price {
  font-family: 'Cinzel', serif;
  font-size: 18px;
  color: #ebd07c;
}

.ad-jazz-panel {
  display: grid;
  grid-template-columns: 0.9fr 1.2fr;
  gap: 36px;
  padding: 34px;
  background: #131217;
  border: 1px solid rgba(212, 175, 55, 0.35);
}

.ad-jazz-copy {
  color: #c7bba0;
  line-height: 1.8;
}

.ad-event-row {
  display: grid;
  grid-template-columns: 140px 1fr 70px;
  gap: 12px;
  padding: 16px 0;
  border-bottom: 1px solid rgba(212, 175, 55, 0.18);
  align-items: center;
}

.ad-event-row:last-child {
  border-bottom: none;
}

.ad-event-date {
  font-family: 'Cinzel', serif;
  font-size: 12px;
  color: #d4af37;
  letter-spacing: 0.12em;
}

.ad-event-time {
  font-family: 'Cinzel', serif;
  text-align: right;
  color: #ebd07c;
}

.ad-footer {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  padding-top: 26px;
  border-top: 1px solid rgba(212, 175, 55, 0.25);
  font-family: 'Cinzel', serif;
  font-size: 11.5px;
  letter-spacing: 0.2em;
  color: #9e9175;
}

.ad-modal-bg {
  position: fixed;
  inset: 0;
  z-index: 40;
  background: rgba(5, 5, 7, 0.78);
  backdrop-filter: blur(5px);
  display: grid;
  place-items: center;
  padding: 20px;
}

.ad-modal {
  position: relative;
  width: min(460px, 100%);
  background: #121116;
  border: 1px solid #d4af37;
  padding: 36px 32px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.7);
}

.ad-modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  background: none;
  border: 1px solid rgba(212, 175, 55, 0.35);
  color: #d4af37;
  width: 32px;
  height: 32px;
}

.ad-modal-title {
  margin: 0 0 22px;
  font-family: 'Cinzel', 'Noto Serif SC', serif;
  font-size: 26px;
}

.ad-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.ad-label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 13px;
  color: #d6c8a8;
}

.ad-input {
  background: #0a0a0d;
  border: 1px solid rgba(212, 175, 55, 0.38);
  padding: 11px 14px;
  color: #f3e9d2;
  font-size: 14px;
}

.ad-full {
  width: 100%;
  margin-top: 8px;
}

.ad-done-box {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ad-muted-gold {
  color: #c7a95a;
}

@media (max-width: 860px) {
  .ad-frame { padding: 22px 20px; }
  .ad-nav { grid-template-columns: 1fr; gap: 14px; justify-items: center; }
  .ad-cellar-grid,
  .ad-jazz-panel { grid-template-columns: 1fr; }
  .ad-event-row { grid-template-columns: 1fr; gap: 4px; }
  .ad-event-time { text-align: left; }
}
</style>
