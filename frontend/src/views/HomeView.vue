<script setup>
import { ref, computed, onMounted } from 'vue'
import api from '../services/api'
import DashboardHeader from '../components/DashboardHeader.vue'
import MovementChart from '../components/MovementChart.vue'

const totalProdutos = ref(0)
const totalCategorias = ref(0)
const valorTotal = ref(0)
const produtosAbaixoDoMinimo = ref([])
const mostrarProdutosAbaixoDoMinimo = ref(false)
const carregando = ref(true)
const erro = ref(null)
const sucessoVisivel = ref(false)

const valorTotalFormatado = computed(() => {
  return new Intl.NumberFormat('pt-BR', {
    style: 'currency',
    currency: 'BRL',
    minimumFractionDigits: 2,
  }).format(valorTotal.value || 0)
})

const periodosGrafico = [
  { chave: '7d', label: '7 dias', granularidade: 'dia', quantidade: 7 },
  { chave: '14d', label: '14 dias', granularidade: 'dia', quantidade: 14 },
  { chave: '30d', label: '30 dias', granularidade: 'dia', quantidade: 30 },
  { chave: '6m', label: '6 meses', granularidade: 'mes', quantidade: 6 },
  { chave: '12m', label: '12 meses', granularidade: 'mes', quantidade: 12 },
  { chave: '5a', label: '5 anos', granularidade: 'ano', quantidade: 5 }
]

const LIMITES_GRANULARIDADE = { dia: 90, mes: 36, ano: 10 }

const periodoSelecionado = ref('14d')
const personalizado = ref({ granularidade: 'dia', quantidade: 14 })
const movimentacoesPorPeriodo = ref([])
const granularidadeAtual = ref('dia')

const limitePersonalizado = computed(() => LIMITES_GRANULARIDADE[personalizado.value.granularidade])

function aoTrocarPeriodo() {
  if (periodoSelecionado.value !== 'personalizado') {
    carregarGrafico()
  }
}

async function carregarGrafico() {
  let granularidade
  let quantidade

  if (periodoSelecionado.value === 'personalizado') {
    granularidade = personalizado.value.granularidade
    quantidade = Math.min(Math.max(1, personalizado.value.quantidade || 1), limitePersonalizado.value)
  } else {
    const periodo = periodosGrafico.find((p) => p.chave === periodoSelecionado.value)
    granularidade = periodo.granularidade
    quantidade = periodo.quantidade
  }

  try {
    const resposta = await api.get('/dashboard/movimentacoes-por-periodo', {
      params: { granularidade, quantidade }
    })
    movimentacoesPorPeriodo.value = resposta.data
    granularidadeAtual.value = granularidade
  } catch (e) {
    console.error(e)
  }
}

const mouseX = ref(0.5)
const mouseY = ref(0.5)

function onMouseMove(evento) {
  const rect = evento.currentTarget.getBoundingClientRect()
  mouseX.value = (evento.clientX - rect.left) / rect.width
  mouseY.value = (evento.clientY - rect.top) / rect.height
}

function onMouseLeave() {
  mouseX.value = 0.5
  mouseY.value = 0.5
}

function parallax(profundidade) {
  const dx = (mouseX.value - 0.5) * 90 * profundidade
  const dy = (mouseY.value - 0.5) * 50 * profundidade
  return { transform: `translate(${dx}px, ${dy}px)` }
}

onMounted(async () => {
  carregarGrafico()

  try {
    const resposta = await api.get('/dashboard')
    totalProdutos.value = resposta.data.total_produtos
    totalCategorias.value = resposta.data.total_categorias
    valorTotal.value = resposta.data.valor_total_estoque
    produtosAbaixoDoMinimo.value = resposta.data.produtos_abaixo_do_minimo
    sucessoVisivel.value = true
    setTimeout(() => {
      sucessoVisivel.value = false
    }, 5000)
  } catch (e) {
    erro.value = 'Não foi possível resgatar os dados. Por favor, tente novamente mais tarde.'
    console.error(e)
  } finally {
    carregando.value = false
  }
})
</script>

