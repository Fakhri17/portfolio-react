<script setup>
const roles = [
  {
    period: 'Apr 2020 to Jul 2026',
    company: 'PikarLabs',
    type: 'Freelance',
    location: 'Remote',
    role: 'Full Stack Developer',
    detail: 'Built and maintained 5+ websites and web applications for clients and internal teams. My work covered frontend development, backend services, databases, and production deployments.',
    highlights: [
      'Built the public website and Craft CMS backend for Petrokimia Gresik, connecting the frontend to content managed by the company.',
      'Developed webinar listings, detail pages, and speaker profiles for Meducine. I also worked on the REST API that supplies the webinar catalog.',
      'Built patient and medicine management modules for DokterEMR using Laravel, Filament, and MySQL. I incorporated medicine data from the Ministry of Health’s KFA catalog.',
      'Configured servers and managed deployments with Ploi. I integrated Sentry for error monitoring and Umami for traffic analytics.',
      'Tested features manually, wrote user guides, and tracked project tasks in Paymo.',
    ],
  },
  {
    period: 'Apr 2023 to Jul 2026',
    company: 'Telkom University Surabaya',
    type: 'Part time',
    location: 'Surabaya, East Java',
    role: 'Academic Student Staff',
    detail: 'Developed web applications for student services and internal tools for academic staff while supporting daily campus operations.',
    highlights: [
      'Built the Student Service Center with Laravel, Vue.js, MySQL, and MongoDB. More than 2,000 students use it to send requests, ask academic questions, and file complaints.',
      'Replaced manual scheduling and administrative processes with internal tools. I also contributed to a queuing application for students visiting service desks.',
      'Set up a virtual private server, configured the environment, and managed deployments for internal applications.',
      'Scheduled video recording sessions for lecturers and served on academic event committees.',
    ],
  },
  {
    period: 'Jun 2025 to Aug 2025',
    company: 'PT Aptikma Teknologi Indonesia',
    type: 'Intern',
    location: 'Malang, East Java',
    role: 'Web Developer',
    detail: 'Worked on the Laravel backends of two AI products. One reads text from documents using optical character recognition (OCR). The other counts people in CCTV footage.',
    highlights: [
      'Implemented backend features and fixed issues in application logic and database integrations with MySQL and PostgreSQL.',
      'Adapted existing features to user requirements and worked with the development team to test changes and debug issues.',
    ],
  },
]
</script>

<template>
  <section id="experience" class="section experience-section">
    <div class="container">
      <div v-reveal class="section-heading"><span class="eyebrow">03 / Career</span><h2>Work <em>experience</em></h2></div>
      <article v-for="item in roles" :key="item.company" class="experience-item">
        <span class="experience-period">{{ item.period }}</span>
        <div class="experience-content">
          <div class="experience-company">{{ item.company }} <span>{{ item.type }} · {{ item.location }}</span></div>
          <h3>{{ item.role }}</h3>
          <p>{{ item.detail }}</p>
          <ul>
            <li v-for="highlight in item.highlights" :key="highlight">{{ highlight }}</li>
          </ul>
        </div>
      </article>
    </div>
  </section>
</template>
