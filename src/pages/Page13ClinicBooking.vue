<script setup>
import { ref, computed } from 'vue'

const search = ref('')
const activeDept = ref('全部科室')
const doctors = [
  { id: 1, name: '沈明玉', title: '主任医师', dept: '心血管内科', rating: 4.9, years: 22, tags: ['高血压', '冠心病', '心律失常'], slots: ['09:00', '09:30', '10:30', '14:00'] },
  { id: 2, name: '林知夏', title: '副主任医师', dept: '呼吸与危重症医学科', rating: 4.8, years: 15, tags: ['哮喘', '慢阻肺', '肺部结节'], slots: ['08:30', '10:00', '11:00', '15:30'] },
  { id: 3, name: '顾承安', title: '主任医师', dept: '消化内科', rating: 4.9, years: 25, tags: ['胃肠镜', '肝病', '胰腺'], slots: ['09:30', '10:30', '14:30'] },
  { id: 4, name: '苏婉宁', title: '主治医师', dept: '皮肤科', rating: 4.7, years: 9, tags: ['湿疹', '痤疮', '过敏性皮炎'], slots: ['10:00', '11:30', '16:00'] },
  { id: 5, name: '陈砚舟', title: '副主任医师', dept: '骨科', rating: 4.8, years: 17, tags: ['运动损伤', '关节置换', '脊柱'], slots: ['08:00', '09:00', '14:00', '15:00'] },
  { id: 6, name: '何静姝', title: '主任医师', dept: '妇产科', rating: 4.9, years: 20, tags: ['围产保健', '妇科肿瘤', '内分泌'], slots: ['09:00', '10:00', '13:30'] },
]
const departments = ['全部科室', ...new Set(doctors.map((d) => d.dept))]

const filteredDoctors = computed(() => {
  if (activeDept.value === '全部科室') return doctors
  return doctors.filter((d) => d.dept === activeDept.value)
})

const bookingOpen = ref(false)
const selectedDoctor = ref(null)
const selectedSlot = ref('')
const patientName = ref('')
const patientPhone = ref('')
const booked = ref(false)

const openBooking = (doc) => {
  selectedDoctor.value = doc
  selectedSlot.value = doc.slots[0]
  booked.value = false
  bookingOpen.value = true
}

const confirmBooking = () => {
  if (!patientName.value.trim() || !patientPhone.value.trim()) return
  booked.value = true
}
</script>

