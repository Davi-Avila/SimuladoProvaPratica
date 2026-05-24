<template>
  <!--
    TODO: Monte um card Bootstrap que exiba as seguintes informações
    da ordem recebida pela prop:
      - Placa e modelo do veículo
      - Descrição do serviço
      - Status (utilize o componente StatusBadge)
      - Data de abertura (utilize a função formatarData)
      - Botão "Ver detalhes" que navegue para /ordens/:id via RouterLink
    https://getbootstrap.com/docs/5.3/components/card/#about
  -->
</template>

<script setup lang="ts">
import StatusBadge from './StatusBadge.vue'
import type { OrdemDetalhes } from '@/interfaces/Ordem'

// TODO: Declare a prop 'ordem' do tipo OrdemDetalhes usando defineProps.
// https://vuejs.org/api/sfc-script-setup.html#type-only-props-emit-declarations
const props = defineProps()

// TODO: Implemente a função que converte a data
// do formato AAAA-MM-DD para DD/MM/AAAA.
function formatarData(data: string): string {
  // IMPLEMENTE AQUI
  return ''
}
</script>