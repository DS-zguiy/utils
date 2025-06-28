<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="() => encode('base64')"
          class="btn-primary"
        >
          <FontAwesomeIcon :icon="['fas', 'lock']" class="mr-2" />
          {{ t('tools.encoding_converter.base64_encode') }}
        </button>
        
        <button
          @click="() => decode('base64')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'unlock']" class="mr-2" />
          {{ t('tools.encoding_converter.base64_decode') }}
        </button>
        
        <button
          @click="() => encode('url')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'link']" class="mr-2" />
          {{ t('tools.encoding_converter.url_encode') }}
        </button>
        
        <button
          @click="() => decode('url')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'unlink']" class="mr-2" />
          {{ t('tools.encoding_converter.url_decode') }}
        </button>
        
        <button
          @click="clearAll"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'trash']" class="mr-2" />
          {{ t('common.clear') }}
        </button>
      </div>
    </div>

    <!-- 状态消息 -->
    <div v-if="statusMessage" class="card p-4">
      <div :class="[
        'flex items-center space-x-2',
        statusMessage.type === 'success' ? 'text-success' : 'text-error'
      ]">
        <FontAwesomeIcon 
          :icon="statusMessage.type === 'success' ? ['fas', 'check'] : ['fas', 'times']" 
        />
        <span>{{ statusMessage.text }}</span>
      </div>
    </div>

    <!-- 输入输出区域 -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 输入区域 -->
      <div class="card p-4">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-lg font-semibold text-primary">输入</h3>
          <div class="flex space-x-2">
            <button
              @click="pasteFromClipboard"
              class="p-2 rounded text-secondary hover:text-primary transition-colors"
              title="粘贴"
            >
              <FontAwesomeIcon :icon="['fas', 'clipboard']" />
            </button>
          </div>
        </div>
        
        <textarea
          v-model="inputText"
          :placeholder="t('tools.encoding_converter.input_placeholder')"
          class="textarea-field h-80"
        />
      </div>

      <!-- 输出区域 -->
      <div class="card p-4">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-lg font-semibold text-primary">输出</h3>
          <div class="flex space-x-2">
            <button
              @click="copyToClipboard"
              :disabled="!outputText"
              class="p-2 rounded text-secondary hover:text-primary transition-colors disabled:opacity-50"
              title="复制"
            >
              <FontAwesomeIcon 
                :icon="copied ? ['fas', 'check'] : ['fas', 'copy']" 
                :class="copied && 'text-success'"
              />
            </button>
          </div>
        </div>
        
        <textarea
          v-model="outputText"
          :placeholder="t('tools.encoding_converter.output_placeholder')"
          class="textarea-field h-80"
          readonly
        />
      </div>
    </div>

    <!-- 快速转换工具 -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- Base64 工具 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">Base64 工具</h3>
        <div class="space-y-3">
          <div class="grid grid-cols-2 gap-2">
            <button @click="() => encode('base64')" class="btn-secondary text-sm">编码</button>
            <button @click="() => decode('base64')" class="btn-secondary text-sm">解码</button>
          </div>
          <div class="text-xs text-tertiary">
            Base64是一种基于64个可打印字符来表示二进制数据的表示方法
          </div>
        </div>
      </div>

      <!-- URL 工具 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">URL 编码工具</h3>
        <div class="space-y-3">
          <div class="grid grid-cols-2 gap-2">
            <button @click="() => encode('url')" class="btn-secondary text-sm">编码</button>
            <button @click="() => decode('url')" class="btn-secondary text-sm">解码</button>
          </div>
          <div class="text-xs text-tertiary">
            URL编码将特殊字符转换为%XX格式，用于URL传输
          </div>
        </div>
      </div>
    </div>

    <!-- 示例 -->
    <div class="card p-4">
      <h3 class="text-lg font-semibold text-primary mb-3">示例</h3>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <h4 class="font-medium text-secondary mb-2">Base64 示例</h4>
          <div class="bg-block p-3 rounded text-sm font-mono">
            <div><strong>原文:</strong> Hello World!</div>
            <div><strong>编码:</strong> SGVsbG8gV29ybGQh</div>
          </div>
        </div>
        <div>
          <h4 class="font-medium text-secondary mb-2">URL 编码示例</h4>
          <div class="bg-block p-3 rounded text-sm font-mono">
            <div><strong>原文:</strong> hello world!</div>
            <div><strong>编码:</strong> hello%20world%21</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useLanguage } from '@/composables/useLanguage'

const { t } = useLanguage()

// 响应式状态
const inputText = ref('')
const outputText = ref('')
const copied = ref(false)
const statusMessage = ref<{ type: 'success' | 'error', text: string } | null>(null)

// Base64 编码
const base64Encode = (text: string): string => {
  try {
    return btoa(unescape(encodeURIComponent(text)))
  } catch (error) {
    throw new Error('Base64编码失败')
  }
}

// Base64 解码
const base64Decode = (text: string): string => {
  try {
    return decodeURIComponent(escape(atob(text)))
  } catch (error) {
    throw new Error('Base64解码失败，请检查输入格式')
  }
}

// URL 编码
const urlEncode = (text: string): string => {
  try {
    return encodeURIComponent(text)
  } catch (error) {
    throw new Error('URL编码失败')
  }
}

// URL 解码
const urlDecode = (text: string): string => {
  try {
    return decodeURIComponent(text)
  } catch (error) {
    throw new Error('URL解码失败，请检查输入格式')
  }
}

// 编码函数
const encode = (type: 'base64' | 'url') => {
  if (!inputText.value.trim()) {
    statusMessage.value = { type: 'error', text: '请输入要编码的内容' }
    return
  }

  try {
    let result = ''
    
    switch (type) {
      case 'base64':
        result = base64Encode(inputText.value)
        break
      case 'url':
        result = urlEncode(inputText.value)
        break
    }
    
    outputText.value = result
    statusMessage.value = { type: 'success', text: `${type.toUpperCase()}编码成功` }
  } catch (error) {
    outputText.value = ''
    statusMessage.value = { 
      type: 'error', 
      text: error instanceof Error ? error.message : '编码失败' 
    }
  }
}

// 解码函数
const decode = (type: 'base64' | 'url') => {
  if (!inputText.value.trim()) {
    statusMessage.value = { type: 'error', text: '请输入要解码的内容' }
    return
  }

  try {
    let result = ''
    
    switch (type) {
      case 'base64':
        result = base64Decode(inputText.value)
        break
      case 'url':
        result = urlDecode(inputText.value)
        break
    }
    
    outputText.value = result
    statusMessage.value = { type: 'success', text: `${type.toUpperCase()}解码成功` }
  } catch (error) {
    outputText.value = ''
    statusMessage.value = { 
      type: 'error', 
      text: error instanceof Error ? error.message : '解码失败' 
    }
  }
}

// 清除所有内容
const clearAll = () => {
  inputText.value = ''
  outputText.value = ''
  statusMessage.value = null
}

// 从剪贴板粘贴
const pasteFromClipboard = async () => {
  try {
    const text = await navigator.clipboard.readText()
    inputText.value = text
  } catch (error) {
    console.error('粘贴失败:', error)
  }
}

// 复制到剪贴板
const copyToClipboard = async () => {
  if (!outputText.value) return
  
  try {
    await navigator.clipboard.writeText(outputText.value)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2000)
  } catch (error) {
    console.error('复制失败:', error)
  }
}
</script> 