<template>
  <div class="space-y-3">
    <div class="relative overflow-hidden rounded-2xl border border-slate-200 bg-slate-950/90">
      <video :ref="setVideoRef" class="h-56 w-full object-cover opacity-90" muted playsinline></video>
      <div class="pointer-events-none absolute inset-0 flex items-center justify-center">
        <div class="h-36 w-36 rounded-2xl border-2 border-white/70"></div>
      </div>
      <div class="absolute inset-x-8 top-1/2 h-[2px] animate-pulse bg-[#1c3cc4]"></div>
    </div>
    <p v-if="isLoading" class="text-xs font-semibold text-[#1c3cc4]">Buscando colaborador...</p>
    <p v-if="!qrDetectorSupported" class="text-xs text-slate-500">
      Escaneo automático no soportado en este navegador.
    </p>
    <p v-if="qrError" class="text-xs text-rose-500">{{ qrError }}</p>
    <div class="space-y-2 rounded-2xl border border-slate-200 bg-white p-3">
      <p class="text-xs text-slate-500">Si no se puede escanear, ingresa el teléfono manualmente.</p>
      <input
        class="w-full rounded-xl border border-slate-200 px-3 py-2 text-sm text-slate-700 outline-none focus:border-[#1c3cc4]"
        placeholder="Teléfono"
        :value="manualValue"
        @input="$emit('manual-change', ($event.target as HTMLInputElement).value)"
      />
      <button
        class="w-full rounded-xl bg-[#1c3cc4] px-4 py-2 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50"
        :disabled="!manualValue || isLoading"
        @click="$emit('manual-submit', manualValue)"
      >
        Continuar
      </button>
    </div>
    <button
      class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-sm font-semibold text-slate-600"
      @click="$emit('back')"
    >
      Volver
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  setVideoRef: (el: HTMLVideoElement | null) => void
  qrError: string
  qrDetectorSupported: boolean
  isLoading: boolean
  manualValue: string
}>()

defineEmits<{
  (event: 'back'): void
  (event: 'manual-change', value: string): void
  (event: 'manual-submit', value: string): void
}>()
</script>
