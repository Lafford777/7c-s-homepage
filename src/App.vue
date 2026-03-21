<script setup>
import { ref, computed, onMounted } from 'vue'
import profile from './data/profile.json'
import education from './data/education.json'
import experience from './data/experience.json'
import projects from './data/projects.json'
import portfolio from './data/portfolio.json'
import publications from './data/publications.json'
import skills from './data/skills.json'

const isScrolled = ref(false)
const mobileMenuOpen = ref(false)
const expandedProject = ref(null)
const themeMode = ref('system') // 'light', 'dark', 'system'
const systemPrefersDark = ref(false)

const currentTheme = computed(() => {
  if (themeMode.value === 'system') {
    return systemPrefersDark.value ? 'dark' : 'light'
  }
  return themeMode.value
})

const themeIcon = computed(() => {
  if (themeMode.value === 'system') {
    return '/icons/默认模式.svg'
  }
  return currentTheme.value === 'dark' ? '/icons/深色模式.svg' : '/icons/浅色模式.svg'
})

const applyTheme = () => {
  document.documentElement.setAttribute('theme', currentTheme.value)
}

const toggleTheme = () => {
  // Cycle through: system -> light -> dark -> system
  if (themeMode.value === 'system') {
    themeMode.value = 'light'
  } else if (themeMode.value === 'light') {
    themeMode.value = 'dark'
  } else {
    themeMode.value = 'system'
  }
  applyTheme()
}

const toggleProject = (index) => {
  expandedProject.value = expandedProject.value === index ? null : index
}

const closeMenu = (e) => {
  if (!e.target.closest('.navbar') && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('scroll', () => {
    isScrolled.value = window.scrollY > 50
  })

  window.addEventListener('click', closeMenu)

  // Detect system preference
  systemPrefersDark.value = window.matchMedia('(prefers-color-scheme: dark)').matches
  applyTheme()

  // Listen for system preference changes
  window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
    systemPrefersDark.value = e.matches
    if (themeMode.value === 'system') {
      applyTheme()
    }
  })
})

