<script setup lang="ts">
import DefaultLayout from '@/layouts/DefaultLayout.vue'
</script>

<template>
  <DefaultLayout>
    <section class="about">
      <h1>About this project</h1>
      <p>
        I set this up as a starting point for multi-page Vue apps. I kept running into projects
        where everything was dumped into one folder, so I wanted something cleaner that I could
        copy-paste into future builds.
      </p>

      <h2>What I used</h2>
      <ul>
        <li>Vue 3 — Composition API + <code>&lt;script setup&gt;</code></li>
        <li>Vue Router 4 — lazy-loaded routes</li>
        <li>TypeScript — because catching bugs early is nice</li>
        <li>Vite — fast dev server, fast builds</li>
      </ul>

      <h2>The whole point</h2>
      <p>
        Honestly just structure and clarity. I wanted a baseline where adding a new page is dead
        simple: make a file, add a route, done. No guesswork, no refactoring the whole app.
      </p>
    </section>
  </DefaultLayout>
</template>

<style scoped>
.about {
  padding: 2rem 0;
}

.about h1 {
  font-size: 2rem;
  color: var(--color-heading);
  margin-bottom: 1rem;
}

.about h2 {
  font-size: 1.25rem;
  color: var(--color-heading);
  margin-top: 2rem;
  margin-bottom: 0.5rem;
}

.about p {
  line-height: 1.7;
  max-width: 640px;
}

.about ul {
  list-style: disc;
  padding-left: 1.5rem;
  line-height: 1.8;
}
</style>
