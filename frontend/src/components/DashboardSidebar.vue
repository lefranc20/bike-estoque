<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'
import { useTemaStore } from '../stores/tema'

const auth = useAuthStore()
const tema = useTemaStore()
const router = useRouter()

const tituloTema = computed(() => tema.tema === 'dark' ? 'Ativar tema claro' : 'Ativar tema escuro')

const links = [
  { to: '/', nome: 'Dashboard', icon: 'M3 3h7v7H3z M14 3h7v7h-7z M3 14h7v7H3z M14 14h7v7h-7z' },
  { to: '/produtos', nome: 'Produtos', icon: 'M12 2 3 7v10l9 5 9-5V7z M3 7l9 5 9-5 M12 12v10 M7.5 4.5l9 5' },
  { to: '/movimentacoes', nome: 'Movimentações', icon: 'M3 7h18l-5-5 M21 17H3l5 5' },
  { to: '/relatorios', nome: 'Relatórios', icon: 'M4 3v18h17 M9 16v-5 M14 16V5 M19 16V9' }
]

async function sair() {
  await auth.logout()
  router.push('/login')
}
</script>

<template>
  <aside class="sidebar">
    <div class="brand">
      <svg viewBox="0 0 32 24" aria-hidden="true">
        <circle cx="6" cy="16" r="5"/><circle cx="26" cy="16" r="5"/>
        <path d="M6 16l6-10 5 10H6m11 0 6-10H12m-3-3h4m-2 0 1 3m14 10L22 2h-4"/>
      </svg>
      <span>Bike Estoque</span>
    </div>
    <nav class="dashboard-actions" aria-label="Navegação principal">
      <RouterLink v-for="link in links" :key="link.to" :to="link.to"
        :aria-label="link.nome" :title="link.nome">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="link.icon" /></svg>
        <span>{{ link.nome }}</span>
      </RouterLink>
    </nav>
    <div class="actions">
      <button
        class="w-11 h-11 p-0
          rounded-full bg-[var(--cor-chip-fundo)] border border-[color:var(--cor-borda-forte)]
          text-[color:var(--cor-texto)] text-[1.2rem] cursor-pointer transition-all duration-200
          hover:bg-[rgba(59,130,246,0.12)] hover:border-[rgba(96,165,250,0.35)] hover:-translate-y-px"
        type="button"
        :aria-label="tituloTema"
        :title="tituloTema"
        @click="tema.alternar()"
      >
        {{ tema.tema === 'dark' ? '☀️' : '🌙' }}
      </button>
      <button
        class="px-[1.2rem] py-[0.8rem] rounded-full bg-[rgba(239,68,68,0.12)]
          border border-[rgba(248,113,113,0.4)] text-[color:var(--cor-erro-texto)] font-[inherit]
          text-[0.9375rem] leading-6 font-semibold cursor-pointer transition-all duration-200
          hover:bg-[rgba(239,68,68,0.22)] hover:border-[rgba(248,113,113,0.6)]"
        type="button"
        aria-label="Sair" title="Sair"
        @click="sair"
      >
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M10 3H4v18h6 M9 12h12l-5-5 M21 12l-5 5"/></svg>
        <span>Sair</span>
      </button>
    </div>
  </aside>
</template>

<style scoped>
@reference 'tailwindcss';

.dashboard-actions a {
  @apply inline-flex items-center gap-3 px-[1.2rem] py-[0.8rem] rounded-full
    bg-[var(--cor-chip-fundo)] border border-[color:var(--cor-borda-forte)] text-[color:var(--cor-texto)]
    no-underline font-semibold transition-colors duration-200;
}

.dashboard-actions a:hover {
  @apply bg-[rgba(59,130,246,0.12)] border-[rgba(96,165,250,0.35)];
}

.dashboard-actions a.router-link-exact-active {
  @apply bg-[rgba(37,99,235,0.24)] border-[rgba(96,165,250,0.5)] text-[color:var(--cor-link)];
}

.sidebar {
  position: sticky;
  top: 0;
  height: 100dvh;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding: 3.6rem 1rem 1.5rem;
  background: var(--cor-painel-gradiente);
  border-right: 1px solid var(--cor-borda);
}
.brand, .actions, .actions button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: .75rem;
}
.brand { font-size: 1.2rem; font-weight: 700; color: var(--cor-texto-forte); }
svg { width: 20px; height: 20px; flex: none; stroke: currentColor; fill: none; stroke-width: 1.8; stroke-linejoin: round; stroke-linecap: round; }
.brand svg { width: 32px; height: 28px; color: var(--cor-acento-azul); }
.dashboard-actions { display: grid; gap: .85rem; }
.actions { margin-top: auto; border-top: 1px solid var(--cor-borda); padding-top: 1.25rem; }
@media (max-width: 1200px) {
  .sidebar { padding: 1.5rem 0; gap: 1.5rem; align-items: center; }
  .sidebar span { display: none; }
  .actions { flex-direction: column; }
  .dashboard-actions a, .actions button { width: 44px; height: 44px; padding: 0; justify-content: center; }
}
</style>
