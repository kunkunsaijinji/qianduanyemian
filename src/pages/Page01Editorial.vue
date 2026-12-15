<script setup>
import { ref, computed } from 'vue'

const activeCategory = ref('全部')
const categories = ['全部', '建筑空间', '版式工艺', '视觉档案']

const activeArticle = ref(null)
const fontSize = ref(17)
const subscribed = ref(false)
const emailInput = ref('')
const subscribeMsg = ref('')

const articles = [
  {
    id: 1,
    issue: 'NO. 48',
    category: '建筑空间',
    title: '混凝土的呼吸：粗野主义建筑在热带季风中的光影重构',
    enTitle: 'The Breathing of Raw Concrete',
    author: '林砚秋',
    readTime: '8 MIN READ',
    date: '2026.12.12',
    excerpt: '当柯布西耶的遮阳板遇上南洋湿润季风，未经粉饰的清水混凝土不再是冰冷的工业纪念碑，而成为记录雨痕、苔藓与时间包浆的活体皮肤。',
    lead: '在正午炽烈的阳光下，四米深的混凝土挑檐切出一道近乎刀锋的阴影。空气里带着海风的咸味，光斑缓慢移动，把整面墙变成一只巨大的日晷。',
    paragraphs: [
      '过去半个世纪里，人们习惯将粗野主义与东欧的灰冷冬雾绑定在一起。但在低纬度季风带，新一代建筑师正在重新定义这种材料的温度：通过掺入火山灰与本地贝壳骨料，混凝土墙面呈现出微妙的暖灰孔洞，在雨季吸湿、旱季释水。',
      '我们在槟城、台南与冲绳走访了七座近五年落成的私人美术馆与住宅。它们共同的特征是放弃了全封闭玻璃幕墙，转而采用穿孔花格砖、风道中庭与悬挑楼梯，让建筑在无空调状态下依然保持穿堂微风。',
      '真正的现代性从不是对抗气候，而是学会与阳光、湿度和时间达成和解。'
    ],
    pullQuote: '“好的建筑不是把自然关在门外，而是替风与光线修筑一条可供停留的走廊。”'
  },
  {
    id: 2,
    issue: 'NO. 47',
    category: '版式工艺',
    title: '铅字余温：为什么数字时代仍有独立出版社迷恋活字凸版印刷',
    enTitle: 'Warmth of Movable Lead Type',
    author: '沈墨白',
    readTime: '6 MIN READ',
    date: '2026.12.04',
    excerpt: '在海德堡风车印刷机沉闷而节律的咔嗒声中，铅字压入棉纸纤维所留下的物理凹痕，构成了一种屏幕像素永远无法模拟的触觉记忆。',
    lead: '指尖拂过 350gsm 纯棉纸面，闭着眼睛也能摸出每一个标题字母边缘微小的压痕——印刷匠人称它为“吻痕（Bite）”。',
    paragraphs: [
      '在一切排版都可以用毫秒级算法自动对齐的时代，手动拣字、锁版、调墨与试压显得近乎奢侈。然而过去三年，东京、苏黎世与上海的独立艺术书展上，凸版印刷书刊的收藏比例反而翻了一番。',
      '限制往往催生最清醒的设计决策。当你书架上只有三种字号的铅字与两种专色油墨时，留白、比例与网格秩序便自然浮出水面。',
      '纸张不是内容的被动载体，它与油墨共同参与了阅读的节奏。'
    ],
    pullQuote: '“屏幕擅长无限刷新，而纸张擅长让一句话停留三百年。”'
  },
  {
    id: 3,
    issue: 'NO. 46',
    category: '视觉档案',
    title: '铁轨上的现代主义：1960 年代欧洲铁路导视系统几何考',
    enTitle: 'Modernism on Steel Rails',
    author: '周叙白',
    readTime: '11 MIN READ',
    date: '2026.11.26',
    excerpt: '从苏黎世中央车站到米兰中央站台，无衬线体与标准化箭头如何在时速 160 公里的视野里，建立起跨越语言障碍的秩序美学。',
    lead: '在旅客步履匆忙的站台穹顶下，没有人会停下来“欣赏”一块指示牌——这恰恰是导视设计最伟大的胜利。',
    paragraphs: [
      '1964 年，瑞士与意大利的铁路视觉委员会联合发布了一套划时代的网格规范：所有箭头角度统一为 45 度，站名字高与视距保持 1:200 比例，色彩仅保留高对比度黑、白与警示朱红。',
      '这套系统深刻影响了后来全球的机场、地铁乃至早期图形用户界面。我们翻拍了档案室中保存完好的丝印铝板原稿，仍能清晰看见当年手工制图员用针管笔留下的墨线。',
      '清晰的视觉系统本质上是一种公共善意。'
    ],
    pullQuote: '“当一座陌生城市的车站让你毫不焦虑地找到出口，那就是设计在悄悄拥抱你。”'
  }
]

