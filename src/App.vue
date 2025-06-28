<template>
  <div id="app" class="min-h-screen bg-main text-primary">
    <router-view />
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useTheme } from '@/composables/useTheme'
import { useLanguage } from '@/composables/useLanguage'

const { restoreTheme } = useTheme()
const { restoreLanguage } = useLanguage()

onMounted(() => {
  // 恢复主题和语言设置
  restoreTheme()
  restoreLanguage()
})
</script>

<style scoped>
#app {
  min-height: 100vh;
}
</style>
