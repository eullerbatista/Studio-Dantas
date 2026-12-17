<template>
  <!-- O input vem pelo slot para manter os estilos de quem usa; aqui só entra o botão do olho -->
  <div class="campo-senha">
    <slot :tipo="visivel ? 'text' : 'password'" />
    <button
      type="button"
      class="olho"
      :aria-label="visivel ? 'Ocultar senha' : 'Mostrar senha'"
      :aria-pressed="visivel"
      :title="visivel ? 'Ocultar senha' : 'Mostrar senha'"
      @click="visivel = !visivel"
    >
      <svg v-if="visivel" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M3 3l18 18" />
        <path d="M10.6 10.6a2 2 0 0 0 2.8 2.8" />
        <path d="M9.4 5.2A9.8 9.8 0 0 1 12 5c5 0 9 4.5 10 7a12.5 12.5 0 0 1-2.9 4.1" />
        <path d="M6.6 6.6C4.4 8 2.8 10.2 2 12c1 2.5 5 7 10 7a9.7 9.7 0 0 0 5.4-1.6" />
      </svg>
      <svg v-else viewBox="0 0 24 24" aria-hidden="true">
        <path d="M2 12c1-2.5 5-7 10-7s9 4.5 10 7c-1 2.5-5 7-10 7S3 14.5 2 12Z" />
        <circle cx="12" cy="12" r="3" />
      </svg>
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const visivel = ref(false)
</script>

<style scoped>
.campo-senha {
  position: relative;
}
/* Espaço para o texto não passar por baixo do botão */
.campo-senha :slotted(input) {
  padding-right: 3rem;
}
.olho {
  position: absolute;
  top: 50%;
  right: 0.3rem;
  transform: translateY(-50%);
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  padding: 0;
  border: none;
  border-radius: 50%;
  background: transparent;
  color: var(--texto-suave);
  cursor: pointer;
  transition: color 0.2s, background 0.2s;
}
.olho:hover {
  color: var(--dourado-escuro);
  background: var(--dourado-claro);
}
.olho svg {
  width: 20px;
  height: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}
</style>
