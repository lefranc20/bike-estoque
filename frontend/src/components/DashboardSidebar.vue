<script setup>
import { computed, ref, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

// Ícones da interface
import { Bike, PanelLeft, Ellipsis, LogOut, Sun, Moon } from '@lucide/vue'

// Ícones de navegação
import { LayoutDashboard, Package, ArrowRightLeft, ChartColumn } from '@lucide/vue'

import { useAuthStore } from '../stores/auth'
import { useTemaStore } from '../stores/tema'

const auth = useAuthStore()
const tema = useTemaStore()
const router = useRouter()

const botaoConta = ref(null)

const links = [
  { to: '/', nome: 'Dashboard', icon: LayoutDashboard },
  { to: '/produtos', nome: 'Produtos', icon: Package },
  { to: '/movimentacoes', nome: 'Movimentações', icon: ArrowRightLeft },
  { to: '/relatorios', nome: 'Relatórios', icon: ChartColumn }
]

async function sair() {
  await auth.logout()
  router.push('/login')
}

const telaPequena = window.matchMedia('(max-width: 900px)')
const recolhida = ref(telaPequena.matches)
const contaAberta = ref(false)
const nome = computed(() => auth.user?.name || auth.user?.username || 'Usuário')
const rotulo = computed(() => recolhida.value ? 'Expandir menu' : 'Recolher menu')

function fechar() {
  contaAberta.value = false
  if (telaPequena.matches) recolhida.value = true
}

function ajustarTela() {
  recolhida.value = telaPequena.matches
  contaAberta.value = false
}

telaPequena.addEventListener('change', ajustarTela)
onUnmounted(() => telaPequena.removeEventListener('change', ajustarTela))
</script>

<template>
  <aside class="sidebar" :class="{ recolhida }" @keydown.esc="fechar"
    @focusout="!$event.currentTarget.contains($event.relatedTarget) && fechar()">
    <div class="brand">
      <Bike v-if="!recolhida" aria-hidden="true" />
      <span v-if="!recolhida">Bike Estoque</span>
      <button :aria-label="rotulo" :title="rotulo" :aria-expanded="!recolhida"
        @click="recolhida = !recolhida; contaAberta = false">
        <PanelLeft aria-hidden="true" />
      </button>
    </div>
    <nav aria-label="Navegação principal">
      <RouterLink v-for="link in links" :key="link.to" :to="link.to"
        :aria-label="link.nome" :title="link.nome" @click="fechar">
        <component :is="link.icon" aria-hidden="true" />
        <span v-if="!recolhida">{{ link.nome }}</span>
      </RouterLink>
    </nav>
    <footer @focusout="!$event.currentTarget.contains($event.relatedTarget) && (contaAberta = false)">
      <button ref="botaoConta" aria-label="Opções da conta" :title="nome" :aria-expanded="contaAberta"
        @click="recolhida = false; contaAberta = !contaAberta">
        <span class="avatar">{{ nome.charAt(0).toUpperCase() }}</span>
        <template v-if="!recolhida">
          <span class="nome">{{ nome }}</span>
          <Ellipsis aria-hidden="true" />
        </template>
      </button>
      <div v-if="contaAberta" class="opcoes" @keydown.esc.stop="contaAberta = false; botaoConta.focus()">
        <button role="switch" :aria-checked="tema.tema === 'dark'" @click="tema.alternar()">
          <Moon v-if="tema.tema === 'dark'" aria-hidden="true" />
          <Sun v-else aria-hidden="true" />
          Tema escuro
          <span class="interruptor" aria-hidden="true"></span>
        </button>
        <button @click="sair"><LogOut aria-hidden="true" /> Sair</button>
      </div>
    </footer>
  </aside>
</template>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  z-index: 5;
  height: 100dvh;
  width: 215px;
  display: flex;
  flex-direction: column;
  padding: 10px 12px;
  background: var(--cor-fundo-alt);
  border-right: 1px solid var(--cor-borda);
  color: var(--cor-texto-medio);
  font-size: 14px;
}
.brand, a, button {
  display: flex;
  align-items: center;
  gap: 10px;
}
.brand {
  border-bottom: 1px solid var(--cor-borda);
  padding: 0 0 10px 8px;
  margin-bottom: 17px;
  color: var(--cor-texto-forte);
}
.brand span, a.router-link-exact-active span { font-weight: 600; }
svg {
  width: 17px;
  height: 17px;
  flex: none;
  color: var(--cor-texto-fraco);
  stroke: currentColor;
  stroke-width: 1.7;
  stroke-linecap: round;
  stroke-linejoin: round;
  fill: none;
}
.brand > svg { width: 23px; height: 21px; }
.brand > svg, .router-link-exact-active svg { color: var(--cor-link); }
a, button {
  width: 100%;
  min-height: 40px;
  background: transparent;
  color: inherit;
  padding: 4px 10px;
  border-radius: 6px;
  cursor: pointer;
}
.brand button { margin-left: auto; width: 36px; }
a:hover, button:hover { background: var(--cor-chip-fundo); transform: none; color: var(--cor-texto-forte); }
footer { position: relative; }
footer > button {
  outline: 1px solid var(--cor-borda-forte);
  outline-offset: -1px;
}
footer > button:hover,
footer > button[aria-expanded="true"] {
  outline-color: var(--cor-link);
}
footer > button:focus-visible {
  outline: 2px solid var(--cor-link);
  outline-offset: 2px;
}
.opcoes {
  background: var(--cor-fundo-alt);
  color: var(--cor-texto);
  border: 1px solid var(--cor-borda-forte);
  border-radius: 12px;
  box-shadow: 0 10px 32px var(--sombra-painel-forte);
}
.opcoes {
  position: absolute;
  bottom: 0;
  left: calc(100% + 20px);
  width: 204px;
  padding: 5px;
}
@media (max-width: 440px) {
  .opcoes { left: 0; bottom: calc(100% + 6px); width: 100%; }
}
@media (max-height: 380px) {
  .sidebar { overflow-y: auto; }
  .opcoes { position: fixed; left: min(222px, calc(100vw - 214px)); bottom: 10px; width: 204px; }
}
.interruptor {
  margin-left: auto;
  width: 32px;
  padding: 3px;
  border-radius: 12px;
  background: var(--cor-texto-fraco);
}
.interruptor::before {
  content: '';
  display: block;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--cor-fundo-alt);
}
[aria-checked="true"] .interruptor { background: var(--cor-link); }
[aria-checked="true"] .interruptor::before { transform: translateX(14px); }
a.router-link-exact-active, .avatar {
  background: light-dark(#e2e8f0, #1e293b);
  color-scheme: var(--esquema-cor);
  color: var(--cor-texto-forte);
}
footer { margin-top: auto; border-top: 1px solid var(--cor-borda); padding-top: 10px; }
.avatar { display: grid; place-items: center; flex: none; width: 26px; height: 26px; border-radius: 50%; font-size: 12px; }
.nome { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; margin-right: auto; }
.recolhida { width: 64px; padding-inline: 9px; }
.recolhida :is(a, button, .brand) { padding-inline: 0; justify-content: center; }
.recolhida .brand button { margin: 0; width: 100%; }
@media (pointer: coarse) {
  a, button { min-height: 44px; }
}
</style>