const filteredArticles = computed(() => {
  if (activeCategory.value === '全部') return articles
  return articles.filter((a) => a.category === activeCategory.value)
})

const handleSubscribe = () => {
  if (!emailInput.value.includes('@')) {
    subscribeMsg.value = '请输入有效的电子邮箱地址。'
    return
  }
  subscribed.value = true
  subscribeMsg.value = `已登记 ${emailInput.value}，第 49 期纸质刊发行时将第一时间寄送试读本。`
  emailInput.value = ''
}
</script>

<template>
  <div class="ed-root">
    <div class="ed-grain" aria-hidden="true"></div>

    <!-- Top Masthead Bar -->
    <div class="ed-meta-strip">
      <div class="ed-wrap ed-meta-inner">
        <span>VOL. XII · WINTER EDITION 2026</span>
        <span>SHANGHAI / ZÜRICH / KYOTO</span>
        <span class="ed-mono">ISSN 2099-4812 · PRINT &amp; DIGITAL</span>
      </div>
    </div>

    <header class="ed-masthead">
      <div class="ed-wrap">
        <div class="ed-masthead-grid">
          <div class="ed-issue-col">
            <span class="ed-kicker">季刊档案</span>
            <strong class="ed-issue-num">N°48</strong>
          </div>
          <div class="ed-brand-col">
            <h1 class="ed-logo">KINETIC</h1>
            <p class="ed-logo-sub">纸间 · 建筑与视觉文化评论志</p>
          </div>
          <div class="ed-nav-col">
            <nav class="ed-cat-nav" aria-label="栏目筛选">
              <button
                v-for="cat in categories"
                :key="cat"
                :class="['ed-cat-btn', { active: activeCategory === cat }]"
                @click="activeCategory = cat"
              >
                {{ cat }}
              </button>
            </nav>
          </div>
        </div>
      </div>
    </header>

    <main class="ed-wrap ed-main">
      <!-- Lead Hero Editorial Spread -->
      <section class="ed-hero-grid">
        <div class="ed-hero-main">
          <div class="ed-tag-row">
            <span class="ed-vermilion-dot"></span>
            <span class="ed-kicker">COVER ESSAY · 封面长文</span>
            <span class="ed-mono ed-muted">ISSUE 48 / ARCHITECTURE</span>
          </div>
          <h2 class="ed-hero-headline">
            混凝土的呼吸：<br />
            粗野主义在热带季风中的<em>光影重构</em>
          </h2>
          <p class="ed-hero-deck">
            当未加粉饰的清水混凝土遇上低纬度季风、穿孔花格砖与四米深挑檐，建筑从冷峻的纪念碑转化为记录雨痕与时间的活体皮肤。
          </p>
          <div class="ed-hero-actions">
            <button class="ed-btn-primary" @click="activeArticle = articles[0]">
              展开全文阅读 <span>→</span>
            </button>
            <span class="ed-mono ed-muted">文 / 林砚秋 · 约 3,400 字</span>
          </div>
        </div>

        <aside class="ed-hero-figure">
          <div class="ed-architectural-plate">
            <svg viewBox="0 0 360 360" class="ed-plate-svg" aria-hidden="true">
              <defs>
                <pattern id="ed-hatch" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
                  <line x1="0" y1="0" x2="0" y2="8" stroke="#141210" stroke-width="0.7" stroke-opacity="0.22" />
                </pattern>
              </defs>
              <rect width="360" height="360" fill="#EBE5D9" />
              <line x1="0" y1="260" x2="360" y2="260" stroke="#141210" stroke-width="1.2" />
              <polygon points="48,260 48,96 220,58 220,260" fill="#141210" />
              <polygon points="154,126 220,96 220,260 154,260" fill="url(#ed-hatch)" />
              <polygon points="220,260 220,118 326,158 326,260" fill="#D9381E" fill-opacity="0.88" />
              <rect x="86" y="136" width="38" height="124" fill="#F4F0E8" />
              <rect x="252" y="176" width="26" height="84" fill="#141210" />
              <circle cx="290" cy="84" r="24" fill="#D9381E" />
              <line x1="48" y1="96" x2="326" y2="96" stroke="#141210" stroke-width="0.6" stroke-dasharray="4 4" />
              <line x1="220" y1="24" x2="220" y2="328" stroke="#141210" stroke-width="0.6" stroke-dasharray="3 3" />
            </svg>
            <div class="ed-plate-caption">
              <span>FIG. 01 — 热带混凝土光影剖面研究</span>
              <span class="ed-mono">SCALE 1:100</span>
            </div>
          </div>
        </aside>
      </section>

      <!-- Double Hairline Divider -->
      <div class="ed-double-rule"></div>

      <!-- Feature Essays Grid -->
      <section class="ed-section">
        <div class="ed-section-head">
          <h3 class="ed-section-title">本期精选目录 <span class="ed-italic">Selected Index</span></h3>
          <span class="ed-mono ed-muted">共 {{ filteredArticles.length }} 篇归档文章</span>
        </div>

        <div class="ed-articles-grid">
          <article
            v-for="(item, idx) in filteredArticles"
            :key="item.id"
            class="ed-card"
            @click="activeArticle = item"
          >
            <div class="ed-card-meta">
              <span class="ed-mono ed-vermilion">{{ item.issue }} / {{ item.category }}</span>
              <span class="ed-mono ed-muted">{{ item.readTime }}</span>
            </div>
            <div class="ed-card-index">0{{ idx + 1 }}</div>
            <h4 class="ed-card-title">{{ item.title }}</h4>
            <p class="ed-card-en">{{ item.enTitle }}</p>
            <p class="ed-card-excerpt">{{ item.excerpt }}</p>
            <div class="ed-card-foot">
              <span>作者：{{ item.author }}</span>
              <span class="ed-read-link">阅读全文 ↗</span>
            </div>
          </article>
        </div>
      </section>

      <!-- Editorial Pull Quote Band -->
      <section class="ed-quote-band">
        <div class="ed-quote-mark">“</div>
        <blockquote class="ed-quote-text">
          真正的克制并非匮乏，而是把每一毫米的留白、每一种字重和每一道光线，都安排在无法被轻易删减的位置上。
        </blockquote>
        <div class="ed-quote-credit ed-mono">— 摘自《KINETIC》年度设计宣言 · 2026</div>
      </section>

      <!-- Print Subscription Footer -->
      <footer class="ed-footer">
        <div class="ed-sub-grid">
          <div>
            <span class="ed-kicker">PRINT SUBSCRIPTION · 纸质订阅</span>
            <h3 class="ed-sub-title">每季度一期，寄送至你的书桌。</h3>
            <p class="ed-muted">
              采用 120gsm 轻涂瑞典书纸与裸脊锁线装订，可 180° 平摊阅读。订阅通讯即可获取新刊目录与线下展讯。
            </p>
          </div>
          <form class="ed-sub-form" @submit.prevent="handleSubscribe">
            <div class="ed-input-row">
              <input
                v-model="emailInput"
                type="email"
                placeholder="输入您的邮箱，例如 reader@kinetic.press"
                class="ed-input"
              />
              <button type="submit" class="ed-btn-primary">
                {{ subscribed ? '已订阅 ✓' : '登记订阅' }}
              </button>
            </div>
            <p v-if="subscribeMsg" class="ed-sub-msg">{{ subscribeMsg }}</p>
          </form>
        </div>
        <div class="ed-colophon ed-mono">
          <span>© 2026 KINETIC PRESS · ALL RIGHTS RESERVED</span>
          <span>SET IN INSTRUMENT SERIF &amp; IBM PLEX MONO</span>
        </div>
      </footer>
    </main>

    <!-- Article Reading Drawer -->
    <div v-if="activeArticle" class="ed-modal-backdrop" @click.self="activeArticle = null">
      <div class="ed-reader">
        <div class="ed-reader-bar">
          <span class="ed-mono">{{ activeArticle.issue }} · {{ activeArticle.category }}</span>
          <div class="ed-reader-tools">
            <button class="ed-tool-btn" @click="fontSize = Math.max(14, fontSize - 1)">A-</button>
            <button class="ed-tool-btn" @click="fontSize = Math.min(22, fontSize + 1)">A+</button>
            <button class="ed-tool-btn ed-close-btn" @click="activeArticle = null">关闭 ✕</button>
          </div>
        </div>
        <div class="ed-reader-body" :style="{ fontSize: fontSize + 'px' }">
          <p class="ed-kicker ed-vermilion">{{ activeArticle.enTitle }}</p>
          <h2 class="ed-reader-title">{{ activeArticle.title }}</h2>
          <p class="ed-mono ed-muted ed-reader-byline">
            撰文 / {{ activeArticle.author }} · 发表于 {{ activeArticle.date }} · {{ activeArticle.readTime }}
          </p>
          <p class="ed-reader-lead">{{ activeArticle.lead }}</p>
          <p v-for="(p, i) in activeArticle.paragraphs.slice(0, 1)" :key="i" class="ed-reader-p">{{ p }}</p>
          <blockquote class="ed-reader-quote">{{ activeArticle.pullQuote }}</blockquote>
          <p v-for="(p, i) in activeArticle.paragraphs.slice(1)" :key="'b' + i" class="ed-reader-p">{{ p }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ed-root {
  position: relative;
  min-height: 100vh;
  background-color: #f4f0e8;
  color: #141210;
  font-family: 'Noto Serif SC', Georgia, serif;
  line-height: 1.7;
  padding-bottom: 96px;
}

.ed-grain {
  pointer-events: none;
  position: fixed;
  inset: 0;
  opacity: 0.045;
  z-index: 1;
  background-image: radial-gradient(#141210 0.7px, transparent 0.7px);
  background-size: 14px 14px;
}

.ed-wrap {
  position: relative;
  z-index: 2;
  max-width: 1220px;
  margin: 0 auto;
  padding: 0 32px;
}

.ed-mono {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 11.5px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.ed-muted {
  color: #6e6a61;
}

.ed-vermilion {
  color: #d9381e;
}

.ed-italic {
  font-family: 'Instrument Serif', 'Cormorant Garamond', serif;
  font-style: italic;
  font-weight: 400;
  font-size: 1.15em;
}

.ed-meta-strip {
  position: relative;
  z-index: 2;
  border-bottom: 1px solid rgba(20, 18, 16, 0.22);
  font-family: 'IBM Plex Mono', monospace;
  font-size: 11px;
  letter-spacing: 0.1em;
  color: #5c5850;
}

.ed-meta-inner {
  display: flex;
  justify-content: space-between;
  padding-top: 10px;
  padding-bottom: 10px;
  gap: 12px;
  flex-wrap: wrap;
}

.ed-masthead {
  position: relative;
  z-index: 2;
  border-bottom: 2.5px solid #141210;
}

.ed-masthead-grid {
  display: grid;
  grid-template-columns: 180px 1fr 260px;
  align-items: end;
  padding: 28px 0 22px;
  gap: 20px;
}

.ed-issue-col {
  display: flex;
  flex-direction: column;
  border-right: 1px solid rgba(20, 18, 16, 0.2);
  padding-right: 16px;
}

.ed-issue-num {
  font-family: 'Instrument Serif', serif;
  font-size: 46px;
  line-height: 0.95;
  font-weight: 400;
}

.ed-brand-col {
  text-align: center;
}

.ed-logo {
  margin: 0;
  font-family: 'Instrument Serif', 'Cormorant Garamond', serif;
  font-size: clamp(54px, 7vw, 94px);
  font-weight: 400;
  letter-spacing: 0.14em;
  line-height: 0.9;
}

.ed-logo-sub {
  margin: 8px 0 0;
  font-size: 13px;
  letter-spacing: 0.32em;
  color: #555148;
}

.ed-nav-col {
  border-left: 1px solid rgba(20, 18, 16, 0.2);
  padding-left: 18px;
}

.ed-cat-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 14px;
}

.ed-cat-btn {
  background: none;
  border: none;
  padding: 2px 0;
  font-size: 13px;
  color: #5e5a52;
  border-bottom: 1.5px solid transparent;
  transition: color 0.2s, border-color 0.2s;
}

.ed-cat-btn:hover,
.ed-cat-btn.active {
  color: #d9381e;
  border-bottom-color: #d9381e;
}

.ed-kicker {
  font-family: 'IBM Plex Mono', 'Noto Sans SC', sans-serif;
  font-size: 11px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #5d5950;
}

.ed-hero-grid {
  display: grid;
  grid-template-columns: 1.35fr 0.95fr;
  gap: 48px;
  padding: 46px 0 50px;
  align-items: center;
}

.ed-tag-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 18px;
}

.ed-vermilion-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #d9381e;
}

