<script setup>
import { ref, computed, reactive, onMounted } from 'vue'
import profile from './data/profile.json'
import education from './data/education.json'
import experience from './data/experience.json'
import projects from './data/projects.json'
import publications from './data/publications.json'
import skills from './data/skills.json'
import meta from './portfolio/meta.json'

// ── 作品集：文件夹自动扫描（Plan B） ──────────────────────────────
// src/portfolio/<系列>/ 里放图：cover.* 作封面，其余按文件名排序；
// 文字信息在 meta.json 配置，未配置的系列标题默认取文件夹名。
const files = import.meta.glob('./portfolio/*/*.{png,jpg,jpeg,webp,PNG,JPG,JPEG,WEBP}', {
  eager: true, query: '?url', import: 'default'
})

const groups = {}
for (const path in files) {
  const m = path.match(/\/portfolio\/([^/]+)\/([^/]+)$/)
  if (!m) continue
  const [, folder, file] = m
  ;(groups[folder] ||= { folder, cover: null, imgs: [] })
  if (/^cover\./i.test(file)) groups[folder].cover = files[path]
  else groups[folder].imgs.push({ file, url: files[path] })
}

const series = Object.values(groups).map(g => {
  const info = meta[g.folder] || {}
  const stills = g.imgs
    .sort((a, b) => a.file.localeCompare(b.file, undefined, { numeric: true }))
    .map(x => x.url)
  const cover = g.cover || stills[0]
  return {
    t: info.title || g.folder,
    c: info.category || '',
    d: info.description || '',
    link: info.link || '#',
    order: info.order ?? 999,
    cover,
    imgs: [cover, ...stills.filter(u => u !== cover)]
  }
}).sort((a, b) => a.order - b.order)

// 展开成瓦片：摄影作品每张单独成图，其余以封面收拢；随机洗牌
const PHOTO_CAT = '摄影作品'
const tiles = []
series.forEach((s, idx) => {
  if (s.c === PHOTO_CAT) s.imgs.forEach(url => tiles.push({ s, idx, url, photo: true }))
  else tiles.push({ s, idx, url: s.cover, photo: false })
})
for (let i = tiles.length - 1; i > 0; i--) {
  const j = Math.floor(Math.random() * (i + 1))
  ;[tiles[i], tiles[j]] = [tiles[j], tiles[i]]
}

// ── 内容辅助 ──────────────────────────────
const eduReversed = [...education].reverse() // 硕士在前
const boldTitle = (t) => t.replace(/^【([^】]+)】/, '<b>【$1】</b>')
const telHref = 'tel:' + (profile.phone || '').replace(/\s/g, '')
const year = new Date().getFullYear()

// ── 主题 / 导航 / 灯箱 状态 ──────────────────────────────
const isScrolled = ref(false)
const mobileMenuOpen = ref(false)
const themeMode = ref('system') // system → light → dark
const systemDark = ref(false)
const lightbox = reactive({ open: false, idx: 0 })
const masonryRef = ref(null)

const currentTheme = computed(() =>
  themeMode.value === 'system' ? (systemDark.value ? 'dark' : 'light') : themeMode.value)
const themeIcon = computed(() =>
  themeMode.value === 'system'
    ? '/icons/默认模式.svg'
    : (currentTheme.value === 'dark' ? '/icons/深色模式.svg' : '/icons/浅色模式.svg'))
const themeTitle = computed(() =>
  themeMode.value === 'system' ? '跟随系统' : (currentTheme.value === 'dark' ? '深色模式' : '浅色模式'))

const applyTheme = () => document.documentElement.setAttribute('data-theme', currentTheme.value)
const toggleTheme = () => {
  themeMode.value = themeMode.value === 'system' ? 'light' : themeMode.value === 'light' ? 'dark' : 'system'
  applyTheme()
}

