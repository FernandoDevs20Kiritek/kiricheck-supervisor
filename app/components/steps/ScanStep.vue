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
}>()

defineEmits<{
  (event: 'back'): void
}>()
</script>
