<script setup>
import { ref, computed } from 'vue'

// ---- Drug interaction checker ----
const drugs = [
  '华法林', '阿司匹林', '布洛芬', '阿托伐他汀', '二甲双胍',
  '阿莫西林', '奥美拉唑', '氯吡格雷', '西地那非', '对乙酰氨基酚',
  '氯雷他定', '硝酸甘油',
]

// pair key = sorted join; level: 安全 / 谨慎 / 禁忌
const interactions = {
  '华法林|阿司匹林': { level: '禁忌', note: '两者均影响凝血/血小板功能，合用显著增加消化道出血风险，应避免合用。' },
  '布洛芬|华法林': { level: '禁忌', note: 'NSAIDs 抑制血小板并损伤胃黏膜，与华法林合用可诱发严重出血。' },
  '阿司匹林|氯吡格雷': { level: '谨慎', note: '双联抗血小板治疗出血风险升高，须由医生评估获益与风险后短期使用。' },
  '奥美拉唑|氯吡格雷': { level: '禁忌', note: '奥美拉唑抑制 CYP2C19，降低氯吡格雷活化，削弱抗血小板作用。' },
  '阿托伐他汀|西地那非': { level: '谨慎', note: '可能增强降压作用并诱发头痛、面部潮红，合用需监测血压。' },
  '阿司匹林|布洛芬': { level: '谨慎', note: '布洛芬可能竞争性占据 COX-1 位点，削弱阿司匹林的心脏保护作用。' },
  '对乙酰氨基酚|华法林': { level: '谨慎', note: '长期较大剂量对乙酰氨基酚可增强华法林抗凝作用，需监测 INR。' },
  '阿莫西林|对乙酰氨基酚': { level: '安全', note: '无已知临床显著相互作用，可按医嘱正常合用。' },
  '氯雷他定|对乙酰氨基酚': { level: '安全', note: '无已知显著相互作用，可按医嘱合用。' },
  '二甲双胍|阿莫西林': { level: '安全', note: '无已知显著相互作用，可按医嘱合用。' },
}

const drugA = ref('')
const drugB = ref('')
const result = ref(null)
const searched = ref(false)

const pairKey = (a, b) => [a, b].sort().join('|')

const check = () => {
  searched.value = true
  if (!drugA.value || !drugB.value || drugA.value === drugB.value) {
    result.value = null
    return
  }
  const key = pairKey(drugA.value, drugB.value)
  result.value = interactions[key] || {
    level: '谨慎',
    note: '数据库中暂无该组合的明确记录。任何联合用药前，请咨询医师或药师。',
  }
}

const reset = () => {
  drugA.value = ''
  drugB.value = ''
  result.value = null
  searched.value = false
}

const levelMeta = {
  安全: { cls: 'rx-safe', label: '✓ 可合用' },
  谨慎: { cls: 'rx-caution', label: '⚠ 需谨慎' },
  禁忌: { cls: 'rx-danger', label: '✕ 禁忌合用' },
}

// ---- Medication reminders ----
const reminders = ref([
  { id: 1, name: '阿托伐他汀', dose: '20mg', time: '每晚睡前', on: true },
  { id: 2, name: '二甲双胍', dose: '500mg', time: '随早餐、晚餐', on: true },
  { id: 3, name: '氨氯地平', dose: '5mg', time: '每晨 8:00', on: false },
  { id: 4, name: '阿司匹林', dose: '100mg', time: '每晚睡前', on: true },
])
const toggleReminder = (id) => {
  const r = reminders.value.find((x) => x.id === id)
  if (r) r.on = !r.on
}

// ---- FAQ ----
const faqs = [
  { q: '漏服了一次降压药，需要补服吗？', a: '若接近下次服药时间，则跳过漏服剂量，切勿双倍补服。具体请遵循药品说明书或药师指导。' },
  { q: '感冒时可以自行服用抗生素吗？', a: '不建议。多数感冒由病毒引起，抗生素无效且滥用会导致耐药。请在医生指导下使用。' },
  { q: '服药期间可以饮酒吗？', a: '多数药物与酒精合用会增加肝损伤或中枢抑制风险，服用头孢类等药物期间严禁饮酒。' },
  { q: '保健品可以和处方药一起吃吗？', a: '部分保健品（如圣约翰草、高剂量鱼油）会与处方药相互作用，开始服用前应咨询医师或药师。' },
]
const openFaq = ref(null)
const toggleFaq = (i) => {
  openFaq.value = openFaq.value === i ? null : i
}
</script>

