<script setup>
import { ref } from 'vue'
import { Bike, ChevronDown, ChevronUp, Eye, EyeOff, Lock, Moon, Sun, User } from '@lucide/vue'
import { useRouter, useRoute } from 'vue-router'
import { useAuthStore } from '../stores/auth'
import { useTemaStore } from '../stores/tema'

const auth = useAuthStore()
const tema = useTemaStore()
const router = useRouter()
const route = useRoute()

const username = ref('')
const password = ref('')
const erro = ref(null)
const carregando = ref(false)
const mostrarInfoTeste = ref(false)

const usuariosDeTeste = [
  { papel: 'Admin', usuario: 'admin', senha: 'admin123' },
  { papel: 'Padrão', usuario: 'padrao', senha: 'padrao123' }
]

const mostrarSenha = ref(false)

async function entrar() {
  erro.value = null
  carregando.value = true

  try {
    await auth.login(username.value, password.value)
    router.push(route.query.redirect || '/')
  } catch (e) {
    if (e.response?.status === 422) {
      erro.value = e.response.data.errors?.username?.[0] || 'Credenciais inválidas.'
    } else {
      erro.value = 'Não foi possível entrar. Tente novamente.'
    }
  } finally {
    carregando.value = false
  }
}
</script>

<template>
  <div class="login-page">
    <button
      class="login-tema-toggle"
      type="button"
      :aria-label="tema.tema === 'dark' ? 'Ativar tema claro' : 'Ativar tema escuro'"
      :title="tema.tema === 'dark' ? 'Ativar tema claro' : 'Ativar tema escuro'"
      @click="tema.alternar()"
    >
      <Sun v-if="tema.tema === 'dark'" :size="19" aria-hidden="true" />
      <Moon v-else :size="19" aria-hidden="true" />
    </button>
    <div
      class="w-[min(100%,920px)] grid grid-cols-2 rounded-[18px] overflow-hidden
        shadow-[0_22px_48px_var(--sombra-painel)] border border-[color:var(--cor-borda)]
        max-[860px]:grid-cols-1"
    >
      <div class="login-visual">
        <div class="login-visual-content">
          <Bike class="login-logo" :size="52" :stroke-width="1.6" aria-hidden="true" />
          <h1 class="login-visual-title">Bike Estoque</h1>
          <p class="login-visual-subtitle">
            Controle de produtos, categorias e movimentações de estoque num só lugar.
          </p>
        </div>
      </div>

      <form
        class="bg-[var(--cor-painel)] min-w-0 p-10 max-[520px]:p-5 flex flex-col justify-center"
        @submit.prevent="entrar"
      >
        <button
          class="login-badge"
          type="button"
          :aria-expanded="mostrarInfoTeste"
          popovertarget="usuarios-teste"
        >
          Versão de testes · {{ mostrarInfoTeste ? 'Ocultar usuários' : 'Ver usuários' }}
          <ChevronUp v-if="mostrarInfoTeste" :size="16" aria-hidden="true" />
          <ChevronDown v-else :size="16" aria-hidden="true" />
        </button>

        <div id="usuarios-teste" popover="auto" class="login-info-box"
          @toggle="mostrarInfoTeste = $event.newState === 'open'">
          <p>Nota: estes são usuários para testes que podem ser apagados a qualquer momento.</p>
          <table class="login-info-table">
            <thead>
              <tr>
                <th>Papel</th>
                <th>Usuário</th>
                <th>Senha</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="u in usuariosDeTeste" :key="u.usuario">
                <td>{{ u.papel }}</td>
                <td>{{ u.usuario }}</td>
                <td>{{ u.senha }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h2 class="login-title">Entrar</h2>
        <p class="login-subtitle">Acesse sua conta para continuar.</p>

        <div v-if="erro" role="alert" class="status-inline error">{{ erro }}</div>

        <div class="form-field">
          <label for="login-username">Usuário</label>
          <div class="login-input">
            <User :size="18" aria-hidden="true" />
            <input id="login-username" v-model="username" type="text" autocomplete="username" required />
          </div>
        </div>

        <div class="form-field">
          <label for="login-password">Senha</label>
          <div class="login-input">
            <Lock :size="18" aria-hidden="true" />
            <input id="login-password" v-model="password" :type="mostrarSenha ? 'text' : 'password'"
              autocomplete="current-password" required />
            <button type="button" class="login-senha-toggle" :aria-label="mostrarSenha ? 'Ocultar senha' : 'Mostrar senha'"
              @click="mostrarSenha = !mostrarSenha">
              <EyeOff v-if="mostrarSenha" :size="18" aria-hidden="true" />
              <Eye v-else :size="18" aria-hidden="true" />
            </button>
          </div>
        </div>

        <button class="button-primary login-button" type="submit" :disabled="carregando">
          {{ carregando ? 'Entrando...' : 'Entrar' }}
        </button>
      </form>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  position: relative;
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--cor-fundo);
  padding: 80px 16px;
}

