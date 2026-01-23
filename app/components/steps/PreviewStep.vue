<template>
  <div class="space-y-3">
    <div class="rounded-2xl border border-slate-200 bg-slate-50 p-4 text-sm text-slate-700">
      <p class="font-semibold text-slate-900">{{ collaborator?.name }}</p>
      <p>ID: {{ collaborator?.id }}</p>
      <p>{{ collaborator?.department }} · {{ collaborator?.role }}</p>
      <p>Acción: {{ action }}</p>
    </div>
    <p v-if="submitError" class="text-xs text-rose-500">
      {{ submitError }}
    </p>
    <button
      class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-sm font-semibold text-slate-600"
      @click="$emit('rescan')"
    >
      Volver a escanear
    </button>
    <button
      class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white"
      @click="$emit('continue')"
    >
      Tomar foto
    </button>
  </div>
</template>

<script setup lang="ts">
import type { PropType } from 'vue'

type Collaborator = {
  name: string
  id: string
  department: string
  role: string
  expiresAt?: string
  phone?: string
}

defineProps({
  collaborator: {
    type: Object as PropType<Collaborator | null>,
    required: true,
  },
  action: {
    type: String as PropType<'entrada' | 'salida' | null>,
    required: true,
  },
  submitError: {
    type: String,
    required: true,
  },
})

defineEmits<{
  (event: 'rescan'): void
  (event: 'continue'): void
}>()
</script>