.ed-hero-headline {
  margin: 0 0 22px;
  font-size: clamp(34px, 4.4vw, 58px);
  line-height: 1.18;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.ed-hero-headline em {
  font-family: 'Instrument Serif', 'Noto Serif SC', serif;
  color: #d9381e;
  font-style: italic;
  font-weight: 400;
}

.ed-hero-deck {
  font-size: 17px;
  color: #3f3c36;
  max-width: 560px;
  margin: 0 0 30px;
}

.ed-hero-actions {
  display: flex;
  align-items: center;
  gap: 22px;
  flex-wrap: wrap;
}

.ed-btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: #141210;
  color: #f4f0e8;
  border: 1px solid #141210;
  padding: 13px 26px;
  font-size: 14px;
  letter-spacing: 0.08em;
  transition: background 0.22s ease, transform 0.22s ease;
}

.ed-btn-primary:hover {
  background: #d9381e;
  border-color: #d9381e;
  transform: translateY(-1px);
}

.ed-architectural-plate {
  border: 1px solid rgba(20, 18, 16, 0.35);
  background: #ebe5d9;
  padding: 16px;
}

.ed-plate-svg {
  width: 100%;
  height: auto;
  display: block;
}

.ed-plate-caption {
  display: flex;
  justify-content: space-between;
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid rgba(20, 18, 16, 0.2);
  font-size: 12px;
  color: #4f4b43;
}