const currentSeries = computed(() => series[lightbox.idx] || { imgs: [], t: '', c: '', d: '', link: '#' })
const openLightbox = (idx) => { lightbox.idx = idx; lightbox.open = true; document.body.style.overflow = 'hidden' }
const closeLightbox = () => { lightbox.open = false; document.body.style.overflow = '' }
const go = (id) => { mobileMenuOpen.value = false }

// ── justified 画廊（异步测宽高比 → 按容器宽填行） ──────────────────────────────
let io
function buildJustified(list) {
  const el = masonryRef.value
  if (!el) return
  const gap = el.clientWidth < 900 ? 8 : 12
  const cw = el.clientWidth
  const targetH = cw < 600 ? 150 : cw < 900 ? 200 : 250
  el.innerHTML = ''
  let row = [], arSum = 0
  const flush = (isLast) => {
    let h = (cw - gap * (row.length - 1)) / arSum
    if (isLast) { const wAt = arSum * targetH + gap * (row.length - 1); h = wAt > cw ? h : targetH }
    const rd = document.createElement('div'); rd.className = 'pf-row'
    row.forEach(({ s, idx, url, photo, ar }) => {
      const b = document.createElement('button')
      b.className = 'pf reveal'; b.type = 'button'
      b.style.width = (ar * h) + 'px'; b.style.height = h + 'px'
      const badge = (!photo && s.imgs.length > 1)
        ? `<span class="pf-count"><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="14" height="14" rx="2"/><path d="M7 21h12a2 2 0 0 0 2-2V9"/></svg>${s.imgs.length}</span>`
        : ''
      b.innerHTML = `<img src="${url}" alt="${s.t}"><div class="pf-overlay"><span class="cat eng">${s.c}</span><h4>${s.t}</h4>${s.d ? `<p>${s.d}</p>` : ''}</div>${badge}`
      b.onclick = () => openLightbox(idx)
      rd.appendChild(b)
    })
    el.appendChild(rd); row = []; arSum = 0
  }
  list.forEach(entry => {
    row.push(entry); arSum += entry.ar
    if (arSum * targetH + gap * (row.length - 1) >= cw) flush(false)
  })
  if (row.length) flush(true)
  if (io) el.querySelectorAll('.reveal').forEach(x => io.observe(x))
}

onMounted(() => {
  addEventListener('scroll', () => { isScrolled.value = scrollY > 20 })

  const mq = matchMedia('(prefers-color-scheme: dark)')
  systemDark.value = mq.matches
  applyTheme()
  mq.addEventListener('change', e => { systemDark.value = e.matches; if (themeMode.value === 'system') applyTheme() })

  addEventListener('keydown', e => { if (e.key === 'Escape' && lightbox.open) closeLightbox() })

  io = new IntersectionObserver((es) => {
    es.forEach((e, i) => {
      if (e.isIntersecting) { setTimeout(() => e.target.classList.add('in'), i * 60); io.unobserve(e.target) }
    })
  }, { threshold: .12, rootMargin: '0px 0px -8% 0px' })
  document.querySelectorAll('.reveal').forEach(x => io.observe(x))

  Promise.all(tiles.map(t => new Promise(res => {
    const im = new Image()
    im.onload = () => res({ ...t, ar: im.naturalWidth / im.naturalHeight })
    im.onerror = () => res({ ...t, ar: 1.5 })
    im.src = t.url
  }))).then(list => {
    buildJustified(list)
    let rt; addEventListener('resize', () => { clearTimeout(rt); rt = setTimeout(() => buildJustified(list), 160) })
  })
})
</script>

