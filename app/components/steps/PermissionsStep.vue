<template>
  <div class="space-y-3">
    <p v-if="message" class="rounded-2xl border border-rose-200 bg-rose-50 px-4 py-3 text-xs text-rose-600">
      {{ message }}
    </p>
    <button
      class="flex w-full items-center justify-between rounded-2xl border border-slate-200 bg-white px-4 py-4 text-left text-sm font-semibold text-slate-700"
      @click="$emit('request-camera')"
    >
      <span>Permitir camara</span>
      <span :class="cameraGranted ? 'text-[#1c3cc4]' : 'text-slate-400'">
        {{ cameraGranted ? 'Concedido' : 'Pendiente' }}
      </span>
    </button>
    <button
      class="flex w-full items-center justify-between rounded-2xl border border-slate-200 bg-white px-4 py-4 text-left text-sm font-semibold text-slate-700"
      @click="$emit('request-geo')"
    >
      <span>Permitir GPS</span>
      <span :class="geoGranted ? 'text-[#1c3cc4]' : 'text-slate-400'">
        {{ geoGranted ? 'Concedido' : 'Pendiente' }}
      </span>
    </button>
    <button
      class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50"
      :disabled="!cameraGranted || !geoGranted"
      @click="$emit('continue')"
    >
      Continuar
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{ cameraGranted: boolean; geoGranted: boolean; message: string }>()

defineEmits<{
  (event: 'request-camera'): void
  (event: 'request-geo'): void
  (event: 'continue'): void
}>()
</script>