<template>
  <div class="rx-root">
    <header class="rx-header">
      <div class="rx-brand">
        <span class="rx-mark">℞</span>
        <div>
          <strong>RxSafe 用药安全手册</strong>
          <span>Pharmacy Safety Guide</span>
        </div>
      </div>
      <nav class="rx-nav">
        <a href="#checker">相互作用查询</a>
        <a href="#reminders">用药提醒</a>
        <a href="#faq">常见问题</a>
      </nav>
    </header>

    <main class="rx-wrap">
      <!-- Intro -->
      <section class="rx-intro">
        <span class="rx-eyebrow">PHARMACY SAFETY · 安全用药</span>
        <h1>每一次联合用药，<br />都值得被认真对待。</h1>
        <p class="rx-lead">输入正在服用的药物，即刻查询潜在相互作用；管理日常用药提醒；解答常见用药疑问。让安全成为习惯。</p>
      </section>

      <!-- Interaction checker -->
      <section id="checker" class="rx-checker">
        <div class="rx-sec-head">
          <h2>药物相互作用查询</h2>
          <span>选择两种药物进行核查</span>
        </div>
        <div class="rx-checker-box">
          <div class="rx-selectors">
            <label class="rx-field">药物 A
              <select v-model="drugA" class="rx-select">
                <option value="" disabled>请选择药物…</option>
                <option v-for="d in drugs" :key="'a'+d" :value="d" :disabled="d === drugB">{{ d }}</option>
              </select>
            </label>
            <span class="rx-plus">+</span>
            <label class="rx-field">药物 B
              <select v-model="drugB" class="rx-select">
                <option value="" disabled>请选择药物…</option>
                <option v-for="d in drugs" :key="'b'+d" :value="d" :disabled="d === drugA">{{ d }}</option>
              </select>
            </label>
          </div>
          <div class="rx-actions">
            <button class="rx-check-btn" @click="check">开始核查</button>
            <button v-if="searched" class="rx-reset-btn" @click="reset">重置</button>
          </div>

          <div v-if="result" class="rx-result" :class="levelMeta[result.level].cls">
            <div class="rx-result-head">
              <span class="rx-result-label">{{ levelMeta[result.level].label }}</span>
              <span class="rx-result-pair">{{ drugA }} + {{ drugB }}</span>
            </div>
            <p class="rx-result-note">{{ result.note }}</p>
          </div>
          <p v-else-if="searched" class="rx-empty">请选择两种不同的药物后再查询。</p>
        </div>
      </section>

      <!-- Reminders -->
      <section id="reminders" class="rx-reminders">
        <div class="rx-sec-head">
          <h2>我的用药提醒</h2>
          <span>{{ reminders.filter((r) => r.on).length }} 项已启用</span>
        </div>
        <div class="rx-reminder-list">
          <div v-for="r in reminders" :key="r.id" class="rx-reminder" :class="{ off: !r.on }">
            <div class="rx-reminder-info">
              <strong>{{ r.name }}</strong>
              <span>{{ r.dose }} · {{ r.time }}</span>
            </div>
            <button class="rx-toggle" :class="{ on: r.on }" @click="toggleReminder(r.id)">
              <span class="rx-toggle-knob"></span>
            </button>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="rx-faq">
        <div class="rx-sec-head">
          <h2>常见用药疑问</h2>
          <span>点击展开答案</span>
        </div>
        <div class="rx-faq-list">
          <div v-for="(f, i) in faqs" :key="i" class="rx-faq-item" :class="{ open: openFaq === i }">
            <button class="rx-faq-q" @click="toggleFaq(i)">
              <span>{{ f.q }}</span>
              <em>{{ openFaq === i ? '−' : '+' }}</em>
            </button>
            <p v-if="openFaq === i" class="rx-faq-a">{{ f.a }}</p>
          </div>
        </div>
      </section>
    </main>

    <footer class="rx-footer">RxSafe · 用药安全科普演示 · 不构成医疗建议，具体用药请遵医嘱</footer>
  </div>
</template>

