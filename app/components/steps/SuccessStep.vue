<template>
  <div class="space-y-3">
    <div class="text-center text-sm font-semibold text-[#1c3cc4]">Registro exitoso</div>
    <div class="rounded-2xl border border-slate-200 bg-white p-3">
      <img v-if="selfieDataUrl" :src="selfieDataUrl" alt="Foto" class="h-28 w-full rounded-xl object-cover" />
    </div>
    <button
      class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white"
      @click="$emit('restart')"
    >
      Registrar otro
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{ selfieDataUrl: string }>()

defineEmits<{
  (event: 'restart'): void
}>()
</script>
