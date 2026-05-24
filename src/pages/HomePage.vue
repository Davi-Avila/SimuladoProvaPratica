<template>
  <div>
    <h2 class="mb-4">Painel da Oficina</h2>

    <!--
      TODO: Exiba três cards lado a lado (use o grid do Bootstrap),
      um para cada status: 'Aguardando', 'Em andamento' e 'Concluído'.
      Cada card deve mostrar o nome do status e a quantidade de ordens
      naquele status, usando a função 'contarPorStatus'.
      https://getbootstrap.com/docs/5.3/layout/grid/#example
    -->
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import type { Ordem } from '@/interfaces/Ordem'

// TODO: Importe a função getOrdens do arquivo de serviços.

// Array reativo que armazenará as ordens recebidas da API.
const ordens = ref([] as Ordem[])

// TODO: Use onMounted para buscar as ordens da API assim que
// a página for carregada e armazená-las em ordens.value.
async function buscarOrdens() {

}

onMounted(buscarOrdens)

// TODO: Implemente a função que recebe um status como parâmetro
// e retorna a quantidade de ordens com aquele status.
function contarPorStatus(status: string): number {
  // IMPLEMENTE AQUI
  return 0
}
</script>