const scrollTo = (id) => {
  mobileMenuOpen.value = false
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="app">
    <!-- 导航栏 -->
    <nav class="navbar" :class="{ scrolled: isScrolled }">
      <div class="nav-container">
        <a href="#" class="logo">
          <img src="/favicon.svg" alt="logo" class="logo-icon" />
          <span>7c</span>
        </a>

        <button class="mobile-toggle" @click="mobileMenuOpen = !mobileMenuOpen">
          <span></span>
          <span></span>
          <span></span>
        </button>

        <ul class="nav-links" :class="{ open: mobileMenuOpen }">
          <li><a @click="scrollTo('about')">关于</a></li>
          <li><a @click="scrollTo('education')">教育</a></li>
          <li><a @click="scrollTo('experience')">经历</a></li>
          <li><a @click="scrollTo('projects')">项目</a></li>
          <li><a @click="scrollTo('portfolio')">作品集</a></li>
          <li><a @click="scrollTo('publications')">出版</a></li>
          <li><a @click="scrollTo('skills')">技能</a></li>
          <li><a @click="scrollTo('contact')">联系</a></li>
          <li>
            <button class="theme-toggle" @click="toggleTheme" :title="themeMode === 'system' ? '跟随系统' : (themeMode === 'dark' ? '深色模式' : '浅色模式')">
              <img :src="themeIcon" :alt="themeMode" />
            </button>
          </li>
        </ul>
      </div>
    </nav>

    <!-- 首屏 -->
    <section id="about" class="hero">
      <div class="hero-content">
        <div class="avatar">
          <img :src="profile.avatar" :alt="profile.name" />
        </div>
        <h1>{{ profile.name }}</h1>
        <p class="tagline">{{ profile.bio }}</p>
        <div class="social-links">
          <a v-if="profile.github" :href="profile.github" target="_blank" class="social-icon" title="GitHub">
            <img src="/icons/github.svg" alt="GitHub" />
          </a>
          <a v-if="profile.researchgate" :href="profile.researchgate" target="_blank" class="social-icon" title="ResearchGate">
            <img src="/icons/researchgate.svg" alt="ResearchGate" />
          </a>
          <a href="https://space.bilibili.com/504342494" target="_blank" class="social-icon" title="Bilibili">
            <img src="/icons/bilibili.svg" alt="Bilibili" />
          </a>
          <a :href="'mailto:' + profile.email" class="social-icon" title="Email">
            <img src="/icons/email.svg" alt="Email" />
          </a>
          <a v-if="profile.phone" :href="'tel:' + profile.phone" class="social-icon" title="Phone">
            <img src="/icons/phone.svg" alt="Phone" />
          </a>
        </div>
      </div>
    </section>

    <!-- 教育背景 -->
    <section id="education" class="section">
      <div class="container">
        <h2 class="section-title">教育背景</h2>
        <div class="timeline">
          <div v-for="(edu, index) in education" :key="index" class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <img v-if="edu.logo" :src="edu.logo" :alt="edu.school" class="entity-logo" />
              <h3>{{ edu.school }}</h3>
              <p class="degree">{{ edu.degree }} · {{ edu.major }}</p>
              <span class="duration">{{ edu.duration }}</span>
              <p v-if="edu.description" class="description">{{ edu.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 工作经历 -->
    <section id="experience" class="section">
      <div class="container">
        <h2 class="section-title">工作经历</h2>
        <div class="timeline">
          <div v-for="(exp, index) in experience" :key="index" class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <img v-if="exp.logo" :src="exp.logo" :alt="exp.company" class="entity-logo" />
              <h3>{{ exp.position }}</h3>
              <p class="company">{{ exp.company }} · {{ exp.location }}</p>
              <span class="duration">{{ exp.duration }}</span>
              <p class="description">{{ exp.description }}</p>
              <ul v-if="exp.highlights" class="highlights">
                <li v-for="(h, i) in exp.highlights" :key="i">{{ h }}</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 项目经历 -->
    <section id="projects" class="section">
      <div class="container">
        <h2 class="section-title">项目经历</h2>
        <div class="timeline">
          <div v-for="(project, index) in projects" :key="index" class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content project-card" @click="toggleProject(index)" :class="{ expanded: expandedProject === index }">
              <img v-if="project.logo" :src="project.logo" :alt="project.name" class="entity-logo" />
              <h3>{{ project.name }}</h3>
              <p class="company">{{ project.description }}</p>
              <span class="duration">{{ project.duration }}</span>
              <div class="tech-stack">
                <span v-for="(t, i) in project.tech" :key="i" class="tech-tag">{{ t }}</span>
              </div>
              <div v-if="project.highlight" class="project-highlight" :class="{ open: expandedProject === index }">
                <ul class="highlights">
                  <li v-for="(h, i) in project.highlight" :key="i">{{ h }}</li>
                </ul>
              </div>
              <span class="expand-hint">{{ expandedProject === index ? '点击收起' : '点击展开详情' }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 作品集 -->
    <section id="portfolio" class="section">
      <div class="container">
        <h2 class="section-title">作品集</h2>
        <div class="portfolio-grid">
          <a v-for="(item, index) in portfolio" :key="index" :href="item.link" target="_blank" class="portfolio-item">
            <div class="portfolio-media">
              <img v-if="item.image" :src="item.image" :alt="item.title" />
              <video v-else-if="item.video" :src="item.video" controls></video>
            </div>
            <div class="portfolio-info">
              <h3>{{ item.title }}</h3>
              <span class="category">{{ item.category }}</span>
              <p>{{ item.description }}</p>
            </div>
          </a>
        </div>
      </div>
    </section>

    <!-- 出版物 -->
    <section id="publications" class="section">
      <div class="container">
        <h2 class="section-title">出版物</h2>
        <div class="publications-list">
          <a v-for="(pub, index) in publications" :key="index" :href="pub.link" target="_blank" class="publication-item">
            <img v-if="pub.image" :src="pub.image" :alt="pub.title" class="pub-image" />
            <div class="pub-content">
              <h3>{{ pub.title }}</h3>
              <p class="authors">{{ pub.authors }}</p>
              <p class="venue">{{ pub.venue }} · {{ pub.year }}</p>
            </div>
          </a>
        </div>
      </div>
    </section>

    <!-- 技能 -->
    <section id="skills" class="section">
      <div class="container">
        <h2 class="section-title">专业技能</h2>
        <div class="skills-content">
          <!-- 软件能力 -->
          <div class="skills-group" v-if="skills.software">
            <h3>{{ skills.software.title }}</h3>
            <div class="software-categories">
              <div v-for="(cat, idx) in skills.software.categories" :key="idx" class="software-category">
                <h4>{{ cat.name }}</h4>
                <div class="software-tags">
                  <span v-for="(item, i) in cat.items" :key="i" class="software-tag">{{ item }}</span>
                </div>
              </div>
            </div>
          </div>
          <!-- 语言水平 -->
          <div class="skills-group" v-if="skills.languages">
            <h3>{{ skills.languages.title }}</h3>
            <div class="language-list">
              <div v-for="(lang, idx) in skills.languages.items" :key="idx" class="language-item">
                <span class="lang-name">{{ lang.name }}</span>
                <span v-if="lang.score" class="lang-score">{{ lang.score }}</span>
                <span v-if="lang.desc" class="lang-desc">{{ lang.desc }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 页脚 -->
    <footer id="contact" class="footer">
      <div class="container">
        <h2>Contact Me</h2>
        <div class="social-links">
          <a v-if="profile.github" :href="profile.github" target="_blank" class="social-icon" title="GitHub">
            <img src="/icons/github.svg" alt="GitHub" />
          </a>
          <a v-if="profile.researchgate" :href="profile.researchgate" target="_blank" class="social-icon" title="ResearchGate">
            <img src="/icons/researchgate.svg" alt="ResearchGate" />
          </a>
          <a href="https://space.bilibili.com/504342494" target="_blank" class="social-icon" title="Bilibili">
            <img src="/icons/bilibili.svg" alt="Bilibili" />
          </a>
          <a :href="'mailto:' + profile.email" class="social-icon" title="Email">
            <img src="/icons/email.svg" alt="Email" />
          </a>
          <a v-if="profile.phone" :href="'tel:' + profile.phone" class="social-icon" title="Phone">
            <img src="/icons/phone.svg" alt="Phone" />
          </a>
        </div>
        <p class="copyright">© {{ new Date().getFullYear() }} {{ profile.name }}</p>
      </div>
    </footer>
  </div>
</template>

<style>
/* 全局样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-color: #2d96bd;
  --link-color: #161209;
  --link-hover-color: #2d96bd;
  --text-color: #161209;
  --text-secondary: #a9a9b3;
  --bg-color: #fff;
  --bg-alt: #f8f8f8;
  --border-color: #f0f0f0;
  --shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  --radius: 8px;
  --transition: 0.4s ease;
}

[theme=dark] {
  --primary-color: #2d96bd;
  --link-color: #a9a9b3;
  --link-hover-color: #fff;
  --text-color: #a9a9b3;
  --text-secondary: #5d5d5f;
  --bg-color: #292a2d;
  --bg-alt: #252627;
  --border-color: #363636;
  --shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

body {
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  color: var(--text-color);
  line-height: 1.5;
  background-color: var(--bg-color);
  transition: background-color var(--transition), color var(--transition);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* 导航栏 */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: var(--bg-alt);
  height: 3.5rem;
  border-bottom: 1px solid var(--border-color);
  transition: background-color var(--transition), border-color var(--transition);
}

.navbar.scrolled {
  box-shadow: var(--shadow);
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-color);
  text-decoration: none;
  transition: color var(--transition);
}

.logo-icon {
  width: 28px;
  height: 28px;
}

[theme=dark] .logo-icon {
  filter: brightness(0) saturate(100%) invert(66%) sepia(4%) saturate(246%) hue-rotate(231deg) brightness(94%) contrast(93%);
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 1.5rem;
  align-items: center;
}

.nav-links a {
  color: var(--text-color);
  text-decoration: none;
  cursor: pointer;
  transition: color var(--transition);
  font-size: 0.9rem;
}

.nav-links a:hover {
  color: var(--link-hover-color);
}

.theme-toggle {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.25rem;
  transition: transform 0.2s;
}

.theme-toggle:hover {
  transform: scale(1.1);
}

.theme-toggle img {
  width: 24px;
  height: 24px;
  display: block;
}

[theme=dark] .theme-toggle img {
  filter: brightness(0) saturate(100%) invert(66%) sepia(4%) saturate(246%) hue-rotate(231deg) brightness(94%) contrast(93%);
}

.mobile-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
}

.mobile-toggle span {
  width: 25px;
  height: 3px;
  background: var(--text-color);
  transition: 0.3s;
}

/* 首屏 */
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 6rem 2rem 4rem;
}

.home-profile {
  padding: 2rem 0;
}

.avatar {
  padding: 0.5rem;
  display: inline-block;
  margin-bottom: 1.5rem;
}

.avatar img {
  display: inline-block;
  width: 8rem;
  height: 8rem;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 0 0 0.3618em rgba(0, 0, 0, 0.05);
  transition: all 0.4s ease;
}

.avatar img:hover {
  transform: translateY(-0.75rem);
}

.hero h1 {
  font-size: 1.25rem;
  font-weight: bold;
  margin: 0;
  padding: 0.5rem;
  color: var(--text-color);
}

.tagline {
  font-size: 1rem;
  color: var(--text-secondary);
  margin-bottom: 1rem;
}

.meta {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  color: var(--text-secondary);
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
}

.social-links {
  display: flex;
  gap: 1rem;
  justify-content: center;
  padding: 0.5rem;
}

.social-links a {
  color: var(--link-color);
  text-decoration: none;
  font-size: 1rem;
  padding: 0.25rem 0.5rem;
  transition: color var(--transition);
}

.social-links a:hover {
  color: var(--link-hover-color);
}

.social-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  padding: 8px;
  border-radius: 50%;
  background: var(--bg-alt);
  transition: all var(--transition);
}

