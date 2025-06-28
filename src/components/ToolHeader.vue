<template>
  <div class="tool-header mb-6">
    <div class="text-center">
      <h1 class="text-2xl font-bold text-primary mb-2">{{ title }}</h1>
      <p class="text-secondary text-sm max-w-2xl mx-auto">{{ description }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  title: string
  description?: string
}

defineProps<Props>()
</script>

<style scoped>
.tool-header {
  padding: 1rem 0;
}
</style> 