.login-tema-toggle {
  position: absolute;
  top: 24px;
  right: 24px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  min-width: 0;
  padding: 0;
  border-radius: 9px;
  background: var(--cor-chip-fundo);
  border: 1px solid var(--cor-borda-forte);
  color: var(--cor-texto);
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.login-tema-toggle:hover {
  background: rgba(59, 130, 246, 0.12);
  border-color: rgba(96, 165, 250, 0.35);
  transform: translateY(-1px);
}

.login-visual {
  position: relative;
  overflow: hidden;
  min-height: 460px;
  background:
    radial-gradient(ellipse at top left, #1b3967, transparent 72%),
    radial-gradient(ellipse at bottom right, #10314b, transparent 65%),
    #0b1629;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: default;
}

.login-visual-content {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 2.5rem;
}

.login-logo {
  margin: 0 auto 12px;
  color: #93c5fd;
}

.login-visual-title {
  margin: 0 0 0.6rem;
  color: #f8fafc;
  font-size: 1.9rem;
  font-weight: 700;
}

.login-visual-subtitle {
  margin: 0 auto;
  max-width: 320px;
  color: #cbd5e1;
  line-height: 1.6;
}

.login-badge {
  anchor-name: --usuarios-teste;
  align-self: flex-start;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 16px;
  padding: 6px 0;
  background: transparent;
  color: var(--cor-link);
  font-size: 0.8125rem;
  cursor: pointer;
}

.login-badge:hover {
  text-decoration: underline;
  transform: none;
}
.login-info-box {
  position: fixed;
  inset: 0;
  margin: auto;
  width: min(340px, 100vw - 32px);
  height: fit-content;
  max-height: calc(100dvh - 32px);
  overflow: auto;
  padding: 12px;
  border-radius: 10px;
  background: var(--cor-fundo-alt);
  border: 1px solid var(--cor-borda-forte);
  box-shadow: 0 10px 28px var(--sombra-painel-forte);
}

@supports (top: anchor(bottom)) {
  .login-info-box {
    position-anchor: --usuarios-teste;
    inset: calc(anchor(bottom) + 4px) auto auto clamp(16px, anchor(left), 100vw - 356px);
    margin: 0;
    position-try-fallbacks: flip-block;
  }
}

.login-info-box p {
  margin: 0 0 6px;
  color: var(--cor-texto-medio);
  font-size: 0.85rem;
  line-height: 1.5;
}

.login-info-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.82rem;
}

.login-info-table th,
.login-info-table td {
  text-align: left;
  padding: 4px 6px;
  color: var(--cor-texto);
}

.login-info-table th {
  color: var(--cor-texto-fraco);
  font-weight: 600;
}

.login-info-table tr + tr td {
  border-top: 1px solid var(--cor-borda);
}

.login-title {
  margin: 0 0 0.4rem;
  color: var(--cor-texto-forte);
  font-size: 1.75rem;
  font-weight: 700;
  line-height: 1.2;
}

.login-subtitle {
  margin: 0 0 1.5rem;
  color: var(--cor-texto-fraco);
}

.form-field + .form-field { margin-top: 16px; }
.login-input { position: relative; }
.login-input > svg {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--cor-texto-fraco);
  pointer-events: none;
}
.login-input input {
  padding-left: 42px;
  border-radius: 9px;
  font-size: 1rem;
}
#login-password { padding-right: 48px; }
.login-senha-toggle {
  position: absolute;
  right: 2px;
  top: 50%;
  transform: translateY(-50%);
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  padding: 0;
  background: transparent;
  color: var(--cor-texto-fraco);
  cursor: pointer;
}
.login-senha-toggle:hover { color: var(--cor-link); }
.login-button {
  width: 100%;
  margin-top: 24px;
  border-radius: 9px;
}

@media (max-width: 860px) {
  .login-page { padding-bottom: 24px; }
  .login-visual { min-height: auto; }
  .login-visual-content { padding: 20px; }
  .login-logo { width: 36px; height: 36px; margin-bottom: 4px; }
  .login-visual-title { font-size: 1.4rem; margin: 0; }
  .login-visual-subtitle { display: none; }
  .login-info-table :is(th, td) { padding-inline: 3px; }
}
</style>