<template>
  <div
    class="dashboard-page"
    @mousemove="onMouseMove"
    @mouseleave="onMouseLeave"
  >
    <DashboardHeader
      eyebrow="Visão geral"
      title="Controle de Estoque"
      subtitle="Visualize os principais indicadores do estoque em um painel estável e claro, em qualquer dispositivo."
    />

    <div class="dashboard-hero">
      <div class="blob-wrap" :style="parallax(0.6)">
        <div class="blob blob-a"></div>
      </div>
      <div class="blob-wrap" :style="parallax(1.2)">
        <div class="blob blob-b"></div>
      </div>

      <div class="dashboard-hero-content">
        <p class="card-label">Valor Total em Estoque</p>
        <p class="card-value">{{ valorTotalFormatado }}</p>
      </div>
    </div>

    <div class="dashboard-grid">
      <div class="dashboard-card">
        <p class="card-label">Total de Produtos</p>
        <p class="card-value">{{ totalProdutos }}</p>
      </div>
      <div class="dashboard-card">
        <p class="card-label">Total de Categorias</p>
        <p class="card-value">{{ totalCategorias }}</p>
      </div>
      <div class="dashboard-card">
        <p class="card-label">Produtos com estoque abaixo do mínimo</p>
        <p class="card-value">{{ produtosAbaixoDoMinimo.length }}</p>
        <button class="button-secondary" @click="mostrarProdutosAbaixoDoMinimo = !mostrarProdutosAbaixoDoMinimo">
          {{ mostrarProdutosAbaixoDoMinimo ? 'Ocultar lista' : 'Ver produtos' }}
        </button>
      </div>
    </div>

    <div class="dashboard-status movement-chart-panel">
      <div class="movement-chart-header">
        <h3 class="movement-chart-title">Movimentações</h3>
        <select v-model="periodoSelecionado" class="movement-chart-select" @change="aoTrocarPeriodo">
          <option v-for="periodo in periodosGrafico" :key="periodo.chave" :value="periodo.chave">
            {{ periodo.label }}
          </option>
          <option value="personalizado">Personalizado…</option>
        </select>
      </div>

      <div v-if="periodoSelecionado === 'personalizado'" class="movement-chart-custom">
        <input
          v-model.number="personalizado.quantidade"
          type="number"
          min="1"
          :max="limitePersonalizado"
          class="movement-chart-custom-input"
        />
        <select v-model="personalizado.granularidade" class="movement-chart-custom-select">
          <option value="dia">dias</option>
          <option value="mes">meses</option>
          <option value="ano">anos</option>
        </select>
        <button type="button" class="button-secondary movement-chart-custom-apply" @click="carregarGrafico">
          Aplicar
        </button>
      </div>

      <MovementChart :dados="movimentacoesPorPeriodo" :granularidade="granularidadeAtual" />
    </div>

    <Transition name="panel-expand">
      <div v-if="mostrarProdutosAbaixoDoMinimo" class="dashboard-status alert-panel">
        <h3 class="alert-panel-title">
          <span class="alert-icon">!</span> Produtos abaixo do mínimo
        </h3>
        <div v-if="produtosAbaixoDoMinimo.length" class="table-card">
          <table>
            <thead>
              <tr>
                <th>Produto</th>
                <th class="numeric">Estoque</th>
                <th class="numeric">Mínimo</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="produto in produtosAbaixoDoMinimo" :key="produto.id">
                <td>{{ produto.nome }}</td>
                <td class="numeric">{{ produto.quantidade }}</td>
                <td class="numeric">{{ produto.estoque_minimo }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p v-else class="status-summary">Nenhum produto está abaixo do mínimo.</p>
      </div>
    </Transition>

    <div
      v-if="carregando || erro || sucessoVisivel"
      class="dashboard-status"
      :class="{ 'status-success-container': sucessoVisivel && !carregando && !erro }"
    >
      <div v-if="carregando" class="status-message">Carregando...</div>
      <div v-else-if="erro" class="status-error">{{ erro }}</div>
      <div v-else class="status-summary status-success">Dados carregados com sucesso.</div>
    </div>
  </div>
</template>

<style scoped>
.dashboard-hero {
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #1d9bf0 0%, #0ea5e9 18%, #3b82f6 100%);
  border-radius: 22px;
  box-shadow: 0 22px 48px rgba(37, 99, 235, 0.24);
  padding: 2rem 2.2rem;
  margin-bottom: 1.8rem;
}

.blob-wrap {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transition: transform 0.35s ease-out;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(55px);
  opacity: 0.45;
  animation: float ease-in-out infinite;
}

.blob-a {
  width: 200px;
  height: 200px;
  top: -120px;
  left: 15%;
  background: #ffffff;
  animation-duration: 10s;
}

.blob-b {
  width: 200px;
  height: 200px;
  bottom: -120px;
  right: 8%;
  background: #f472b6;
  animation-duration: 13s;
  animation-delay: -5s;
}

@keyframes float {
  0%, 100% {
    transform: translate(0, 0) scale(1);
  }
  50% {
    transform: translate(16px, -12px) scale(1.08);
  }
}

.dashboard-hero-content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.dashboard-hero .card-label,
.dashboard-hero .card-value {
  color: #f8fbff;
}

.dashboard-hero .card-value {
  font-size: clamp(2.4rem, 4.5vw, 3.6rem);
}

.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.8rem;
  margin-bottom: 1.6rem;
  align-items: stretch;
}

