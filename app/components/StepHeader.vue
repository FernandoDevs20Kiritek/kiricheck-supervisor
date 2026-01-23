<template>
  <header class="space-y-2 text-center">
    <img src="/logo.png" alt="KiriCheck" class="mx-auto h-16 w-auto" />
    <h1 class="text-2xl font-semibold text-slate-900">{{ title }}</h1>
    <p class="text-sm text-slate-600">{{ subtitle }}</p>
  </header>
</template>

<script setup lang="ts">
defineProps<{ title: string; subtitle: string }>()
</script>
