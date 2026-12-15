<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// ---- Animated DNA double helix ----
const phase = ref(0)
const HELIX_POINTS = 42
const spacing = 13
const amplitude = 44
const cx = 90
const helixHeight = HELIX_POINTS * spacing

const strandPath = (offset) => {
  let d = ''
  for (let i = 0; i < HELIX_POINTS; i++) {
    const y = i * spacing
    const x = cx + amplitude * Math.sin(phase.value + i * 0.45 + offset)
    d += (i === 0 ? 'M' : 'L') + x.toFixed(1) + ',' + y.toFixed(1) + ' '
  }
  return d
}
const strandA = computed(() => strandPath(0))
const strandB = computed(() => strandPath(Math.PI))
const rungs = computed(() => {
  const arr = []
  for (let i = 0; i < HELIX_POINTS; i += 2) {
    const y = i * spacing
    const ax = cx + amplitude * Math.sin(phase.value + i * 0.45)
    const bx = cx + amplitude * Math.sin(phase.value + i * 0.45 + Math.PI)
    const depth = Math.cos(phase.value + i * 0.45)
    arr.push({ y, ax, bx, depth })
  }
  return arr
})

let helixTimer = null
onMounted(() => {
  helixTimer = setInterval(() => {
    phase.value += 0.14
  }, 60)
})
onBeforeUnmount(() => clearInterval(helixTimer))

// ---- Variant browser ----
const variants = [
  { id: 'v1', gene: 'BRCA1', change: 'c.5266dupC', protein: 'p.Gln1756Profs*74', path: '致病', zygosity: '杂合', af: '0.0002', desc: '著名的阿什肯纳齐犹太 founder 突变，显著增加遗传性乳腺癌/卵巢癌风险。' },
  { id: 'v2', gene: 'TP53', change: 'c.743G>A', protein: 'p.Arg248Ser', path: '致病', zygosity: '杂合', af: '0.00001', desc: '热点错义突变，破坏 DNA 结合域，常见于多种恶性肿瘤。' },
  { id: 'v3', gene: 'EGFR', change: 'c.2573T>G', protein: 'p.Leu858Arg', path: '致病', zygosity: '杂合', af: '0.0003', desc: 'L858R 经典激活突变，预测非小细胞肺癌 EGFR-TKI 靶向药敏感。' },
  { id: 'v4', gene: 'MTHFR', change: 'c.677C>T', protein: 'p.Ala222Val', path: '意义未明', zygosity: '纯合', af: '0.28', desc: '常见多态性，对叶酸代谢影响存在争议，临床解释需谨慎。' },
  { id: 'v5', gene: 'CFTR', change: 'c.1521_1523delCTT', protein: 'p.Phe508del', path: '致病', zygosity: '纯合', af: '0.007', desc: '囊性纤维化最常见致病突变，纯合可导致经典 CF 表型。' },
  { id: 'v6', gene: 'APOE', change: 'c.526C>T', protein: 'p.Arg176Cys', path: '意义未明', zygosity: '杂合', af: '0.14', desc: '定义 ApoE ε4 等位基因，与晚发性阿尔茨海默病风险相关（易感因素）。' },
  { id: 'v7', gene: 'GJB2', change: 'c.35delG', protein: 'p.Val6fs*1', path: '致病', zygosity: '杂合', af: '0.015', desc: '常见非综合征型遗传性耳聋突变，需结合听力学评估。' },
  { id: 'v8', gene: 'LDLR', change: 'c.1291A>G', protein: 'p.Ile431Val', path: '良性', zygosity: '杂合', af: '0.22', desc: '常见多态性，未观察到对血脂或心血管事件的显著影响。' },
]

const geneQuery = ref('')
const pathFilter = ref('全部')
const selected = ref(variants[0])

const filteredVariants = computed(() => {
  return variants.filter((v) => {
    const matchGene = !geneQuery.value || v.gene.toLowerCase().includes(geneQuery.value.toLowerCase()) || v.change.toLowerCase().includes(geneQuery.value.toLowerCase())
    const matchPath = pathFilter.value === '全部' || v.path === pathFilter.value
    return matchGene && matchPath
  })
})

