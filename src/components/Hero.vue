<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { ArrowDown, Code2, Download, Github, Linkedin, MapPin } from 'lucide-vue-next'

const stats = [
  { value: 6, suffix: '', label: 'Years of experience' },
  { value: 5, suffix: '+', label: 'Years with Craft CMS' },
  { value: 6, suffix: '+', label: 'Production systems' },
]

const format = (value) => String(Math.round(value))
const shown = ref(stats.map((stat) => format(stat.value)))
const statsEl = ref(null)
let observer
let frame

function moveButton(event) {
  if (event.pointerType !== 'mouse' || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const button = event.currentTarget
  const bounds = button.getBoundingClientRect()
  const x = (event.clientX - bounds.left - bounds.width / 2) * .065
  const y = (event.clientY - bounds.top - bounds.height / 2) * .12
  button.style.translate = `${x}px ${y}px`
}

const countUp = () => {
  const duration = 1400
  const start = performance.now()
  const tick = (now) => {
    const progress = Math.min((now - start) / duration, 1)
    const eased = 1 - Math.pow(1 - progress, 4)
    shown.value = stats.map((stat) => format(stat.value * eased))
    if (progress < 1) frame = requestAnimationFrame(tick)
  }
  frame = requestAnimationFrame(tick)
}

onMounted(() => {
  if (!('IntersectionObserver' in window) || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  shown.value = stats.map(() => format(0))
  observer = new IntersectionObserver(([entry]) => {
    if (!entry.isIntersecting) return
    observer.disconnect()
    countUp()
  }, { threshold: 0.3 })
  observer.observe(statsEl.value)
})
onUnmounted(() => {
  observer?.disconnect()
  cancelAnimationFrame(frame)
})
</script>

<template>
  <section id="home" class="hero-section">
    <div class="container hero-grid">
      <div class="hero-copy reveal">
        <div class="hero-meta">
          <span><span class="status-dot"></span>Open to work</span>
          <span><MapPin :size="15" /> Surabaya, Indonesia</span>
        </div>
        <h1>Fakhri <em>Alauddin</em></h1>
        <p class="hero-role">Full Stack Developer</p>
        <p class="hero-description">I build websites and web applications, from personal blogs and corporate sites to custom software for teams. I work across the entire project, from designing databases and interfaces to deployment and maintenance. My main tools are <strong>PHP, Laravel, Filament, Symfony, Vue.js, Craft CMS, and MySQL.</strong></p>
        <div class="hero-actions">
          <a href="#projects" class="button button-primary" @pointermove="moveButton" @pointerleave="$event.currentTarget.style.translate = ''">View my work <ArrowDown :size="17" /></a>
          <a href="/resume-fakhri-alauddin.pdf" download="Fakhri Alauddin CV.pdf" class="button button-ghost"><Download :size="17" /> Download CV</a>
          <div class="socials">
            <a href="https://github.com/fakhri17" target="_blank" rel="noopener noreferrer" aria-label="GitHub"><Github :size="21" /></a>
            <a href="https://www.linkedin.com/in/fakhri-alauddin/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn"><Linkedin :size="21" /></a>
          </div>
        </div>
      </div>
      <div class="hero-showcase reveal reveal-delay">
        <div class="portrait-frame">
          <img class="hero-portrait" src="/fakhri.webp" alt="Portrait of Fakhri Alauddin" width="920" height="1150" fetchpriority="high" />
        </div>
        <div class="stamp" aria-hidden="true">
          <svg viewBox="0 0 120 120">
            <defs><path id="stamp-ring" d="M60 60m-44 0a44 44 0 1 1 88 0a44 44 0 1 1 -88 0" /></defs>
            <text><textPath href="#stamp-ring" textLength="276">FULL STACK DEVELOPER ✦ SINCE 2020 ✦ </textPath></text>
          </svg>
          <Code2 :size="40" :stroke-width="1.6" />
        </div>
      </div>
    </div>
    <dl ref="statsEl" class="container hero-stats">
      <div v-for="(stat, index) in stats" :key="stat.label" class="hero-stat">
        <dt>{{ stat.label }}</dt>
        <dd>{{ shown[index] }}<span>{{ stat.suffix }}</span></dd>
      </div>
    </dl>
  </section>
</template>
