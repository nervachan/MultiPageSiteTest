<template>
  <footer class="app-footer">
    <div class="footer-inner">
      <p>&copy; {{ new Date().getFullYear() }} MultiPage. Built with Vue&nbsp;3.</p>
    </div>
  </footer>
</template>

<style scoped>
.app-footer {
  background-color: var(--color-background-soft);
  border-top: 1px solid var(--color-border);
  margin-top: auto;
}

.footer-inner {
  max-width: 960px;
  margin: 0 auto;
  padding: 1.5rem 1rem;
  text-align: center;
  font-size: 0.85rem;
  color: var(--color-text);
}
</style>