<template>
  <!-- NAV -->
  <nav :class="{ scrolled: isScrolled, 'menu-open': mobileMenuOpen }">
    <div class="container nav-in">
      <a href="#about" class="logo"><img src="/favicon.svg" alt="logo" class="logo-icon">7c</a>
      <ul class="nav-links">
        <li><a href="#about" @click="go">关于</a></li>
        <li><a href="#education" @click="go">教育</a></li>
        <li><a href="#experience" @click="go">经历</a></li>
        <li><a href="#projects" @click="go">项目</a></li>
        <li><a href="#portfolio" @click="go">作品集</a></li>
        <li><a href="#publications" @click="go">出版</a></li>
        <li><a href="#skills" @click="go">技能</a></li>
        <li><a href="#contact" @click="go">联系</a></li>
        <li class="theme-li">
          <button class="theme-btn" @click="toggleTheme" :title="themeTitle" aria-label="切换主题">
            <img :src="themeIcon" alt="主题">
          </button>
        </li>
      </ul>
      <button class="menu-btn" :class="{ open: mobileMenuOpen }" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="菜单">
        <span></span><span></span><span></span>
      </button>
    </div>
  </nav>

  <!-- HERO -->
  <header class="hero" id="about">
    <div class="container hero-in">
      <div class="reveal">
        <span class="hero-badge"><span class="pulse"></span>AI Product Manager · 杭州</span>
        <h1 class="eng">Qichen<br>Hong</h1>
        <div class="cn-name">{{ profile.name }}</div>
        <div class="tagline">{{ profile.bio }}</div>
        <div class="socials">
          <a class="soc" :href="profile.github" target="_blank" title="GitHub"><img src="/icons/github.svg" alt="GitHub"></a>
          <a class="soc" :href="profile.researchgate" target="_blank" title="ResearchGate"><img src="/icons/researchgate.svg" alt="ResearchGate"></a>
          <a class="soc" href="https://space.bilibili.com/504342494" target="_blank" title="Bilibili"><img src="/icons/bilibili.svg" alt="Bilibili"></a>
          <a class="soc" :href="'mailto:' + profile.email" title="Email"><img src="/icons/email.svg" alt="Email"></a>
          <a class="soc" :href="telHref" title="Phone"><img src="/icons/phone.svg" alt="Phone"></a>
        </div>
      </div>
      <div class="hero-avatar reveal">
        <span class="ring"></span>
        <img :src="profile.avatar" :alt="profile.name">
      </div>
    </div>
  </header>

  <!-- EDUCATION -->
  <section id="education">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">01 — Education</span>
        <h2 class="sec-title">教育背景</h2>
      </div>
      <div class="grid2">
        <div class="card reveal" v-for="(edu, i) in eduReversed" :key="i">
          <div class="card-top">
            <img class="card-logo" :src="edu.logo" :alt="edu.school">
            <div><h3>{{ edu.school }}</h3><div class="sub">{{ edu.degree }} · {{ edu.major }}</div></div>
          </div>
          <span class="dur eng">{{ edu.duration }}</span>
          <p class="desc" v-if="edu.description">{{ edu.description }}</p>
        </div>
      </div>
    </div>
  </section>

  <!-- EXPERIENCE -->
  <section id="experience">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">02 — Experience</span>
        <h2 class="sec-title">工作经历</h2>
      </div>
      <div class="tl">
        <div class="tl-item reveal" v-for="(exp, i) in experience" :key="i">
          <div class="card">
            <div class="card-top">
              <img class="card-logo" :src="exp.logo" :alt="exp.company">
              <div><h3>{{ exp.position }}</h3><div class="sub">{{ exp.company }}</div></div>
            </div>
            <span class="dur eng">{{ exp.duration }}</span>
            <ul class="hl">
              <li v-for="(h, j) in exp.highlights" :key="j" v-html="boldTitle(h)"></li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">03 — Projects</span>
        <h2 class="sec-title">项目经历</h2>
      </div>
      <div class="grid2">
        <div class="card reveal" v-for="(p, i) in projects" :key="i">
          <div class="card-top">
            <img class="card-logo" :src="p.logo" :alt="p.name">
            <div><h3>{{ p.name }}</h3><div class="sub">{{ p.description }}</div></div>
          </div>
          <span class="dur eng">{{ p.duration }}</span>
          <ul class="hl">
            <li v-for="(h, j) in p.highlight" :key="j" v-html="boldTitle(h)"></li>
          </ul>
          <div class="tags"><span class="tag" v-for="(t, j) in p.tech" :key="j">{{ t }}</span></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PORTFOLIO -->
  <section id="portfolio">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">04 — Portfolio</span>
        <h2 class="sec-title">作品集</h2>
        <p class="sec-sub">影视 · 摄影 · 原创作品</p>
      </div>
      <div class="masonry" ref="masonryRef"></div>
    </div>
  </section>

  <!-- PUBLICATIONS -->
  <section id="publications">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">05 — Publications</span>
        <h2 class="sec-title">出版物</h2>
      </div>
      <a class="pub reveal" v-for="(pub, i) in publications" :key="i" :href="pub.link" target="_blank">
        <img :src="pub.image" :alt="pub.title">
        <div class="pub-body">
          <span class="venue">{{ pub.venue }} · {{ pub.year }}</span>
          <h3>{{ pub.title }}</h3>
          <p class="authors">{{ pub.authors }}</p>
        </div>
      </a>
    </div>
  </section>

  <!-- SKILLS -->
  <section id="skills">
    <div class="container">
      <div class="sec-head reveal">
        <span class="sec-kicker">06 — Skills</span>
        <h2 class="sec-title">专业技能</h2>
      </div>
      <div class="skill-wrap">
        <div class="reveal">
          <div class="skill-cat" v-for="(cat, i) in skills.software.categories" :key="i">
            <h4>{{ cat.name }}</h4>
            <div class="chips"><span class="chip" v-for="(item, j) in cat.items" :key="j">{{ item }}</span></div>
          </div>
        </div>
        <div class="reveal">
          <div class="skill-cat">
            <h4>{{ skills.languages.title }}</h4>
            <div class="lang-row" v-for="(lang, i) in skills.languages.items" :key="i">
              <span class="n" :class="{ eng: lang.score }">{{ lang.name }}</span>
              <span class="s" v-if="lang.score">{{ lang.score }}</span>
              <span class="d" v-if="lang.desc">{{ lang.desc }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <footer id="contact">
    <div class="container">
      <span class="sec-kicker reveal">07 — Contact</span>
      <h2 class="sec-title reveal">让我们聊聊</h2>
      <div class="socials reveal">
        <a class="soc" :href="profile.github" target="_blank"><img src="/icons/github.svg" alt="GitHub"></a>
        <a class="soc" :href="profile.researchgate" target="_blank"><img src="/icons/researchgate.svg" alt="ResearchGate"></a>
        <a class="soc" href="https://space.bilibili.com/504342494" target="_blank"><img src="/icons/bilibili.svg" alt="Bilibili"></a>
        <a class="soc" :href="'mailto:' + profile.email"><img src="/icons/email.svg" alt="Email"></a>
        <a class="soc" :href="telHref"><img src="/icons/phone.svg" alt="Phone"></a>
      </div>
      <p class="copy">© {{ year }} 洪其晨 · Qichen Hong</p>
    </div>
  </footer>

  <!-- LIGHTBOX -->
  <div class="lb" :class="{ open: lightbox.open }" role="dialog" aria-modal="true">
    <div class="lb-backdrop" @click="closeLightbox"></div>
    <div class="lb-panel" v-if="lightbox.open">
      <button class="lb-close" aria-label="关闭" @click="closeLightbox">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M18 6 6 18M6 6l12 12"/></svg>
      </button>
      <div class="lb-head">
        <span class="lb-cat eng">{{ currentSeries.c }}</span>
        <h3 class="lb-title">{{ currentSeries.t }}</h3>
        <p class="lb-desc" v-if="currentSeries.d">{{ currentSeries.d }}</p>
      </div>
      <div class="lb-grid" :class="{ single: currentSeries.imgs.length <= 1 }">
        <img v-for="(url, i) in currentSeries.imgs" :key="i" :src="url" :alt="currentSeries.t" loading="lazy">
      </div>
      <a class="lb-link eng" :href="currentSeries.link" target="_blank" rel="noopener">前往原作 <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M7 17 17 7M8 7h9v9"/></svg></a>
    </div>
  </div>
</template>

<style>
:root{
  --primary:#09090B; --on-primary:#fff;
  --accent:#2563EB; --accent-soft:rgba(37,99,235,.1);
  --bg:#FAFAFA; --surface:#fff; --fg:#09090B; --fg-soft:#52525B;
  --muted:#E8ECF0; --border:#E4E4E7;
  --shadow:0 1px 2px rgba(0,0,0,.04), 0 12px 32px -12px rgba(0,0,0,.12);
  --radius:16px; --ease:cubic-bezier(.22,1,.36,1);
}
[data-theme=dark]{
  --primary:#fafafa; --on-primary:#09090B;
  --accent:#60A5FA; --accent-soft:rgba(96,165,250,.14);
  --bg:#09090B; --surface:#18181B; --fg:#FAFAFA; --fg-soft:#A1A1AA;
  --muted:#27272A; --border:#27272A;
  --shadow:0 1px 2px rgba(0,0,0,.3), 0 16px 40px -16px rgba(0,0,0,.6);
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:'Noto Sans SC','Sora',system-ui,sans-serif;
  background:var(--bg); color:var(--fg); line-height:1.65;
  transition:background .5s var(--ease), color .5s var(--ease);
  -webkit-font-smoothing:antialiased;
}
.eng{font-family:'Sora',sans-serif;letter-spacing:-.01em}
a{color:inherit;text-decoration:none}
.container{max-width:1120px;margin:0 auto;padding:0 24px}

/* nav */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;
  backdrop-filter:saturate(180%) blur(16px);-webkit-backdrop-filter:saturate(180%) blur(16px);
  background:color-mix(in srgb,var(--bg) 72%,transparent);
  border-bottom:1px solid transparent;transition:border-color .4s,background .4s}