.ed-double-rule {
  border-top: 2px solid #141210;
  border-bottom: 1px solid #141210;
  height: 5px;
}

.ed-section {
  padding: 44px 0 36px;
}

.ed-section-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 28px;
  flex-wrap: wrap;
  gap: 12px;
}

.ed-section-title {
  margin: 0;
  font-size: 28px;
  font-weight: 600;
}

.ed-articles-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0;
  border-top: 1px solid rgba(20, 18, 16, 0.35);
  border-bottom: 1px solid rgba(20, 18, 16, 0.35);
}

.ed-card {
  padding: 28px 26px 26px;
  border-right: 1px solid rgba(20, 18, 16, 0.22);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  transition: background 0.25s ease;
}

.ed-card:last-child {
  border-right: none;
}

.ed-card:hover {
  background: #ebe5d9;
}

.ed-card-meta {
  display: flex;
  justify-content: space-between;
  margin-bottom: 18px;
}

.ed-card-index {
  font-family: 'Instrument Serif', serif;
  font-size: 40px;
  line-height: 1;
  color: rgba(20, 18, 16, 0.24);
  margin-bottom: 10px;
}

.ed-card-title {
  margin: 0 0 8px;
  font-size: 20px;
  line-height: 1.4;
  font-weight: 700;
}

