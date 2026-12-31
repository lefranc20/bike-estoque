<script setup>
import { RouterView } from 'vue-router'
import DashboardSidebar from './components/DashboardSidebar.vue'
</script>

<template>
  <RouterView v-if="!$route.name || $route.meta.public" />
  <div v-else class="dashboard-layout">
    <DashboardSidebar />
    <main><RouterView /></main>
  </div>
</template>

<style scoped>
.dashboard-layout {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  background: var(--cor-fundo);
}
@media (max-width: 900px) {
  .dashboard-layout { grid-template-columns: 64px minmax(0, 1fr); }
}
</style>
