<script setup>
import { BookOpen, GraduationCap, Trophy, Users } from 'lucide-vue-next'
</script>

<template>
  <section id="milestones" class="section about-section">
    <div class="container">
      <div v-reveal class="section-heading"><span class="eyebrow">05 / About</span><h2>Beyond <em>work</em></h2></div>
      <div class="about-background">
        <article v-reveal class="background-card">
          <div class="background-card-heading"><GraduationCap :size="21" /><h3>Education</h3></div>
          <span class="background-period">Jul 2022 to Jul 2026 · Surabaya, East Java</span>
          <h4>Bachelor of Computer Science</h4>
          <p>Telkom University Surabaya</p>
          <span class="education-gpa">Cumulative GPA <strong>3.90 / 4.0</strong></span>
        </article>
        <article v-reveal="90" class="background-card">
          <div class="background-card-heading"><BookOpen :size="21" /><h3>Academic &amp; Research</h3></div>
          <p>I built 3+ Laravel and Filament applications for faculty research. For community service projects, I worked with lecturers and students on sites including the Digital Business program website.</p>
          <p>In my coursework, I used Python to visualize unusual traffic patterns in Nginx access logs.</p>
        </article>
        <article v-reveal class="background-card">
          <div class="background-card-heading"><Trophy :size="21" /><h3>Achievements</h3></div>
          <ul class="achievement-list">
            <li><span class="background-period">2023</span><h4>1st Place at PLAYBOX Season 4</h4><p>Student Startup Competition.</p></li>
            <li><span class="background-period">2023</span><h4>Finalist at Pekan Ilmiah Mahasiswa</h4><p>Institut Teknologi Telkom Surabaya.</p></li>
          </ul>
        </article>
        <article v-reveal="90" class="background-card">
          <div class="background-card-heading"><Users :size="21" /><h3>Organizations</h3></div>
          <ul class="achievement-list">
            <li><h4>Web Development Mentor, GDSC Telkom University Surabaya</h4><p>Taught HTML, CSS, JavaScript, and Laravel in web development sessions open to all members.</p></li>
            <li><h4>Member &amp; Speaker, UKM CODER Telkom University Surabaya</h4><p>Speaker at Hall of Fame: CODER Exhibition and Welcome Party.</p></li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>
