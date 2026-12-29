<script setup>
import { onUnmounted, ref } from 'vue'
import { ArrowUpRight, Check, Copy, Download, Github, Linkedin, Mail } from 'lucide-vue-next'
const contacts = [
  { label: 'Email', value: 'fakhricoffe@gmail.com', href: 'mailto:fakhricoffe@gmail.com', icon: Mail },
  { label: 'GitHub', value: 'github.com/fakhri17', href: 'https://github.com/fakhri17', icon: Github },
  { label: 'LinkedIn', value: 'Fakhri Alauddin', href: 'https://www.linkedin.com/in/fakhri-alauddin/', icon: Linkedin },
]
const feedback = ref('')
let resetTimer
async function copyEmail() {
  clearTimeout(resetTimer)
  try {
    await navigator.clipboard.writeText(contacts[0].value)
    feedback.value = 'Email copied'
  } catch {
    feedback.value = 'Select the email address above to copy it manually.'
  }
  resetTimer = setTimeout(() => { feedback.value = '' }, 4000)
}
onUnmounted(() => clearTimeout(resetTimer))
</script>

<template>
  <section id="contact" class="contact-section">
    <div class="container contact-inner">
      <div v-reveal class="contact-heading">
        <span class="eyebrow">06 / Contact</span>
        <h2>Let’s build <em>together.</em></h2>
        <p>I’m available to work full time as a web developer. Have a project or position in mind?</p>
        <a href="/resume-fakhri-alauddin.pdf" download="Fakhri Alauddin CV.pdf" class="text-link"><Download :size="17" /> Download CV</a>
      </div>
      <div v-reveal="90" class="contact-links">
        <div v-for="contact in contacts" :key="contact.label" class="contact-row">
          <a class="contact-link" :href="contact.href" target="_blank" rel="noopener noreferrer">
            <component :is="contact.icon" :size="21" />
            <span><small>{{ contact.label }}</small><strong>{{ contact.value }}</strong></span>
            <ArrowUpRight :size="18" />
          </a>
          <template v-if="contact.label === 'Email'">
            <button type="button" aria-label="Copy email address" title="Copy email" @click="copyEmail"><Check v-if="feedback === 'Email copied'" :size="17" /><Copy v-else :size="17" /></button>
            <span role="status">{{ feedback }}</span>
          </template>
        </div>
      </div>
    </div>
  </section>
</template>