nav.scrolled{border-bottom-color:var(--border)}
.nav-in{height:64px;display:flex;align-items:center;justify-content:space-between}
.logo{font-family:'Sora';font-weight:700;font-size:22px;display:flex;gap:8px;align-items:center;color:var(--fg)}
.logo-icon{width:28px;height:28px;display:block}
[data-theme=dark] .logo-icon{filter:invert(1) brightness(.92)}
.nav-links{display:flex;gap:26px;align-items:center;list-style:none}
.nav-links a{font-size:14px;color:var(--fg-soft);position:relative;transition:color .3s;font-weight:500}
.nav-links a:hover{color:var(--fg)}
.nav-links a::after{content:'';position:absolute;left:0;right:100%;bottom:-4px;height:2px;background:var(--accent);transition:right .3s var(--ease)}
.nav-links a:hover::after{right:0}
.theme-li{display:flex;align-items:center}
.theme-btn{border:none;background:none;padding:0;
  cursor:pointer;display:grid;place-items:center;transition:transform .3s}
.theme-btn:hover{transform:scale(1.12)}
.theme-btn img{width:23px;height:23px;display:block}
[data-theme=dark] .theme-btn img{filter:invert(1) brightness(.9)}
.menu-btn{display:none;width:30px;height:30px;border:none;background:none;padding:0;
  cursor:pointer;flex-direction:column;gap:5px;align-items:center;justify-content:center;transition:.3s}
