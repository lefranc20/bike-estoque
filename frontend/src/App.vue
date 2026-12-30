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
  grid-template-columns: 244px minmax(0, 1fr);
  background: var(--cor-fundo);
}
@media (max-width: 1200px) {
  .dashboard-layout { grid-template-columns: 68px minmax(0, 1fr); }
}
@media (max-width: 600px) {
  .dashboard-layout { grid-template-columns: 56px minmax(0, 1fr); }
}
</style>