const pathClass = { 致病: 'hl-path', 良性: 'hl-benign', 意义未明: 'hl-vus' }

// ---- Sequencing KPIs ----
const kpis = [
  { label: '平均覆盖度', value: '42.6×', bar: 88, note: '目标 ≥30×' },
  { label: 'Q30 比例', value: '91.3%', bar: 91, note: '目标 ≥85%' },
  { label: '平均读长', value: '151 bp', bar: 76, note: 'PE150' },
  { label: '比对率', value: '98.7%', bar: 98, note: '目标 ≥95%' },
]
</script>

<template>
  <div class="hl-root">
    <header class="hl-header">
      <div class="hl-brand">
        <span class="hl-logo">⬡</span>
        <div>
          <strong>HelixLab</strong>
          <span>基因组学实验室控制台</span>
        </div>
      </div>
      <div class="hl-run">
        <span class="hl-run-dot"></span>
        RUN #A2517 · 全外显子组测序 · 分析中
      </div>
    </header>

    <main class="hl-main">
      <!-- Helix + KPIs -->
      <section class="hl-top">
        <div class="hl-helix-card">
          <svg :viewBox="`0 0 180 ${helixHeight}`" class="hl-helix-svg" preserveAspectRatio="xMidYMid meet">
            <g>
              <line
                v-for="(r, i) in rungs"
                :key="'r' + i"
                :x1="r.ax" :y1="r.y" :x2="r.bx" :y2="r.y"
                stroke="#4ade80"
                :stroke-opacity="0.15 + Math.abs(r.depth) * 0.4"
                stroke-width="2"
              />
            </g>
            <path :d="strandB" fill="none" stroke="#22d3ee" stroke-width="3" stroke-linecap="round" opacity="0.85" />
            <path :d="strandA" fill="none" stroke="#4ade80" stroke-width="3" stroke-linecap="round" />
          </svg>
          <div class="hl-helix-label">DNA DOUBLE HELIX · 实时渲染</div>
        </div>

        <div class="hl-kpi-card">
          <div class="hl-card-title">测序质量指标 QC METRICS</div>
          <div v-for="k in kpis" :key="k.label" class="hl-kpi">
            <div class="hl-kpi-head">
              <span>{{ k.label }}</span>
              <strong>{{ k.value }}</strong>
            </div>
            <div class="hl-kpi-bar"><span :style="{ width: k.bar + '%' }"></span></div>
            <span class="hl-kpi-note">{{ k.note }}</span>
          </div>
        </div>
      </section>

      <!-- Variant browser -->
      <section class="hl-browser">
        <div class="hl-browser-head">
          <div>
            <div class="hl-card-title">变异浏览器 VARIANT BROWSER</div>
            <p class="hl-browser-sub">共检出 {{ variants.length }} 个变异 · 当前显示 {{ filteredVariants.length }} 个</p>
          </div>
          <div class="hl-browser-controls">
            <input v-model="geneQuery" class="hl-search" placeholder="搜索基因 / 变异位点…" />
            <div class="hl-path-filters">
              <button
                v-for="f in ['全部', '致病', '良性', '意义未明']"
                :key="f"
                :class="['hl-path-btn', { active: pathFilter === f }]"
                @click="pathFilter = f"
              >{{ f }}</button>
            </div>
          </div>
        </div>

        <div class="hl-browser-body">
          <div class="hl-variant-list">
            <button
              v-for="v in filteredVariants"
              :key="v.id"
              :class="['hl-variant', { active: selected && selected.id === v.id }]"
              @click="selected = v"
            >
              <div class="hl-variant-top">
                <span class="hl-gene">{{ v.gene }}</span>
                <span :class="['hl-path-badge', pathClass[v.path]]">{{ v.path }}</span>
              </div>
              <span class="hl-change">{{ v.change }}</span>
            </button>
            <div v-if="filteredVariants.length === 0" class="hl-noresult">未找到匹配的变异。</div>
          </div>

          <div v-if="selected" class="hl-detail">
            <div class="hl-detail-head">
              <div>
                <span class="hl-detail-gene">{{ selected.gene }}</span>
                <span class="hl-detail-change">{{ selected.change }}</span>
              </div>
              <span :class="['hl-path-badge', 'hl-lg', pathClass[selected.path]]">{{ selected.path }}</span>
            </div>
            <div class="hl-detail-grid">
              <div class="hl-detail-field"><span>蛋白改变</span><strong>{{ selected.protein }}</strong></div>
              <div class="hl-detail-field"><span>合子型</span><strong>{{ selected.zygosity }}</strong></div>
              <div class="hl-detail-field"><span>群体频率 (gnomAD)</span><strong>{{ selected.af }}</strong></div>
              <div class="hl-detail-field"><span>临床意义</span><strong :class="pathClass[selected.path]">{{ selected.path }}</strong></div>
            </div>
            <div class="hl-detail-desc">
              <span>注释解读</span>
              <p>{{ selected.desc }}</p>
            </div>
            <div class="hl-detail-actions">
              <button class="hl-action">加入报告</button>
              <button class="hl-action ghost">查阅文献</button>
            </div>
          </div>
          <div v-else class="hl-detail-empty">从左侧选择一个变异查看详情。</div>
        </div>
      </section>
    </main>

    <footer class="hl-footer">HelixLab · 基因组学分析演示 · 变异解读仅供研究参考，不构成临床诊断依据</footer>
  </div>