.menu-btn span{display:block;width:24px;height:2.5px;background:var(--fg);border-radius:2px;transition:.3s}
.menu-btn.open span:nth-child(1){transform:translateY(6px) rotate(45deg)}
.menu-btn.open span:nth-child(2){opacity:0}
.menu-btn.open span:nth-child(3){transform:translateY(-6px) rotate(-45deg)}

/* hero */
.hero{min-height:100vh;display:flex;align-items:center;padding:96px 0 64px;position:relative;overflow:hidden}
.hero-in{position:relative;z-index:1;display:grid;grid-template-columns:1.4fr 1fr;gap:56px;align-items:center;width:100%}
.hero-badge{display:inline-flex;align-items:center;gap:8px;font-size:13px;font-weight:500;color:var(--accent);
  background:var(--accent-soft);padding:6px 14px;border-radius:999px;margin-bottom:24px}
.hero-badge .pulse{width:7px;height:7px;border-radius:50%;background:var(--accent);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(.8)}}
.hero h1{font-family:'Sora';font-size:clamp(40px,7vw,76px);line-height:1.02;font-weight:700;letter-spacing:-.03em;margin-bottom:8px}
.hero .cn-name{font-size:clamp(20px,3vw,26px);font-weight:500;color:var(--fg-soft);margin-bottom:20px}
.hero .tagline{font-family:'Sora';font-size:15px;letter-spacing:.14em;color:var(--fg-soft);margin-bottom:36px;text-transform:uppercase}
.socials{display:flex;gap:12px}
.soc{width:46px;height:46px;border-radius:50%;border:1px solid transparent;background:var(--muted);
  display:grid;place-items:center;transition:.35s var(--ease)}