.social-icon:hover {
  background: var(--primary-color);
  transform: translateY(-3px);
}

.social-icon img {
  width: 20px;
  height: 20px;
  object-fit: contain;
}

.social-icon:hover img {
  filter: brightness(0) invert(1);
}

[theme=dark] .social-icon img {
  filter: brightness(0) saturate(100%) invert(66%) sepia(4%) saturate(246%) hue-rotate(231deg) brightness(94%) contrast(93%);
}

[theme=dark] .social-icon:hover img {
  filter: brightness(0) invert(1);
}

/* 通用区块 */
.section {
  padding: 5rem 0;
  background: var(--bg-color);
  transition: background-color var(--transition);
}

.section-title {
  font-size: 2rem;
  text-align: center;
  margin-bottom: 3rem;
  color: var(--text-color);
}

.section-title::after {
  content: '';
  display: block;
  width: 60px;
  height: 4px;
  background: var(--primary-color);
  margin: 0.5rem auto 0;
}

/* 时间线 */
.timeline {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  width: 2px;
  height: 100%;
  background: var(--border-color);
}

.timeline-item {
  position: relative;
  padding-bottom: 3rem;
  display: flex;
  justify-content: flex-end;
  padding-right: calc(50% + 30px);
}

.timeline-item:nth-child(even) {
  justify-content: flex-start;
  padding-right: 0;
  padding-left: calc(50% + 30px);
}

