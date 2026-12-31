<script setup>
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()

defineProps({
  eyebrow: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  subtitle: {
    type: String,
    required: true
  }
})
</script>

<template>
  <header class="max-w-[900px] mb-[var(--espaco-painel)]">
    <p class="inline-flex items-center gap-[0.6rem] mb-[0.8rem] text-[0.72rem] tracking-[0.08em] uppercase text-[color:var(--cor-link)] opacity-90">
      <span>{{ eyebrow }}</span>
      <span class="opacity-50">•</span>
      <span class="max-[761px]:hidden">Desktop</span>
      <span class="min-[761px]:hidden">Mobile</span>
      <template v-if="auth.user">
        <span class="opacity-50">•</span>
        <span>{{ auth.user.name }}</span>
      </template>
    </p>
    <h1 class="font-bold text-[clamp(2.3rem,3vw,3rem)] text-[color:var(--cor-texto-forte)] leading-[1.1]">
      {{ title }}
    </h1>
    <p class="mt-[0.8rem] text-[color:var(--cor-texto-medio)] text-[1.05rem] leading-[1.7]">
      {{ subtitle }}
    </p>
  </header>
</template>