.ed-card-en {
  margin: 0 0 14px;
  font-family: 'Instrument Serif', serif;
  font-style: italic;
  font-size: 18px;
  color: #6e6a61;
}

.ed-card-excerpt {
  margin: 0 0 24px;
  font-size: 14.5px;
  color: #3f3c36;
  flex: 1;
}

.ed-card-foot {
  display: flex;
  justify-content: space-between;
  padding-top: 14px;
  border-top: 1px dashed rgba(20, 18, 16, 0.22);
  font-size: 13px;
}

.ed-read-link {
  color: #d9381e;
  font-weight: 600;
}

.ed-quote-band {
  margin: 48px 0;
  padding: 52px 40px;
  background: #141210;
  color: #f4f0e8;
  text-align: center;
  position: relative;
}

.ed-quote-mark {
  font-family: 'Instrument Serif', serif;
  font-size: 72px;
  line-height: 0.5;
  color: #d9381e;
  margin-bottom: 14px;
}

.ed-quote-text {
  margin: 0 auto 18px;
  max-width: 780px;
  font-size: clamp(20px, 2.5vw, 30px);
  line-height: 1.55;
  font-weight: 400;
}

.ed-quote-credit {
  color: #b7b0a4;
}

.ed-footer {
  border-top: 2px solid #141210;
  padding-top: 40px;
}