.timeline-dot {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  width: 16px;
  height: 16px;
  background: var(--primary-color);
  border-radius: 50%;
}

.timeline-content {
  background: var(--bg-color);
  padding: 1.5rem;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  min-width: 400px;
  border: 1px solid var(--border-color);
  transition: all var(--transition);
}

.timeline-content:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

[theme=dark] .timeline-content:hover {
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
}

.entity-logo {
  width: 100px;
  height: 100px;
  object-fit: contain;
  margin-bottom: 0.75rem;
}

.timeline-content h3 {
  font-size: 1.25rem;
  margin-bottom: 0.5rem;
  color: var(--text-color);
}

.timeline-content .degree,
.timeline-content .company {
  color: var(--primary-color);
  margin-bottom: 0.25rem;
  font-size: 0.95rem;
}

.timeline-content .duration {
  color: var(--text-secondary);
  font-size: 0.875rem;
}

.timeline-content .description {
  margin-top: 0.75rem;
  color: var(--text-secondary);
}

.highlights {
  margin-top: 0.75rem;
  padding-left: 1.25rem;
  color: var(--text-secondary);
  text-align: left;
}

.highlights li {
  margin-bottom: 0.25rem;
  text-align: left;
}

/* 项目卡片 */
.project-card {
  background: var(--bg-color);
  padding: 1.5rem;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  transition: all var(--transition);
  cursor: pointer;
}

