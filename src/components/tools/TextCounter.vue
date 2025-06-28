<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="clearText"
          :disabled="!text.trim()"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'trash']" class="mr-2" />
          {{ t('tools.text_counter.clear') }}
        </button>
        
        <button
          @click="pasteFromClipboard"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'clipboard']" class="mr-2" />
          {{ t('tools.text_counter.paste') }}
        </button>
        
        <button
          @click="loadSample"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'file-alt']" class="mr-2" />
          {{ t('tools.text_counter.sample') }}
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 文本输入区域 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.text_counter.text_input') }}</h3>
        <textarea
          v-model="text"
          :placeholder="t('tools.text_counter.placeholder')"
          class="textarea-field"
          style="height: 400px; resize: vertical;"
          @input="handleTextChange"
        />
      </div>

      <!-- 统计结果区域 -->
      <div class="space-y-4">
        <!-- 基础统计 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.text_counter.basic_stats') }}</h3>
          <div class="grid grid-cols-2 gap-4">
            <div class="stat-item">
              <div class="stat-value">{{ stats.characters }}</div>
              <div class="stat-label">{{ t('tools.text_counter.characters') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">{{ stats.charactersNoSpaces }}</div>
              <div class="stat-label">{{ t('tools.text_counter.characters_no_spaces') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">{{ stats.words }}</div>
              <div class="stat-label">{{ t('tools.text_counter.words') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">{{ stats.lines }}</div>
              <div class="stat-label">{{ t('tools.text_counter.lines') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">{{ stats.paragraphs }}</div>
              <div class="stat-label">{{ t('tools.text_counter.paragraphs') }}</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">{{ stats.sentences }}</div>
              <div class="stat-label">{{ t('tools.text_counter.sentences') }}</div>
            </div>
          </div>
        </div>

        <!-- 字符类型统计 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.text_counter.character_types') }}</h3>
          <div class="space-y-3">
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.letters') }}:</span>
              <span class="text-primary font-medium">{{ stats.letters }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.numbers') }}:</span>
              <span class="text-primary font-medium">{{ stats.numbers }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.spaces') }}:</span>
              <span class="text-primary font-medium">{{ stats.spaces }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.punctuation') }}:</span>
              <span class="text-primary font-medium">{{ stats.punctuation }}</span>
            </div>
          </div>
        </div>

        <!-- 阅读时间估算 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.text_counter.reading_time') }}</h3>
          <div class="space-y-3">
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.slow_reading') }} (200 WPM):</span>
              <span class="text-primary font-medium">{{ readingTime.slow }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.normal_reading') }} (250 WPM):</span>
              <span class="text-primary font-medium">{{ readingTime.normal }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.text_counter.fast_reading') }} (300 WPM):</span>
              <span class="text-primary font-medium">{{ readingTime.fast }}</span>
            </div>
          </div>
        </div>

        <!-- 最常用单词 -->
        <div v-if="topWords.length > 0" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.text_counter.top_words') }}</h3>
          <div class="space-y-2">
            <div 
              v-for="(word, index) in topWords.slice(0, 10)" 
              :key="word.word"
              class="flex justify-between items-center"
            >
              <span class="text-secondary">
                {{ index + 1 }}. {{ word.word }}
              </span>
              <span class="text-primary font-medium">{{ word.count }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useLanguage } from '@/composables/useLanguage'

const { t } = useLanguage()

// 响应式状态
const text = ref('')

// 基础统计计算
const stats = computed(() => {
  const content = text.value

  // 字符数
  const characters = content.length
  
  // 不含空格的字符数
  const charactersNoSpaces = content.replace(/\s/g, '').length
  
  // 单词数
  const words = content.trim() === '' ? 0 : content.trim().split(/\s+/).length
  
  // 行数
  const lines = content === '' ? 0 : content.split('\n').length
  
  // 段落数
  const paragraphs = content.trim() === '' ? 0 : 
    content.trim().split(/\n\s*\n/).filter(p => p.trim() !== '').length
  
  // 句子数
  const sentences = content.trim() === '' ? 0 : 
    content.split(/[.!?]+/).filter(s => s.trim() !== '').length

  // 字母数
  const letters = (content.match(/[a-zA-Z\u4e00-\u9fa5]/g) || []).length
  
  // 数字数
  const numbers = (content.match(/\d/g) || []).length
  
  // 空格数
  const spaces = (content.match(/\s/g) || []).length
  
  // 标点符号数
  const punctuation = (content.match(/[^\w\s\u4e00-\u9fa5]/g) || []).length

  return {
    characters,
    charactersNoSpaces,
    words,
    lines,
    paragraphs,
    sentences,
    letters,
    numbers,
    spaces,
    punctuation
  }
})

// 阅读时间估算
const readingTime = computed(() => {
  const words = stats.value.words
  
  const formatTime = (minutes: number) => {
    if (minutes < 1) {
      return '< 1 分钟'
    } else if (minutes < 60) {
      return `${Math.round(minutes)} 分钟`
    } else {
      const hours = Math.floor(minutes / 60)
      const mins = Math.round(minutes % 60)
      return `${hours} 小时 ${mins} 分钟`
    }
  }

  return {
    slow: formatTime(words / 200),
    normal: formatTime(words / 250),
    fast: formatTime(words / 300)
  }
})

// 最常用单词
const topWords = computed(() => {
  if (!text.value.trim()) return []
  
  // 提取单词并统计频率
  const words = text.value
    .toLowerCase()
    .replace(/[^\w\s\u4e00-\u9fa5]/g, '')
    .split(/\s+/)
    .filter(word => word.length > 2) // 过滤掉过短的单词

  const wordCount = new Map<string, number>()
  
  words.forEach(word => {
    wordCount.set(word, (wordCount.get(word) || 0) + 1)
  })
  
  // 转换为数组并排序
  return Array.from(wordCount.entries())
    .map(([word, count]) => ({ word, count }))
    .sort((a, b) => b.count - a.count)
})

// 清除文本
const clearText = () => {
  text.value = ''
}

// 从剪贴板粘贴
const pasteFromClipboard = async () => {
  try {
    const clipText = await navigator.clipboard.readText()
    text.value = clipText
  } catch (error) {
    console.error('粘贴失败:', error)
  }
}

// 加载示例文本
const loadSample = () => {
  text.value = `这是一个文本统计工具的示例文本。
它可以帮助您统计文本的各种信息，包括字符数、单词数、行数等。

这个工具支持中文和英文文本的统计。它会计算：
- 总字符数和不含空格的字符数
- 单词数和行数
- 段落数和句子数
- 不同类型字符的统计
- 预估的阅读时间

您可以将任何文本粘贴到输入框中，工具会实时更新统计结果。
这对于写作、编辑和内容创作非常有用。

This is a bilingual text counter tool. It supports both Chinese and English text analysis.
The tool provides comprehensive statistics including character count, word count, reading time estimation, and more.`
}

// 处理文本变化
const handleTextChange = () => {
  // 可以在这里添加实时处理逻辑
}
</script>

<style scoped>
.stat-item {
  @apply text-center p-3 bg-block rounded-lg;
}

.stat-value {
  @apply text-2xl font-bold text-primary;
}

.stat-label {
  @apply text-sm text-secondary mt-1;
}
</style> 