.ed-sub-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  padding-bottom: 40px;
  border-bottom: 1px solid rgba(20, 18, 16, 0.22);
}

.ed-sub-title {
  margin: 6px 0 10px;
  font-size: 26px;
}

.ed-input-row {
  display: flex;
  gap: 0;
}

.ed-input {
  flex: 1;
  border: 1px solid #141210;
  border-right: none;
  background: #fbf9f4;
  padding: 13px 16px;
  font-size: 14px;
  color: #141210;
  outline: none;
}

.ed-input:focus {
  background: #fff;
}

.ed-sub-msg {
  margin: 12px 0 0;
  font-size: 13.5px;
  color: #d9381e;
}

.ed-colophon {
  display: flex;
  justify-content: space-between;
  padding-top: 20px;
  color: #6e6a61;
  flex-wrap: wrap;
  gap: 10px;
}

/* Reader Drawer */
.ed-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 40;
  background: rgba(20, 18, 16, 0.55);
  backdrop-filter: blur(4px);
  display: flex;
  justify-content: flex-end;
}

.ed-reader {
  width: min(680px, 100%);
  height: 100%;
  background: #f8f5ee;
  border-left: 2px solid #141210;
  overflow-y: auto;
  padding: 24px 36px 64px;
}

.ed-reader-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(20, 18, 16, 0.2);
  margin-bottom: 28px;
}

.ed-reader-tools {
  display: flex;
  gap: 8px;
}

.ed-tool-btn {
  background: transparent;
  border: 1px solid #141210;
  padding: 4px 10px;
  font-size: 12px;
}

.ed-close-btn {
  background: #141210;
  color: #f4f0e8;
}

.ed-reader-title {
  font-size: 30px;
  line-height: 1.3;
  margin: 8px 0 10px;
}

.ed-reader-byline {
  margin-bottom: 24px;
  display: block;
}

.ed-reader-lead {
  font-weight: 600;
  color: #1c1915;
  border-left: 3px solid #d9381e;
  padding-left: 16px;
  margin-bottom: 22px;
}

.ed-reader-p {
  line-height: 1.9;
  margin: 0 0 18px;
  color: #2f2c27;
}

.ed-reader-quote {
  margin: 26px 0;
  padding: 18px 22px;
  background: #ebe5d9;
  font-style: italic;
  font-size: 1.12em;
  color: #141210;
}

@media (max-width: 960px) {
  .ed-masthead-grid,
  .ed-hero-grid,
  .ed-sub-grid {
    grid-template-columns: 1fr;
  }
  .ed-issue-col,
  .ed-nav-col {
    border: none;
    padding: 0;
  }
  .ed-brand-col {
    text-align: left;
  }
  .ed-articles-grid {
    grid-template-columns: 1fr;
  }
  .ed-card {
    border-right: none;
    border-bottom: 1px solid rgba(20, 18, 16, 0.22);
  }
}
</style>