</template>

<style scoped>
.hl-root {
  min-height: 100vh;
  background: #070d0b;
  color: #d7f5e3;
  font-family: 'Rajdhani', 'Noto Sans SC', sans-serif;
  padding-bottom: 96px;
}
.hl-header {
  display: flex; justify-content: space-between; align-items: center;
  max-width: 1200px; margin: 0 auto; padding: 20px 28px;
  border-bottom: 1px solid rgba(74,222,128,0.2); flex-wrap: wrap; gap: 14px;
}
.hl-brand { display: flex; align-items: center; gap: 12px; }
.hl-logo {
  width: 40px; height: 40px; border-radius: 10px; background: rgba(74,222,128,0.12);
  border: 1px solid #4ade80; color: #4ade80; display: grid; place-items: center; font-size: 20px;
}
.hl-brand strong { display: block; font-size: 19px; letter-spacing: 0.06em; }
.hl-brand span { font-size: 12px; color: #6fae8c; }
.hl-run { display: flex; align-items: center; gap: 8px; font-size: 13px; color: #6fae8c; }
.hl-run-dot { width: 8px; height: 8px; border-radius: 50%; background: #4ade80; animation: hlblink 1.4s infinite; }
@keyframes hlblink { 50% { opacity: 0.3; } }

.hl-main { max-width: 1200px; margin: 0 auto; padding: 24px 28px; }
.hl-top { display: grid; grid-template-columns: 0.9fr 1.4fr; gap: 20px; margin-bottom: 20px; }
.hl-helix-card, .hl-kpi-card, .hl-browser {
  background: #0c1512; border: 1px solid rgba(74,222,128,0.18); border-radius: 16px; padding: 20px;
}
.hl-helix-card { display: flex; flex-direction: column; align-items: center; }
.hl-helix-svg { width: 100%; max-width: 200px; height: 420px; }
.hl-helix-label { font-size: 11px; letter-spacing: 0.14em; color: #6fae8c; margin-top: 10px; }

.hl-card-title { font-size: 12px; letter-spacing: 0.14em; color: #6fae8c; margin-bottom: 16px; }
.hl-kpi { margin-bottom: 16px; }
.hl-kpi-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 6px; }
.hl-kpi-head span { font-size: 14px; color: #a9d8bf; }
.hl-kpi-head strong { font-size: 20px; color: #4ade80; }
.hl-kpi-bar { height: 6px; background: rgba(74,222,128,0.12); border-radius: 999px; overflow: hidden; }
.hl-kpi-bar span { display: block; height: 100%; background: linear-gradient(90deg, #22d3ee, #4ade80); border-radius: 999px; }
.hl-kpi-note { font-size: 11px; color: #5c9578; }

.hl-browser-head { display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 16px; margin-bottom: 18px; }
.hl-browser-sub { margin: 6px 0 0; font-size: 13px; color: #6fae8c; }
.hl-browser-controls { display: flex; flex-direction: column; gap: 10px; align-items: flex-end; }
.hl-search {
  background: rgba(74,222,128,0.06); border: 1px solid rgba(74,222,128,0.3); border-radius: 10px;
  padding: 9px 14px; color: #d7f5e3; font-family: inherit; font-size: 14px; outline: none; min-width: 240px;
}
.hl-search:focus { border-color: #4ade80; }
.hl-path-filters { display: flex; gap: 6px; flex-wrap: wrap; }
.hl-path-btn {
  background: transparent; border: 1px solid rgba(74,222,128,0.3); color: #8fc7a9;
  padding: 5px 12px; border-radius: 8px; font-size: 12.5px; font-family: inherit;
}
.hl-path-btn.active { background: #4ade80; color: #06120c; font-weight: 700; }

.hl-browser-body { display: grid; grid-template-columns: 0.9fr 1.3fr; gap: 18px; }
.hl-variant-list { display: flex; flex-direction: column; gap: 8px; max-height: 420px; overflow-y: auto; }
.hl-variant {
  background: rgba(74,222,128,0.04); border: 1px solid rgba(74,222,128,0.15); border-radius: 12px;
  padding: 12px 14px; text-align: left; font-family: inherit;
}
.hl-variant:hover { border-color: rgba(74,222,128,0.5); }
.hl-variant.active { background: rgba(74,222,128,0.14); border-color: #4ade80; }
.hl-variant-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
.hl-gene { font-size: 16px; font-weight: 700; color: #eafff3; }
.hl-change { font-size: 12.5px; color: #6fae8c; }
.hl-noresult { color: #6fae8c; font-size: 13px; padding: 12px; }

.hl-path-badge { font-size: 11.5px; padding: 3px 10px; border-radius: 999px; font-weight: 600; }
.hl-lg { font-size: 13px; padding: 5px 14px; }
.hl-path { background: rgba(248,113,113,0.16); color: #f87171; }
.hl-benign { background: rgba(74,222,128,0.16); color: #4ade80; }
.hl-vus { background: rgba(251,191,36,0.16); color: #fbbf24; }

.hl-detail { background: rgba(74,222,128,0.04); border: 1px solid rgba(74,222,128,0.18); border-radius: 14px; padding: 20px; }
.hl-detail-head { display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 10px; margin-bottom: 18px; }
.hl-detail-gene { font-size: 24px; font-weight: 700; color: #eafff3; margin-right: 10px; }
.hl-detail-change { font-size: 15px; color: #6fae8c; }
.hl-detail-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 18px; }
.hl-detail-field { background: rgba(0,0,0,0.25); border-radius: 10px; padding: 12px 14px; }
.hl-detail-field span { display: block; font-size: 11.5px; color: #6fae8c; margin-bottom: 5px; }
.hl-detail-field strong { font-size: 15px; color: #d7f5e3; }
.hl-detail-desc { margin-bottom: 18px; }
.hl-detail-desc span { font-size: 11.5px; color: #6fae8c; letter-spacing: 0.1em; }
.hl-detail-desc p { margin: 8px 0 0; font-size: 14.5px; line-height: 1.75; color: #c4ecd6; font-family: 'Noto Sans SC', sans-serif; }
.hl-detail-actions { display: flex; gap: 10px; }
.hl-action { background: #4ade80; color: #06120c; border: none; padding: 10px 20px; border-radius: 10px; font-size: 14px; font-weight: 700; font-family: inherit; }
.hl-action.ghost { background: transparent; border: 1px solid rgba(74,222,128,0.4); color: #4ade80; }
.hl-detail-empty { display: grid; place-items: center; color: #6fae8c; font-size: 14px; min-height: 200px; }

.hl-footer { text-align: center; padding: 24px; color: #5c9578; font-size: 12.5px; border-top: 1px solid rgba(74,222,128,0.15); margin-top: 20px; font-family: 'Noto Sans SC', sans-serif; }

@media (max-width: 900px) {
  .hl-top, .hl-browser-body { grid-template-columns: 1fr; }
  .hl-browser-controls { align-items: stretch; }
  .hl-search { min-width: 0; }
}
</style>
