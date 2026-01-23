<template>
  <div class="space-y-3">
    <div class="relative overflow-hidden rounded-2xl border border-slate-200 bg-slate-900">
      <video :ref="setVideoRef" class="h-64 w-full object-cover" muted playsinline></video>
      <div class="pointer-events-none absolute inset-0 flex items-center justify-center">
        <div class="h-40 w-28 rounded-full border-2 border-white/70"></div>
      </div>
      <div v-if="flash" class="absolute inset-0 bg-white/80"></div>
    </div>
    <div class="flex items-center justify-end">
      <button
        class="rounded-full bg-[#1c3cc4] px-4 py-2 text-xs font-semibold text-white"
        @click="$emit('capture')"
      >
        Tomar foto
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
  flash: boolean
}>()

defineEmits<{
  (event: 'capture'): void
  (event: 'back'): void
}>()
</script>
