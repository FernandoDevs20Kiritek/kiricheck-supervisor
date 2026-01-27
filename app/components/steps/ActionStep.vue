<template>
  <div class="space-y-3">
    <p v-if="permissionMessage" class="rounded-2xl border border-rose-200 bg-rose-50 px-4 py-3 text-xs text-rose-600">
      {{ permissionMessage }}
    </p>
    <button
      class="w-full rounded-2xl border px-4 py-4 text-sm font-semibold disabled:cursor-not-allowed disabled:opacity-50"
      :class="
        action === 'entrada'
          ? 'border-[#1c3cc4] bg-[#1c3cc4] text-white'
          : 'border-[#1c3cc4] bg-white text-[#1c3cc4]'
      "
      :disabled="disabled"
      :aria-disabled="disabled"
      @click="$emit('select-action', 'entrada')"
    >
      Entrada
    </button>
    <button
      class="w-full rounded-2xl border px-4 py-4 text-sm font-semibold disabled:cursor-not-allowed disabled:opacity-50"
      :class="
        action === 'salida'
          ? 'border-[#1c3cc4] bg-[#1c3cc4] text-white'
          : 'border-[#1c3cc4] bg-white text-[#1c3cc4]'
      "
      :disabled="disabled"
      :aria-disabled="disabled"
      @click="$emit('select-action', 'salida')"
    >
      Salida
    </button>
    <button
      class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50"
      :disabled="!action || disabled"
      @click="$emit('continue')"
    >
      Continuar
    </button>
  </div>
</template>

<script setup lang="ts">
defineProps<{ action: 'entrada' | 'salida' | null; disabled: boolean; permissionMessage: string }>()

defineEmits<{
  (event: 'select-action', value: 'entrada' | 'salida'): void
  (event: 'continue'): void
}>()
</script>