<template>
  <div class="cb-root">
    <header class="cb-header">
      <div class="cb-logo">
        <span class="cb-cross">✚</span>
        <div>
          <strong>仁济云诊</strong>
          <span>Renji Cloud Clinic</span>
        </div>
      </div>
      <nav class="cb-nav">
        <a href="#depts">科室导航</a>
        <a href="#doctors">预约挂号</a>
        <a href="#guide">就诊指南</a>
      </nav>
      <div class="cb-emergency">
        <span class="cb-dot"></span>
        24h 急诊热线 <strong>021-1234-9999</strong>
      </div>
    </header>

    <main class="cb-wrap">
      <!-- Hero -->
      <section class="cb-hero">
        <div class="cb-hero-copy">
          <span class="cb-eyebrow">SMART APPOINTMENT · 智慧预约</span>
          <h1>在家就能挂上<br />三甲医院的专家号</h1>
          <p class="cb-sub">覆盖 32 个临床科室、200+ 出诊专家，实时号源、在线建档、诊前提醒，让就医更从容。</p>
          <div class="cb-search">
            <input v-model="search" type="text" placeholder="搜索科室、症状或专家姓名…" class="cb-search-input" />
            <button class="cb-search-btn">搜 索</button>
          </div>
          <div class="cb-quick-tags">
            <button v-for="t in ['发热咳嗽', '体检报告解读', '皮肤过敏', '颈肩腰痛']" :key="t" class="cb-quick-tag" @click="search = t">
              {{ t }}
            </button>
          </div>
        </div>
        <div class="cb-hero-stats">
          <div class="cb-stat"><strong>200+</strong><span>出诊专家</span></div>
          <div class="cb-stat"><strong>32</strong><span>临床科室</span></div>
          <div class="cb-stat"><strong>98.2%</strong><span>预约满意度</span></div>
        </div>
      </section>

      <!-- Departments -->
      <section id="depts" class="cb-section">
        <div class="cb-sec-head">
          <h2>科室导航</h2>
          <span>点击科室筛选出诊专家</span>
        </div>
        <div class="cb-dept-grid">
          <button
            v-for="dept in departments"
            :key="dept"
            :class="['cb-dept', { active: activeDept === dept }]"
            @click="activeDept = dept"
          >
            <span class="cb-dept-icon">{{ dept === '全部科室' ? '✚' : '◈' }}</span>
            {{ dept }}
          </button>
        </div>
      </section>

      <!-- Doctors -->
      <section id="doctors" class="cb-section">
        <div class="cb-sec-head">
          <h2>出诊专家 · {{ activeDept }}</h2>
          <span>共 {{ filteredDoctors.length }} 位</span>
        </div>
        <div class="cb-doctor-grid">
          <article v-for="doc in filteredDoctors" :key="doc.id" class="cb-doctor-card">
            <div class="cb-doc-top">
              <div class="cb-avatar">{{ doc.name[0] }}</div>
              <div class="cb-doc-info">
                <h3>{{ doc.name }} <em>{{ doc.title }}</em></h3>
                <p class="cb-doc-dept">{{ doc.dept }} · 从业 {{ doc.years }} 年</p>
                <p class="cb-doc-rating">★ {{ doc.rating }} 患者评分</p>
              </div>
            </div>
            <div class="cb-doc-tags">
              <span v-for="t in doc.tags" :key="t" class="cb-tag">{{ t }}</span>
            </div>
            <div class="cb-slots">
              <span class="cb-slots-label">今日号源</span>
              <button
                v-for="slot in doc.slots"
                :key="slot"
                class="cb-slot"
                @click="openBooking(doc)"
              >
                {{ slot }}
              </button>
            </div>
            <button class="cb-book-btn" @click="openBooking(doc)">预约挂号</button>
          </article>
        </div>
      </section>

      <!-- Guide -->
      <section id="guide" class="cb-guide">
        <div class="cb-guide-step"><b>01</b><span>在线建档 / 绑定就诊人</span></div>
        <div class="cb-guide-step"><b>02</b><span>选择科室与专家号源</span></div>
        <div class="cb-guide-step"><b>03</b><span>支付挂号费并接收提醒</span></div>
        <div class="cb-guide-step"><b>04</b><span>按时到院 / 线上问诊</span></div>
      </section>
    </main>

    <!-- Booking Modal -->
    <div v-if="bookingOpen" class="cb-modal-bg" @click.self="bookingOpen = false">
      <div class="cb-modal">
        <button class="cb-modal-x" @click="bookingOpen = false">✕</button>
        <template v-if="!booked">
          <h3>预约挂号 · {{ selectedDoctor?.name }}</h3>
          <p class="cb-modal-sub">{{ selectedDoctor?.dept }} · {{ selectedDoctor?.title }}</p>
          <label class="cb-field">选择时段
            <div class="cb-slot-group">
              <button
                v-for="slot in selectedDoctor?.slots"
                :key="slot"
                :class="['cb-slot-opt', { active: selectedSlot === slot }]"
                @click="selectedSlot = slot"
              >{{ slot }}</button>
            </div>
          </label>
          <label class="cb-field">就诊人姓名
            <input v-model="patientName" class="cb-input" placeholder="请输入真实姓名" />
          </label>
          <label class="cb-field">联系电话
            <input v-model="patientPhone" class="cb-input" placeholder="用于接收就诊提醒" />
          </label>
          <button class="cb-confirm" @click="confirmBooking">确认预约 {{ selectedSlot }}</button>
        </template>
        <div v-else class="cb-success">
          <span class="cb-success-icon">✓</span>
          <h3>预约成功</h3>
          <p>{{ patientName }} · {{ selectedDoctor?.name }} · {{ selectedSlot }}</p>
          <p class="cb-muted">就诊当日请携带身份证提前 15 分钟到院取号。</p>
          <button class="cb-confirm" @click="bookingOpen = false">完成</button>
        </div>
      </div>
    </div>

    <footer class="cb-footer">仁济云诊 · 互联网医院预约挂号平台 · 本页面为前端演示，数据为模拟</footer>
  </div>