.dashboard-card {
  background: var(--cor-painel);
  border: 1px solid var(--cor-borda);
  border-radius: 22px;
  box-shadow: 0 18px 40px var(--sombra-painel);
  padding: 1.8rem 1.9rem;
  display: flex;
  flex-direction: column;
  transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}

.dashboard-card .card-label {
  margin: 0 0 0.9rem;
  font-size: 0.8rem;
  letter-spacing: 0.13em;
  text-transform: uppercase;
  color: var(--cor-texto-medio);
  opacity: 0.9;
}

.dashboard-card .card-value {
  margin: 0;
  font-size: clamp(2rem, 2.6vw, 2.6rem);
  font-weight: 700;
  color: var(--cor-texto-forte);
  line-height: 1;
}

.dashboard-card:hover {
  transform: translateY(-4px);
  border-color: rgba(147, 197, 253, 0.35);
  box-shadow: 0 24px 60px var(--sombra-painel-forte);
}

.dashboard-card .button-secondary {
  align-self: flex-start;
  margin-top: 1.2rem;
  min-width: 140px;
  padding: 0.7rem 1rem;
  border: 1px solid var(--cor-borda-forte);
  border-radius: 12px;
  background: var(--cor-chip-fundo);
  color: var(--cor-texto);
  font-weight: 600;
  cursor: pointer;
}

@media (max-width: 900px) {
  .dashboard-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 620px) {
  .dashboard-hero {
    padding: 1.5rem 1.5rem;
  }

  .dashboard-grid {
    grid-template-columns: 1fr;
  }
}

.dashboard-status {
  width: 100%;
  padding: 1.2rem 1.25rem;
  border-radius: 18px;
  border: 1px solid var(--cor-borda);
  background: var(--cor-painel);
  color: var(--cor-texto-medio);
  margin-top: 0.8rem;
}

.status-summary {
  margin: 0;
  color: var(--cor-texto-medio);
  line-height: 1.6;
}

.movement-chart-panel {
  margin-bottom: 1.6rem;
}

.movement-chart-panel:last-child {
  margin-bottom: 0;
}

@media (min-width: 901px) {
  .dashboard-hero,
  .dashboard-grid {
    margin-bottom: var(--espaco-painel);
  }

  .dashboard-hero,
  .dashboard-card {
    padding: var(--espaco-painel) clamp(18px, 2vw, 32px);
  }

  .dashboard-hero .card-value {
    line-height: 1.15;
  }

  .dashboard-grid {
    gap: var(--espaco-painel);
  }

  .dashboard-card .button-secondary {
    margin-top: 0.75rem;
  }
}

.movement-chart-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem 1rem;
  margin-bottom: 1.1rem;
}

.movement-chart-title {
  margin: 0;
  color: var(--cor-texto-forte);
  font-size: 1rem;
  font-weight: 700;
}

.movement-chart-select {
  padding: 0.4rem 0.7rem;
  border-radius: 10px;
  font-size: 0.8rem;
}

.movement-chart-custom {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 1.1rem;
}

.movement-chart-custom-input {
  width: 5rem;
  min-width: 0;
  padding: 0.4rem 0.6rem;
  border-radius: 10px;
  font-size: 0.8rem;
}

.movement-chart-custom-select {
  padding: 0.4rem 0.7rem;
  border-radius: 10px;
  font-size: 0.8rem;
}

.movement-chart-custom-apply {
  padding: 0.4rem 0.9rem;
  font-size: 0.8rem;
  min-width: 0;
}

.alert-panel {
  border-color: rgba(248, 113, 113, 0.28);
  background: rgba(127, 29, 29, 0.14);
}

.alert-panel-title {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin: 0 0 1rem;
  color: var(--cor-erro-texto);
  font-size: 1rem;
  font-weight: 700;
}

.alert-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.5rem;
  height: 1.5rem;
  flex-shrink: 0;
  border-radius: 50%;
  background: rgba(248, 113, 113, 0.18);
  color: #f87171;
  font-size: 0.85rem;
  font-weight: 800;
}

.alert-panel .table-card {
  background: rgba(15, 23, 42, 0.6);
}

.status-message,
.status-error {
  margin: 0;
}

.status-error {
  color: var(--cor-erro-texto);
}

.status-success {
  color: var(--cor-sucesso-texto);
}

.status-success-container {
  animation: fade-out 5s ease forwards;
}

@keyframes fade-out {
  from {
    opacity: 1;
  }

  to {
    opacity: 0;
  }
}
</style>