.soc img{width:20px;height:20px;transition:.35s}
[data-theme=dark] .soc img{filter:invert(1) brightness(.9)}
.soc:hover{background:var(--accent);border-color:var(--accent);transform:translateY(-4px)}
.soc:hover img{filter:brightness(0) invert(1)}
.hero-avatar{justify-self:center;position:relative}
.hero-avatar .ring{position:absolute;inset:-14px;border:1.5px dashed var(--border);border-radius:50%;animation:spin 24s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.hero-avatar img{width:min(320px,60vw);aspect-ratio:1;border-radius:50%;object-fit:cover;
  box-shadow:var(--shadow);position:relative;z-index:1}

/* sections */
section{padding:100px 0;position:relative}
.sec-head{margin-bottom:56px}
.sec-kicker{font-family:'Sora';font-size:13px;font-weight:600;letter-spacing:.2em;text-transform:uppercase;color:var(--accent);margin-bottom:12px;display:block}
.sec-title{font-family:'Sora';font-size:clamp(28px,4vw,44px);font-weight:700;letter-spacing:-.02em}
.sec-sub{color:var(--fg-soft);margin-top:10px;font-size:15px}

/* timeline */
.tl{position:relative;padding-left:32px}
.tl::before{content:'';position:absolute;left:7px;top:8px;bottom:8px;width:2px;background:var(--border)}
.tl-item{position:relative;margin-bottom:40px}
.tl-item::before{content:'';position:absolute;left:-32px;top:6px;width:16px;height:16px;border-radius:50%;
  background:var(--surface);border:3px solid var(--accent);z-index:1}
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:28px;
  transition:transform .4s var(--ease),box-shadow .4s var(--ease),border-color .4s}
.card:hover{transform:translateY(-4px);box-shadow:var(--shadow);border-color:color-mix(in srgb,var(--accent) 40%,var(--border))}
.card-top{display:flex;align-items:center;gap:16px;margin-bottom:6px}
.card-logo{width:52px;height:52px;object-fit:contain;border-radius:10px;background:var(--bg);padding:6px;flex-shrink:0}
.card h3{font-size:19px;font-weight:600}
.card .sub{color:var(--accent);font-size:14px;font-weight:500;margin-top:2px}
.card .dur{font-family:'Sora';font-size:13px;color:var(--fg-soft);margin-top:4px;display:inline-block}
.card .desc{color:var(--fg-soft);font-size:14px;margin-top:8px}
.hl{margin-top:14px;display:flex;flex-direction:column;gap:10px}
.hl li{list-style:none;font-size:14px;color:var(--fg-soft);padding-left:20px;position:relative;line-height:1.7}
.hl li::before{content:'';position:absolute;left:0;top:9px;width:6px;height:6px;border-radius:2px;background:var(--accent);opacity:.7}
.hl li b{color:var(--fg);font-weight:600}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.tag{font-family:'Sora';font-size:12px;padding:5px 12px;border-radius:8px;background:var(--accent-soft);color:var(--accent);font-weight:500}