</template>

<style scoped>
.cb-root {
  min-height: 100vh;
  background: #f3faf8;
  color: #0f3d36;
  font-family: 'Sora', 'Noto Sans SC', sans-serif;
  padding-bottom: 96px;
}
.cb-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1180px; margin: 0 auto; padding: 22px 28px;
  border-bottom: 1px solid rgba(14,159,138,0.18); flex-wrap: wrap; gap: 14px;
}
.cb-logo { display: flex; align-items: center; gap: 12px; }
.cb-cross {
  width: 40px; height: 40px; border-radius: 12px; background: #0e9f8a; color: #fff;
  display: grid; place-items: center; font-size: 20px; font-weight: 700;
}
.cb-logo strong { display: block; font-size: 18px; }
.cb-logo span { font-size: 12px; color: #5c8a80; }
.cb-nav { display: flex; gap: 26px; }
.cb-nav a { text-decoration: none; color: #357065; font-size: 14px; }
.cb-nav a:hover { color: #0e9f8a; }
.cb-emergency {
  display: flex; align-items: center; gap: 8px; font-size: 13px;
  background: #fff; border: 1px solid rgba(14,159,138,0.25); padding: 8px 14px; border-radius: 999px;
}
.cb-emergency strong { color: #0e9f8a; }
.cb-dot { width: 8px; height: 8px; border-radius: 50%; background: #22c55e; }

.cb-wrap { max-width: 1180px; margin: 0 auto; padding: 0 28px; }
.cb-hero { display: grid; grid-template-columns: 1.4fr 0.7fr; gap: 36px; padding: 48px 0 40px; align-items: center; }
.cb-eyebrow { font-size: 12px; letter-spacing: 0.14em; color: #0e9f8a; font-weight: 600; }
.cb-hero h1 { margin: 12px 0 14px; font-size: clamp(30px, 4vw, 46px); line-height: 1.2; }
.cb-sub { color: #4c7a70; line-height: 1.8; max-width: 520px; margin: 0 0 22px; }
.cb-search { display: flex; max-width: 480px; border-radius: 14px; overflow: hidden; border: 1.5px solid #0e9f8a; }
.cb-search-input { flex: 1; border: none; outline: none; padding: 13px 16px; font-size: 14px; background: #fff; }
.cb-search-btn { background: #0e9f8a; color: #fff; border: none; padding: 0 24px; font-weight: 600; }
.cb-quick-tags { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 14px; }
.cb-quick-tag { background: #fff; border: 1px solid rgba(14,159,138,0.3); color: #357065; padding: 6px 12px; border-radius: 999px; font-size: 12.5px; }
.cb-quick-tag:hover { background: #0e9f8a; color: #fff; }
.cb-hero-stats { display: flex; flex-direction: column; gap: 14px; }
.cb-stat { background: #fff; border-radius: 16px; padding: 16px 20px; border: 1px solid rgba(14,159,138,0.15); }
.cb-stat strong { font-size: 26px; color: #0e9f8a; display: block; }
.cb-stat span { font-size: 13px; color: #5c8a80; }

.cb-section { padding: 34px 0; }
.cb-sec-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 18px; flex-wrap: wrap; gap: 8px; }
.cb-sec-head h2 { margin: 0; font-size: 24px; }
.cb-sec-head span { color: #5c8a80; font-size: 13px; }
.cb-dept-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }
.cb-dept {
  display: flex; align-items: center; gap: 10px; background: #fff; border: 1.5px solid transparent;
  padding: 14px 16px; border-radius: 14px; font-size: 14px; color: #0f3d36; text-align: left;
}
.cb-dept:hover { border-color: #0e9f8a; }
.cb-dept.active { background: #0e9f8a; color: #fff; }
.cb-dept-icon { font-size: 16px; }

.cb-doctor-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
.cb-doctor-card { background: #fff; border-radius: 18px; padding: 20px; border: 1px solid rgba(14,159,138,0.12); display: flex; flex-direction: column; }
.cb-doc-top { display: flex; gap: 14px; margin-bottom: 14px; }
.cb-avatar { width: 52px; height: 52px; border-radius: 50%; background: linear-gradient(135deg,#0e9f8a,#5eead4); color: #fff; display: grid; place-items: center; font-size: 22px; font-weight: 700; flex-shrink: 0; }
.cb-doc-info h3 { margin: 0 0 4px; font-size: 17px; }
.cb-doc-info em { font-style: normal; font-size: 12px; color: #0e9f8a; background: rgba(14,159,138,0.1); padding: 2px 8px; border-radius: 999px; margin-left: 6px; }
.cb-doc-dept { margin: 0 0 4px; font-size: 13px; color: #5c8a80; }
.cb-doc-rating { margin: 0; font-size: 12.5px; color: #d97706; }
.cb-doc-tags { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; }
.cb-tag { background: #f0faf7; color: #0e9f8a; font-size: 12px; padding: 4px 10px; border-radius: 999px; }
.cb-slots { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 16px; }
.cb-slots-label { font-size: 12px; color: #5c8a80; }
.cb-slot { background: #f0faf7; border: 1px solid rgba(14,159,138,0.3); color: #0f3d36; padding: 6px 12px; border-radius: 8px; font-size: 12.5px; }
.cb-slot:hover { background: #0e9f8a; color: #fff; }
.cb-book-btn { margin-top: auto; background: #0e9f8a; color: #fff; border: none; padding: 12px; border-radius: 12px; font-weight: 600; font-size: 14px; }
.cb-book-btn:hover { background: #0b8672; }

.cb-guide { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; padding: 30px 0; }
.cb-guide-step { background: #fff; border-radius: 14px; padding: 18px; border: 1px solid rgba(14,159,138,0.12); }
.cb-guide-step b { color: #0e9f8a; font-size: 20px; display: block; margin-bottom: 8px; }
.cb-guide-step span { font-size: 13.5px; }

.cb-modal-bg { position: fixed; inset: 0; background: rgba(15,61,54,0.5); display: grid; place-items: center; z-index: 50; padding: 20px; }
.cb-modal { background: #fff; border-radius: 20px; padding: 28px; width: min(440px, 100%); position: relative; }
.cb-modal-x { position: absolute; top: 14px; right: 14px; background: none; border: none; font-size: 16px; color: #5c8a80; }
.cb-modal h3 { margin: 0 0 4px; font-size: 20px; }
.cb-modal-sub { margin: 0 0 18px; color: #5c8a80; font-size: 13px; }
.cb-field { display: block; font-size: 13px; color: #357065; margin-bottom: 14px; }
.cb-input { width: 100%; margin-top: 6px; border: 1.5px solid rgba(14,159,138,0.3); border-radius: 10px; padding: 10px 12px; font-size: 14px; outline: none; }
.cb-input:focus { border-color: #0e9f8a; }
.cb-slot-group { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
.cb-slot-opt { background: #f0faf7; border: 1px solid transparent; padding: 8px 14px; border-radius: 8px; font-size: 13px; }
.cb-slot-opt.active { background: #0e9f8a; color: #fff; }
.cb-confirm { width: 100%; background: #0e9f8a; color: #fff; border: none; padding: 13px; border-radius: 12px; font-weight: 600; margin-top: 6px; }
.cb-success { text-align: center; }
.cb-success-icon { width: 56px; height: 56px; border-radius: 50%; background: #22c55e; color: #fff; display: grid; place-items: center; font-size: 26px; margin: 0 auto 14px; }
.cb-success p { margin: 6px 0; }
.cb-muted { color: #5c8a80; font-size: 13px; }

.cb-footer { text-align: center; padding: 24px; color: #5c8a80; font-size: 12.5px; border-top: 1px solid rgba(14,159,138,0.15); margin-top: 20px; }

@media (max-width: 900px) {
  .cb-hero, .cb-dept-grid, .cb-doctor-grid, .cb-guide { grid-template-columns: 1fr 1fr; }
  .cb-nav { display: none; }
}
@media (max-width: 560px) {
  .cb-hero, .cb-dept-grid, .cb-doctor-grid, .cb-guide { grid-template-columns: 1fr; }
}
</style>
