<script setup>
import { Blocks, BrainCircuit, Database, Languages, Monitor, Server, Users, Wrench } from 'lucide-vue-next'

const groups = [
  { label: 'Backend', icon: Blocks, items: 'PHP, Laravel, Symfony, Filament, Node.js, REST APIs, Python' },
  { label: 'Frontend', icon: Monitor, items: 'JavaScript, Vue.js, Alpine.js, jQuery, HTML & CSS, Tailwind CSS, Bootstrap' },
  { label: 'Database & CMS', icon: Database, items: 'MySQL, PostgreSQL, MongoDB, Craft CMS' },
  { label: 'Deployment', icon: Server, items: 'Linux, Nginx, Apache, Cloudflare, Ploi' },
  { label: 'Tools', icon: Wrench, items: 'Git, Postman, Figma, VS Code, Sentry, Umami' },
  { label: 'AI tools', icon: BrainCircuit, items: 'Claude Code, Gemini, Codex' },
  { label: 'Collaboration', icon: Users, items: 'Mentoring, public speaking, client communication, remote collaboration' },
  { label: 'Languages', icon: Languages, items: 'Indonesian (advanced), English (basic)' },
]
</script>

<template>
  <section id="skills" class="section skills-section">
    <div class="container skills-layout">
      <div v-reveal class="section-heading">
        <span class="eyebrow">04 / Skills</span><h2>Tech <em>stack</em></h2>
        <p>My everyday tools for building web applications, from the database to the interface.</p>
        <div class="core-stack">
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><ellipse cx="20" cy="20" rx="20" ry="12" fill="#777bb4"/><text x="5" y="25" fill="white" font-size="15" font-style="italic" font-weight="700">php</text></svg>PHP</span>
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><path d="M3 7 11 3l8 4v18l-8 4V11L3 7v22l16 8 16-8v-9l-8-4v-6l6-3 6 3v8l-20 11-8-4m8 4v8m8-27 6 3 6-3m-6 3v8M11 11l8-4m0 18 9-5" fill="none" stroke="#ef493b" stroke-width="2" stroke-linejoin="round"/></svg>Laravel</span>
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><rect x="2" y="2" width="36" height="36" rx="8" fill="#f5ab27"/><text x="20" y="28" text-anchor="middle" fill="#452709" font-weight="700" font-size="23" font-style="italic">Fi</text></svg>Filament</span>
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="18" fill="#171717" stroke="#888" stroke-width=".6"/><text x="19" y="26" text-anchor="middle" fill="white" font-family="Georgia, serif" font-size="24" font-style="italic">sf</text></svg>Symfony</span>
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><path fill="#41b883" d="M0 3h8l12 21L32 3h8L20 38Z"/><path fill="#52667b" d="M8 3h8l4 7 4-7h8L20 24Z"/></svg>Vue.js</span>
          <span><svg viewBox="0 0 40 40" aria-hidden="true"><rect x="2" y="2" width="36" height="36" rx="7" fill="#e94338"/><path d="M28 15a10 10 0 1 0 0 10" fill="none" stroke="white" stroke-width="5"/></svg>Craft CMS</span>
          <span><Database aria-hidden="true" color="#1683a5" :stroke-width="1.65" />MySQL</span>
        </div>
      </div>
      <dl class="skills-table">
        <div v-for="group in groups" :key="group.label" v-reveal class="skills-row">
          <dt><component :is="group.icon" :size="18" />{{ group.label }}</dt>
          <dd>{{ group.items }}</dd>
        </div>
      </dl>
    </div>
  </section>
</template>
