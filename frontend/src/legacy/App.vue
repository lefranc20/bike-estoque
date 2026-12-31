<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <RouterView v-slot="{ Component, route }">
    <Transition name="route-fade" mode="out-in">
      <component :is="Component" :key="route.path" />
    </Transition>
  </RouterView>
</template>

<style>
@reference "tailwindcss";

.route-fade-enter-active,
.route-fade-leave-active {
  transition: opacity 0.22s ease, transform 0.22s ease;
}

.route-fade-enter-from,
.route-fade-leave-to {
  @apply opacity-0;
  /* mantido como propriedade normal (não translate-y-*): a utilitária de translate
     do Tailwind anima via "translate", mas a transição acima escuta "transform". */
  transform: translateY(10px);
}
</style>