.project-card:hover {
  transform: translateY(-5px);
}

.project-card.expanded {
  background: var(--bg-alt);
}

.project-card .expand-hint {
  display: block;
  margin-top: 1rem;
  color: var(--primary-color);
  font-size: 0.875rem;
  cursor: pointer;
  text-align: center;
}

.project-highlight {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease, padding 0.3s ease;
}

.project-highlight.open {
  max-height: 500px;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--border-color);
}

.project-card h3 {
  margin-bottom: 0.5rem;
  color: var(--text-color);
}

.project-card .company {
  color: var(--primary-color);
  font-size: 0.95rem;
}

.project-card .duration {
  display: block;
  color: var(--text-secondary);
  font-size: 0.875rem;
  margin-bottom: 1rem;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.tech-tag {
  background: var(--bg-alt);
  color: var(--text-secondary);
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.875rem;
  border: 1px solid var(--border-color);
}

.highlights {
  color: var(--text-secondary);
  text-align: left;
}

/* 作品集 */
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.portfolio-item {
  background: var(--bg-color);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: all var(--transition);
  border: 1px solid var(--border-color);
  text-decoration: none;
}

.portfolio-item:hover {
  transform: translateY(-5px);
}

.portfolio-media {
  height: 200px;
  overflow-x: auto;
  overflow-y: hidden;
  background: var(--bg-alt);
}

.portfolio-media img,
.portfolio-media video {
  height: 100%;
  width: auto;
  object-fit: contain;
}

.portfolio-info {
  padding: 1.5rem;
}

.portfolio-info h3 {
  margin-bottom: 0.5rem;
  color: var(--text-color);
  text-decoration: none;
}

.portfolio-info .category {
  color: var(--primary-color);
  font-size: 0.875rem;
}

.portfolio-info p {
  color: var(--text-secondary);
  margin-top: 0.5rem;
}

/* 出版物 */
.publications-list {
  max-width: 800px;
  margin: 0 auto;
}

.publication-item {
  display: block;
  background: var(--bg-color);
  padding: 0;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  margin-bottom: 1.5rem;
  border: 1px solid var(--border-color);
  transition: all var(--transition);
  text-decoration: none;
  overflow: hidden;
}

.publication-item:hover {
  transform: translateY(-5px);
}

.pub-image {
  width: 100%;
  height: auto;
  max-height: 300px;
  object-fit: contain;
  background: var(--bg-alt);
}

.pub-content {
  padding: 1.5rem;
}

.publication-item h3 {
  font-size: 1.125rem;
  margin-bottom: 0.5rem;
  color: var(--text-color);
}

.publication-item .authors {
  color: var(--text-secondary);
}

.publication-item .venue {
  color: var(--primary-color);
  font-size: 0.875rem;
}

.pub-link:hover {
  text-decoration: underline;
}

/* 技能 */
.skills-content {
  max-width: 800px;
  margin: 0 auto;
}

.skills-group {
  margin-bottom: 2rem;
}

.skills-group h3 {
  margin-bottom: 1rem;
  color: var(--text-color);
}

/* 软件能力 */
.software-categories {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.software-category {
  background: var(--bg-color);
  padding: 1.25rem;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
}

.software-category h4 {
  font-size: 0.9rem;
  color: var(--primary-color);
  margin-bottom: 0.75rem;
}

.software-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.software-tag {
  background: var(--bg-alt);
  color: var(--text-color);
  padding: 0.4rem 0.8rem;
  border-radius: 6px;
  font-size: 0.875rem;
  border: 1px solid var(--border-color);
  transition: all var(--transition);
}

.software-tag:hover {
  background: var(--primary-color);
  color: white;
  border-color: var(--primary-color);
}

/* 语言水平 */
.language-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.language-item {
  background: var(--bg-color);
  padding: 1rem 1.25rem;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  display: flex;
  align-items: center;
  gap: 1rem;
  border: 1px solid var(--border-color);
}

.language-item .lang-name {
  font-weight: 600;
  min-width: 80px;
  color: var(--text-color);
}

.language-item .lang-score {
  background: var(--bg-alt);
  color: var(--primary-color);
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.875rem;
  border: 1px solid var(--border-color);
}

.language-item .lang-desc {
  color: var(--text-secondary);
  font-size: 0.875rem;
}

/* 页脚 */
.footer {
  background: var(--bg-alt);
  color: var(--text-color);
  padding: 4rem 0;
  text-align: center;
  border-top: 1px solid var(--border-color);
  transition: all var(--transition);
}

.footer h2 {
  margin-bottom: 1.5rem;
  color: var(--text-color);
}

.footer p {
  color: var(--text-secondary);
  margin-bottom: 0.5rem;
}

.footer .social-links {
  margin: 2rem 0;
}

.footer .social-links a {
  color: var(--link-color);
}

.footer .social-links a:hover {
  color: var(--link-hover-color);
}

.footer .copyright {
  color: var(--text-secondary);
  font-size: 0.875rem;
}

/* 响应式 */
@media (max-width: 768px) {
  .nav-links {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: var(--bg-color);
    flex-direction: column;
    padding: 1rem;
    box-shadow: var(--shadow);
    border-bottom: 1px solid var(--border-color);
    gap: 1rem;
  }

  .nav-links.open {
    display: flex;
  }

  .mobile-toggle {
    display: flex;
  }

  .hero h1 {
    font-size: 1.5rem;
  }

  .timeline::before {
    left: 0;
  }

  .timeline-item,
  .timeline-item:nth-child(even) {
    padding-left: 30px;
    padding-right: 0;
    justify-content: flex-start;
  }

  .timeline-dot {
    left: 0;
  }

  .timeline-content {
    width: 100%;
    max-width: 100%;
    min-width: 0;
  }

  .meta {
    flex-direction: column;
    gap: 0.5rem;
  }

  .portfolio-grid {
    grid-template-columns: 1fr;
  }
}

/* 滚动条样式 */
::-webkit-scrollbar {
  width: 0.5rem;
  height: 0.5rem;
}

::-webkit-scrollbar-thumb {
  background-color: #87878d;
}

::-webkit-scrollbar-thumb:hover {
  background-color: #a9a9b3;
}
</style>
