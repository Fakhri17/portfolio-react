<script setup>
import { nextTick, ref } from 'vue'
import { ArrowRight, ArrowUpRight, Expand, Image as ImageIcon, X } from 'lucide-vue-next'
import { featured, others } from '../projects'

const study = ref(null)
const preview = ref(null)
const selected = ref(null)

async function openDialog(dialog, project) {
  selected.value = project
  await nextTick()
  dialog.showModal()
  dialog.scrollTop = 0
}
</script>

<template>
  <section id="projects" class="section projects-section">
    <div class="container">
      <div v-reveal class="section-heading split-heading">
        <div><span class="eyebrow">01 / Portfolio</span><h2>Selected <em>work</em></h2></div>
        <a href="#other-work" class="text-link">More projects <ArrowRight :size="17" /></a>
      </div>
      <article v-for="project in featured" :key="project.title" v-reveal class="project-card">
        <button type="button" class="project-visual" :aria-label="`Enlarge ${project.title} screenshot`" @click="openDialog(preview, project)">
          <span class="browser">
            <span class="browser-bar" aria-hidden="true"><i></i>{{ project.title }}</span>
            <img :src="project.image" :alt="`${project.title} screenshot`" loading="lazy" decoding="async" />
          </span>
          <span class="expand"><Expand :size="17" /></span>
        </button>
        <div class="project-info">
          <span class="eyebrow">{{ project.type }}</span>
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          <p v-if="project.metric" class="project-impact"><strong>{{ project.metric }}</strong> {{ project.audience }}</p>
          <div class="tag-row"><span v-for="tag in project.tags" :key="tag">{{ tag }}</span></div>
          <div class="project-actions">
            <button class="text-link" type="button" @click="openDialog(study, project)">View case study <ArrowRight :size="16" /></button>
            <a class="text-link" :href="project.url" target="_blank" rel="noopener noreferrer">Live site <ArrowUpRight :size="16" /></a>
          </div>
        </div>
      </article>

      <div id="other-work" class="archive-heading">
        <span class="eyebrow">02 / Archive</span><h2>Other <em>projects</em></h2>
      </div>
      <div class="project-list">
        <article v-for="project in others" :key="project.title" class="project-row">
          <h3><a :href="project.url" target="_blank" rel="noopener noreferrer">{{ project.title }} <ArrowUpRight :size="19" /></a></h3>
          <p>{{ project.description }}</p>
          <div class="archive-meta">
            <span>{{ project.tags.join(' · ') }}</span>
            <button v-if="project.image" type="button" :aria-label="`Preview ${project.title}`" @click="openDialog(preview, project)"><ImageIcon :size="18" /></button>
          </div>
        </article>
      </div>
    </div>
    <dialog ref="study" aria-labelledby="study-title" class="case-study" @click.self="study.close()">
      <div v-if="selected" class="study-body">
        <div class="dialog-bar">
          <span class="eyebrow">Case study</span>
          <button type="button" aria-label="Close case study" autofocus @click="study.close()"><X /></button>
        </div>
        <h2 id="study-title">{{ selected.title }}</h2>
        <p>{{ selected.description }}</p>
        <div class="tag-row"><span v-for="tag in selected.tags" :key="tag">{{ tag }}</span></div>
        <button class="study-image" type="button" aria-label="Enlarge screenshot" @click="openDialog(preview, selected)">
          <img :src="selected.image" :alt="`${selected.title} screenshot`" />
          <span class="expand"><Expand :size="17" /></span>
        </button>
        <h3>The challenge</h3><p>{{ selected.challenge }}</p>
        <h3>My contribution</h3><p>{{ selected.role }}</p>
        <h3>Implementation</h3><p>{{ selected.implementation }}</p>
        <h3>{{ selected.metric ? 'Platform reach' : 'Result' }}</h3><p>{{ selected.result }}</p>
        <a class="button button-primary" :href="selected.url" target="_blank" rel="noopener noreferrer">Visit live site <ArrowUpRight :size="17" /></a>
      </div>
    </dialog>
    <dialog ref="preview" class="preview" :aria-label="`${selected?.title} screenshot`" @click.self="preview.close()">
      <button type="button" aria-label="Close preview" autofocus @click="preview.close()"><X /></button>
      <img v-if="selected" :src="selected.image" :alt="`${selected.title} screenshot`" />
    </dialog>
  </section>
</template>
