<script setup lang="ts">
import DefaultLayout from '@/layouts/DefaultLayout.vue'
</script>

<template>
  <DefaultLayout>
    <section class="hero">
      <h1>Hey, I'm building stuff</h1>
      <p>
        This is a little multi-page site I put together with Vue 3 and Vite. Mostly wanted to nail
        down a folder structure I'd actually use on a real project — nothing fancy, just organized.
      </p>
    </section>

    <section class="features">
      <div class="card">
        <h2>🗂️ Folder structure that makes sense</h2>
        <p>
          Pages, layouts, components — all in their own folders. When I come back to this in three
          months I'll still know where everything is.
        </p>
      </div>
      <div class="card">
        <h2>⚡ Lazy-loaded routes</h2>
        <p>
          Each page only loads when you actually visit it. Set up with Vue Router so adding new
          pages is literally three steps.
        </p>
      </div>
      <div class="card">
        <h2>📱 Works on mobile too</h2>
        <p>
          Nothing crazy — just flexbox and a max-width container. Resize your browser and it won't
          fall apart.
        </p>
      </div>
    </section>
  </DefaultLayout>
</template>

<style scoped>
.hero {
  text-align: center;
  padding: 3rem 0 2rem;
}

.hero h1 {
  font-size: 2rem;
  color: var(--color-heading);
  margin-bottom: 1rem;
}

.hero p {
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.7;
}

.features {
  display: grid;
  gap: 1.5rem;
  padding: 2rem 0;
}

.card {
  background: var(--color-background-soft);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  padding: 1.5rem;
}

.card h2 {
  font-size: 1.15rem;
  color: var(--color-heading);
  margin-bottom: 0.5rem;
}

.card p {
  line-height: 1.6;
}

@media (min-width: 640px) {
  .features {
    grid-template-columns: repeat(3, 1fr);
  }

  .hero h1 {
    font-size: 2.5rem;
  }
}
</style>