/* two-col grid */
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:20px}

/* portfolio justified gallery */
.masonry{display:flex;flex-direction:column;gap:12px}
.pf-row{display:flex;gap:12px}
.pf{border-radius:14px;overflow:hidden;position:relative;border:1px solid var(--border);
  background:var(--surface);cursor:pointer;display:block;flex-shrink:0;padding:0;font:inherit;color:inherit;text-align:left}
.pf img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .6s var(--ease)}
.pf:hover img{transform:scale(1.06)}
.pf-count{position:absolute;top:10px;right:10px;z-index:2;display:inline-flex;align-items:center;gap:5px;
  font-family:'Sora';font-size:12px;font-weight:600;color:#fff;background:rgba(0,0,0,.55);
  backdrop-filter:blur(6px);padding:4px 9px;border-radius:999px;line-height:1;pointer-events:none}
.pf-overlay{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:flex-end;padding:18px;
  background:linear-gradient(to top,rgba(0,0,0,.82),rgba(0,0,0,.15) 55%,transparent);
  opacity:0;transition:opacity .4s}
.pf:hover .pf-overlay{opacity:1}
.pf-overlay .cat{font-family:'Sora';font-size:11px;letter-spacing:.15em;text-transform:uppercase;color:#93c5fd;margin-bottom:4px}
.pf-overlay h4{color:#fff;font-size:16px;font-weight:600}
.pf-overlay p{color:rgba(255,255,255,.7);font-size:12px;margin-top:2px}

/* lightbox */
.lb{position:fixed;inset:0;z-index:3000;display:none;align-items:center;justify-content:center;padding:24px}
.lb.open{display:flex}
.lb-backdrop{position:absolute;inset:0;background:rgba(9,9,11,.7);backdrop-filter:blur(8px);animation:lbfade .3s var(--ease)}
.lb-panel{position:relative;z-index:1;width:min(920px,100%);max-height:88vh;display:flex;flex-direction:column;
  background:var(--surface);border:1px solid var(--border);border-radius:20px;overflow:hidden;
  box-shadow:0 24px 80px -20px rgba(0,0,0,.5);animation:lbpop .38s var(--ease)}
.lb-close{position:absolute;top:16px;right:16px;z-index:3;width:40px;height:40px;border-radius:12px;
  border:1px solid var(--border);background:var(--surface);color:var(--fg);cursor:pointer;display:grid;place-items:center;transition:.3s}
.lb-close:hover{background:var(--accent);border-color:var(--accent);color:#fff;transform:rotate(90deg)}
.lb-head{padding:28px 32px 18px}
.lb-cat{font-size:12px;letter-spacing:.15em;text-transform:uppercase;color:var(--accent);font-weight:600}
.lb-head h3{font-family:'Sora';font-size:26px;font-weight:700;margin:6px 0 4px}
.lb-desc{color:var(--fg-soft);font-size:14px}
.lb-grid{flex:1;overflow-y:auto;padding:0 32px;columns:2;column-gap:12px}
.lb-grid.single{columns:1}
.lb-grid img{width:100%;border-radius:12px;display:block;background:var(--bg);margin-bottom:12px;break-inside:avoid}
.lb-link{align-self:flex-start;margin:20px 32px 28px;display:inline-flex;align-items:center;gap:7px;
  font-size:14px;font-weight:600;color:var(--on-primary);background:var(--primary);padding:11px 20px;border-radius:12px;transition:.3s}
.lb-link:hover{background:var(--accent);transform:translateY(-2px)}
@keyframes lbfade{from{opacity:0}to{opacity:1}}
@keyframes lbpop{from{opacity:0;transform:scale(.94) translateY(12px)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:reduce){.lb-backdrop,.lb-panel{animation:none}.lb-close:hover{transform:none}}
@media(max-width:600px){.lb-head{padding:22px 20px 14px}.lb-grid{padding:0 20px;columns:1}.lb-link{margin:16px 20px 22px}}

/* publications */
.pub{display:grid;grid-template-columns:200px 1fr;gap:24px;background:var(--surface);border:1px solid var(--border);
  border-radius:var(--radius);overflow:hidden;margin-bottom:20px;transition:transform .4s var(--ease),box-shadow .4s}
.pub:hover{transform:translateY(-4px);box-shadow:var(--shadow)}
.pub img{width:100%;height:100%;object-fit:cover;background:var(--bg);min-height:120px}
.pub-body{padding:24px 24px 24px 0}
.pub-body .venue{font-family:'Sora';font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);font-weight:600}
.pub-body h3{font-size:18px;font-weight:600;margin:8px 0 10px;line-height:1.4}
.pub-body .authors{font-size:13px;color:var(--fg-soft)}

/* skills */
.skill-wrap{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.skill-cat{margin-bottom:22px}
.skill-cat h4{font-family:'Sora';font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--fg-soft);margin-bottom:12px}
.chips{display:flex;flex-wrap:wrap;gap:10px}
.chip{padding:9px 16px;border:1px solid var(--border);border-radius:10px;font-size:14px;background:var(--surface);
  transition:.3s var(--ease);cursor:default}
.chip:hover{background:var(--accent);color:#fff;border-color:var(--accent);transform:translateY(-3px)}
.lang-row{display:flex;align-items:center;gap:14px;padding:14px 18px;background:var(--surface);
  border:1px solid var(--border);border-radius:12px;margin-bottom:12px}
.lang-row .n{font-family:'Sora';font-weight:600;min-width:64px}
.lang-row .s{font-size:13px;color:var(--accent);background:var(--accent-soft);padding:3px 12px;border-radius:999px;font-family:'Sora'}
.lang-row .d{font-size:13px;color:var(--fg-soft)}

/* footer */
footer{padding:80px 0 120px;text-align:center;border-top:1px solid var(--border);background:var(--surface)}
footer .sec-title{margin-bottom:24px}
footer .socials{justify-content:center;margin:28px 0}
footer .copy{font-family:'Sora';font-size:13px;color:var(--fg-soft)}

/* reveal animation */
.reveal{opacity:0;transform:translateY(28px);transition:opacity .7s var(--ease),transform .7s var(--ease)}
.reveal.in{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){
  .reveal{opacity:1;transform:none;transition:none}
  .hero-avatar .ring{animation:none}
  *{scroll-behavior:auto}
}

@media(max-width:900px){
  .hero-in{grid-template-columns:1fr;text-align:center}
  .hero-avatar{order:-1}.socials{justify-content:center}
  .masonry{gap:8px}.pf-row{gap:8px}.grid2{grid-template-columns:1fr}.skill-wrap{grid-template-columns:1fr}
  .menu-btn{display:flex}
  .nav-links{position:absolute;top:64px;left:0;right:0;flex-direction:column;gap:0;align-items:stretch;
    background:color-mix(in srgb,var(--bg) 96%,transparent);border-bottom:1px solid var(--border);
    backdrop-filter:saturate(180%) blur(16px);-webkit-backdrop-filter:saturate(180%) blur(16px);
    max-height:0;overflow-y:auto;transition:max-height .45s var(--ease);padding:0}
  nav.menu-open .nav-links{max-height:calc(100vh - 64px)}
  .nav-links li{width:100%}
  .nav-links a{display:block;padding:15px 24px;font-size:15px;border-top:1px solid var(--border)}
  .nav-links a::after{display:none}
  .theme-li{border-top:1px solid var(--border)}
  .theme-btn{width:auto;height:auto;justify-content:flex-start;padding:15px 24px}
  .pub{grid-template-columns:1fr}.pub img{max-height:200px}.pub-body{padding:0 24px 24px}
}
</style>