<style scoped>
.rx-root {
  min-height: 100vh;
  background: #faf6ee;
  color: #2c2416;
  font-family: 'Source Serif 4', 'Noto Serif SC', serif;
  padding-bottom: 96px;
}
.rx-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 980px; margin: 0 auto; padding: 26px 28px;
  border-bottom: 2px solid rgba(62,124,89,0.25); flex-wrap: wrap; gap: 14px;
}
.rx-brand { display: flex; align-items: center; gap: 12px; }
.rx-mark {
  width: 42px; height: 42px; border-radius: 50%; background: #3e7c59; color: #faf6ee;
  display: grid; place-items: center; font-size: 22px; font-weight: 700;
}
.rx-brand strong { display: block; font-size: 18px; }
.rx-brand span { font-size: 12px; color: #8a7c62; letter-spacing: 0.05em; }
.rx-nav { display: flex; gap: 24px; }
.rx-nav a { text-decoration: none; color: #5c6b52; font-size: 14.5px; }
.rx-nav a:hover { color: #3e7c59; }

.rx-wrap { max-width: 980px; margin: 0 auto; padding: 0 28px; }
.rx-intro { padding: 52px 0 40px; text-align: center; }
.rx-eyebrow { font-size: 12px; letter-spacing: 0.18em; color: #3e7c59; font-weight: 600; }
.rx-intro h1 { margin: 16px 0 16px; font-size: clamp(30px, 4.4vw, 46px); line-height: 1.25; }
.rx-lead { max-width: 560px; margin: 0 auto; color: #6b5f48; line-height: 1.9; font-size: 15.5px; }

.rx-sec-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 18px; flex-wrap: wrap; gap: 8px; }
.rx-sec-head h2 { margin: 0; font-size: 24px; }
.rx-sec-head span { color: #8a7c62; font-size: 13px; }

.rx-checker, .rx-reminders, .rx-faq { padding: 34px 0; }
.rx-checker-box {
  background: #fffdf8; border: 1.5px solid rgba(62,124,89,0.25); border-radius: 18px; padding: 26px;
}
.rx-selectors { display: flex; align-items: flex-end; gap: 16px; flex-wrap: wrap; }
.rx-field { flex: 1; min-width: 200px; font-size: 13.5px; color: #5c6b52; }
.rx-select {
  width: 100%; margin-top: 8px; padding: 12px 14px; font-size: 15px; font-family: inherit;
  border: 1.5px solid rgba(62,124,89,0.3); border-radius: 12px; background: #fff; color: #2c2416; outline: none;
}
.rx-select:focus { border-color: #3e7c59; }
.rx-plus { font-size: 24px; color: #3e7c59; padding-bottom: 12px; }
.rx-actions { display: flex; gap: 12px; margin-top: 20px; }
.rx-check-btn { background: #3e7c59; color: #fff; border: none; padding: 12px 28px; border-radius: 12px; font-size: 15px; font-weight: 600; font-family: inherit; }
.rx-check-btn:hover { background: #33684a; }
.rx-reset-btn { background: transparent; border: 1.5px solid rgba(62,124,89,0.4); color: #3e7c59; padding: 12px 20px; border-radius: 12px; font-size: 15px; font-family: inherit; }

.rx-result { margin-top: 22px; border-radius: 14px; padding: 20px; border-left: 5px solid; }
.rx-result-head { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; }
.rx-result-label { font-size: 18px; font-weight: 700; }
.rx-result-pair { font-size: 14px; color: #6b5f48; }
.rx-result-note { margin: 0; line-height: 1.8; font-size: 14.5px; color: #4a3f2c; }
.rx-safe { background: #eef6f0; border-color: #3e7c59; }
.rx-safe .rx-result-label { color: #3e7c59; }
.rx-caution { background: #fbf3e4; border-color: #d99a2b; }
.rx-caution .rx-result-label { color: #b57d17; }
.rx-danger { background: #fbeaea; border-color: #c0392b; }
.rx-danger .rx-result-label { color: #c0392b; }
.rx-empty { margin-top: 18px; color: #8a7c62; font-size: 14px; }

.rx-reminder-list { display: flex; flex-direction: column; gap: 12px; }
.rx-reminder {
  display: flex; justify-content: space-between; align-items: center;
  background: #fffdf8; border: 1.5px solid rgba(62,124,89,0.2); border-radius: 14px; padding: 16px 20px;
}
.rx-reminder.off { opacity: 0.55; }
.rx-reminder-info strong { display: block; font-size: 16px; margin-bottom: 3px; }
.rx-reminder-info span { font-size: 13px; color: #8a7c62; }
.rx-toggle {
  width: 52px; height: 28px; border-radius: 999px; background: #d8cfbc; border: none; position: relative; transition: background 0.2s;
}
.rx-toggle.on { background: #3e7c59; }
.rx-toggle-knob {
  position: absolute; top: 3px; left: 3px; width: 22px; height: 22px; border-radius: 50%; background: #fff; transition: left 0.2s;
}
.rx-toggle.on .rx-toggle-knob { left: 27px; }

.rx-faq-list { display: flex; flex-direction: column; gap: 10px; }
.rx-faq-item { background: #fffdf8; border: 1.5px solid rgba(62,124,89,0.2); border-radius: 14px; overflow: hidden; }
.rx-faq-q {
  width: 100%; display: flex; justify-content: space-between; align-items: center; gap: 12px;
  background: none; border: none; padding: 16px 20px; font-size: 15.5px; font-family: inherit; color: #2c2416; text-align: left; cursor: pointer;
}
.rx-faq-q em { font-style: normal; font-size: 20px; color: #3e7c59; flex-shrink: 0; }
.rx-faq-a { margin: 0; padding: 0 20px 18px; line-height: 1.85; font-size: 14.5px; color: #5c5240; }

.rx-footer { text-align: center; padding: 24px; color: #8a7c62; font-size: 13px; border-top: 2px solid rgba(62,124,89,0.2); margin-top: 20px; }

@media (max-width: 720px) {
  .rx-nav { display: none; }
  .rx-selectors { flex-direction: column; align-items: stretch; }
  .rx-plus { display: none; }
}
</style>
