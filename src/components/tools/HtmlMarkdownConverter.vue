<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="convertContent"
          :disabled="!inputContent.trim()"
          class="btn-primary"
        >
          <FontAwesomeIcon :icon="['fas', 'exchange-alt']" class="mr-2" />
          转换
        </button>
        
        <button
          @click="copyResult"
          :disabled="!outputContent"
          class="btn-secondary"
        >
          <FontAwesomeIcon 
            :icon="copied ? ['fas', 'check'] : ['fas', 'copy']" 
            :class="['mr-2', copied && 'text-success']"
          />
          复制结果
        </button>
        
        <button
          @click="swapDirection"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'sync-alt']" class="mr-2" />
          交换方向
        </button>
        
        <button
          @click="clearAll"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'trash']" class="mr-2" />
          清除
        </button>
        
        <button
          @click="loadSample"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'file-import']" class="mr-2" />
          示例
        </button>
        
        <button
          @click="downloadResult"
          :disabled="!outputContent"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'download']" class="mr-2" />
          下载
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 输入区域 -->
      <div class="space-y-4">
        <!-- 输入格式选择 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">输入格式</h3>
          
          <div class="grid grid-cols-2 gap-2">
            <button
              @click="setInputFormat('html')"
              :class="[
                'p-3 rounded-lg text-left transition-colors',
                inputFormat === 'html' 
                  ? 'bg-primary text-white' 
                  : 'bg-block hover:bg-block-hover text-secondary hover:text-primary'
              ]"
            >
              <div class="font-medium">HTML</div>
              <div class="text-xs opacity-80">超文本标记语言</div>
            </button>
            
            <button
              @click="setInputFormat('markdown')"
              :class="[
                'p-3 rounded-lg text-left transition-colors',
                inputFormat === 'markdown' 
                  ? 'bg-primary text-white' 
                  : 'bg-block hover:bg-block-hover text-secondary hover:text-primary'
              ]"
            >
              <div class="font-medium">Markdown</div>
              <div class="text-xs opacity-80">轻量级标记语言</div>
            </button>
          </div>
        </div>

        <!-- 输入内容 -->
        <div class="card p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-semibold text-primary">输入内容</h3>
            <div class="text-sm text-secondary">
              {{ inputStats.lines }} 行 | {{ inputStats.chars }} 字符
            </div>
          </div>
          
          <textarea
            v-model="inputContent"
            :placeholder="getInputPlaceholder()"
            class="textarea-field h-96 font-mono text-sm"
            @input="validateInput"
          />
          
          <!-- 验证状态 -->
          <div class="mt-2 flex items-center justify-between">
            <div
              v-if="validationMessage"
              :class="[
                'text-sm flex items-center space-x-1',
                isValid ? 'text-success' : 'text-error'
              ]"
            >
              <FontAwesomeIcon 
                :icon="isValid ? ['fas', 'check'] : ['fas', 'times']" 
              />
              <span>{{ validationMessage }}</span>
            </div>
            
            <div class="flex space-x-2">
              <button
                @click="formatInput"
                :disabled="!inputContent.trim()"
                class="btn-sm btn-secondary"
              >
                <FontAwesomeIcon :icon="['fas', 'code']" class="mr-1" />
                格式化
              </button>
              
              <button
                @click="previewInput"
                :disabled="!inputContent.trim()"
                class="btn-sm btn-secondary"
              >
                <FontAwesomeIcon :icon="['fas', 'eye']" class="mr-1" />
                预览
              </button>
            </div>
          </div>
        </div>

        <!-- 转换选项 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">转换选项</h3>
          
          <div class="space-y-3">
            <!-- HTML转Markdown选项 -->
            <div v-if="inputFormat === 'html'">
              <div class="text-sm font-medium text-secondary mb-2">HTML转Markdown选项</div>
              <div class="space-y-2">
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.preserveLinks"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">保留链接</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.preserveImages"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">保留图片</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.preserveCodeBlocks"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">保留代码块</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.removeEmptyElements"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">移除空元素</span>
                </label>
              </div>
            </div>
            
            <!-- Markdown转HTML选项 -->
            <div v-if="inputFormat === 'markdown'">
              <div class="text-sm font-medium text-secondary mb-2">Markdown转HTML选项</div>
              <div class="space-y-2">
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.addLineBreaks"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">自动换行</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.sanitizeHtml"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">清理HTML</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.enableCodeHighlight"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">代码高亮</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.openLinksInNewTab"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">链接新窗口打开</span>
                </label>
              </div>
            </div>
            
            <!-- 通用选项 -->
            <div>
              <div class="text-sm font-medium text-secondary mb-2">通用选项</div>
              <div class="space-y-2">
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.prettifyOutput"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">美化输出</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.preserveWhitespace"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">保留空白字符</span>
                </label>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 输出区域 -->
      <div class="space-y-4">
        <!-- 输出格式显示 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">
            输出格式: {{ outputFormat === 'html' ? 'HTML' : 'Markdown' }}
          </h3>
          
          <div class="p-3 bg-block rounded-lg">
            <div class="text-sm text-secondary">
              {{ outputFormat === 'html' 
                ? '将转换为HTML格式，支持在浏览器中直接显示' 
                : '将转换为Markdown格式，适合文档编写和版本控制' 
              }}
            </div>
          </div>
        </div>

        <!-- 输出内容 -->
        <div class="card p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-semibold text-primary">输出内容</h3>
            <div class="text-sm text-secondary">
              {{ outputStats.lines }} 行 | {{ outputStats.chars }} 字符
            </div>
          </div>
          
          <textarea
            v-model="outputContent"
            readonly
            placeholder="转换结果将显示在这里..."
            class="textarea-field h-96 font-mono text-sm bg-block"
          />
          
          <!-- 输出操作 -->
          <div class="mt-2 flex items-center justify-between">
            <div class="flex space-x-2">
              <button
                @click="previewOutput"
                :disabled="!outputContent"
                class="btn-sm btn-secondary"
              >
                <FontAwesomeIcon :icon="['fas', 'eye']" class="mr-1" />
                预览
              </button>
              
              <button
                @click="validateOutput"
                :disabled="!outputContent"
                class="btn-sm btn-secondary"
              >
                <FontAwesomeIcon :icon="['fas', 'check-circle']" class="mr-1" />
                验证
              </button>
            </div>
            
            <div v-if="conversionStats" class="text-xs text-secondary">
              转换时间: {{ conversionStats.time }}ms
            </div>
          </div>
        </div>

        <!-- 预览窗口 -->
        <div v-if="previewContent" class="card p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-semibold text-primary">预览</h3>
            <button
              @click="closePreview"
              class="text-secondary hover:text-primary transition-colors"
            >
              <FontAwesomeIcon :icon="['fas', 'times']" />
            </button>
          </div>
          
          <div 
            class="max-h-80 overflow-auto border border-border rounded-lg p-4 bg-white text-black"
            v-html="previewContent"
          />
        </div>

        <!-- 使用说明 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">使用说明</h3>
          
          <div class="space-y-3 text-sm text-secondary">
            <div>
              <div class="font-medium">HTML转Markdown:</div>
              <ul class="list-disc list-inside text-tertiary ml-2 mt-1">
                <li>自动识别HTML标签并转换为Markdown语法</li>
                <li>保留文本格式、链接、图片等元素</li>
                <li>移除多余的HTML属性和样式</li>
                <li>适合将网页内容转换为文档格式</li>
              </ul>
            </div>
            
            <div>
              <div class="font-medium">Markdown转HTML:</div>
              <ul class="list-disc list-inside text-tertiary ml-2 mt-1">
                <li>解析Markdown语法并生成HTML</li>
                <li>支持标题、列表、代码块、表格等</li>
                <li>可添加语法高亮和样式</li>
                <li>生成的HTML可直接在浏览器中显示</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 状态消息 -->
    <div v-if="statusMessage" class="card p-4">
      <div :class="[
        'flex items-center space-x-2',
        statusType === 'success' ? 'text-success' : 'text-error'
      ]">
        <FontAwesomeIcon 
          :icon="statusType === 'success' ? ['fas', 'check'] : ['fas', 'times']" 
        />
        <span>{{ statusMessage }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed, watch } from 'vue'
import { useLanguage } from '@/composables/useLanguage'

const { t } = useLanguage()

// 响应式状态
const inputContent = ref('')
const outputContent = ref('')
const inputFormat = ref<'html' | 'markdown'>('html')
const outputFormat = computed(() => inputFormat.value === 'html' ? 'markdown' : 'html')
const copied = ref(false)
const isValid = ref(true)
const validationMessage = ref('')
const statusMessage = ref('')
const statusType = ref<'success' | 'error'>('success')
const previewContent = ref('')

// 转换选项
const options = reactive({
  // HTML转Markdown选项
  preserveLinks: true,
  preserveImages: true,
  preserveCodeBlocks: true,
  removeEmptyElements: true,
  
  // Markdown转HTML选项
  addLineBreaks: true,
  sanitizeHtml: true,
  enableCodeHighlight: false,
  openLinksInNewTab: true,
  
  // 通用选项
  prettifyOutput: true,
  preserveWhitespace: false
})

// 转换统计
const conversionStats = ref<{ time: number } | null>(null)

// 计算属性
const inputStats = computed(() => {
  const lines = inputContent.value ? inputContent.value.split('\n').length : 0
  const chars = inputContent.value.length
  return { lines, chars }
})

const outputStats = computed(() => {
  const lines = outputContent.value ? outputContent.value.split('\n').length : 0
  const chars = outputContent.value.length
  return { lines, chars }
})

// 获取输入占位符
const getInputPlaceholder = (): string => {
  if (inputFormat.value === 'html') {
    return `<!DOCTYPE html>
<html>
<head>
    <title>示例页面</title>
</head>
<body>
    <h1>这是标题</h1>
    <p>这是一个段落，包含<strong>粗体</strong>和<em>斜体</em>文本。</p>
    <ul>
        <li>列表项1</li>
        <li>列表项2</li>
    </ul>
</body>
</html>`
  } else {
    return `# 这是标题

这是一个段落，包含**粗体**和*斜体*文本。

- 列表项1
- 列表项2

\`\`\`javascript
console.log('Hello, World!');
\`\`\`

[链接文本](https://example.com)`
  }
}

// 设置输入格式
const setInputFormat = (format: 'html' | 'markdown') => {
  inputFormat.value = format
  validateInput()
  outputContent.value = ''
}

// 验证输入
const validateInput = () => {
  if (!inputContent.value.trim()) {
    isValid.value = true
    validationMessage.value = ''
    return
  }

  try {
    if (inputFormat.value === 'html') {
      // 简单的HTML验证
      const parser = new DOMParser()
      const doc = parser.parseFromString(inputContent.value, 'text/html')
      const errors = doc.getElementsByTagName('parsererror')
      
      if (errors.length > 0) {
        throw new Error('HTML格式错误')
      }
    } else {
      // Markdown基本验证（检查常见语法错误）
      const content = inputContent.value
      
      // 检查代码块是否匹配
      const codeBlockMatches = content.match(/```/g)
      if (codeBlockMatches && codeBlockMatches.length % 2 !== 0) {
        throw new Error('代码块标记不匹配')
      }
    }
    
    isValid.value = true
    validationMessage.value = '格式正确'
  } catch (error) {
    isValid.value = false
    validationMessage.value = error instanceof Error ? error.message : '格式错误'
  }
}

// 格式化输入
const formatInput = () => {
  if (!inputContent.value.trim()) return

  try {
    if (inputFormat.value === 'html') {
      // 简单的HTML格式化
      inputContent.value = formatHtml(inputContent.value)
    } else {
      // Markdown格式化（主要是调整空行和缩进）
      inputContent.value = formatMarkdown(inputContent.value)
    }
    
    showStatus('格式化完成', 'success')
  } catch (error) {
    showStatus('格式化失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// HTML格式化
const formatHtml = (html: string): string => {
  return html
    .replace(/></g, '>\n<')
    .split('\n')
    .map(line => line.trim())
    .filter(line => line)
    .join('\n')
}

// Markdown格式化
const formatMarkdown = (markdown: string): string => {
  return markdown
    .split('\n')
    .map(line => line.trim())
    .join('\n')
    .replace(/\n{3,}/g, '\n\n') // 合并多个空行
}

// 转换内容
const convertContent = () => {
  if (!inputContent.value.trim()) {
    showStatus('请输入内容', 'error')
    return
  }

  if (!isValid.value) {
    showStatus('请先修复输入格式错误', 'error')
    return
  }

  const startTime = Date.now()

  try {
    let result: string

    if (inputFormat.value === 'html') {
      result = htmlToMarkdown(inputContent.value)
    } else {
      result = markdownToHtml(inputContent.value)
    }

    outputContent.value = result
    
    const endTime = Date.now()
    conversionStats.value = { time: endTime - startTime }

    showStatus('转换成功', 'success')

  } catch (error) {
    showStatus('转换失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
    outputContent.value = ''
    conversionStats.value = null
  }
}

// HTML转Markdown
const htmlToMarkdown = (html: string): string => {
  const parser = new DOMParser()
  const doc = parser.parseFromString(html, 'text/html')
  
  const convertElement = (element: Element): string => {
    const tagName = element.tagName.toLowerCase()
    const text = element.textContent || ''
    
    switch (tagName) {
      case 'h1': return `# ${text}\n\n`
      case 'h2': return `## ${text}\n\n`
      case 'h3': return `### ${text}\n\n`
      case 'h4': return `#### ${text}\n\n`
      case 'h5': return `##### ${text}\n\n`
      case 'h6': return `###### ${text}\n\n`
      
      case 'p': return `${convertChildren(element)}\n\n`
      
      case 'strong':
      case 'b': return `**${text}**`
      
      case 'em':
      case 'i': return `*${text}*`
      
      case 'code': return `\`${text}\``
      
      case 'pre':
        const codeElement = element.querySelector('code')
        const code = codeElement ? codeElement.textContent : text
        return `\`\`\`\n${code}\n\`\`\`\n\n`
      
      case 'a':
        const href = element.getAttribute('href') || '#'
        return `[${text}](${href})`
      
      case 'img':
        const src = element.getAttribute('src') || ''
        const alt = element.getAttribute('alt') || ''
        return `![${alt}](${src})`
      
      case 'ul':
        return convertList(element, '-') + '\n'
      
      case 'ol':
        return convertList(element, '1.') + '\n'
      
      case 'li':
        return convertChildren(element)
      
      case 'blockquote':
        return `> ${convertChildren(element)}\n\n`
      
      case 'hr':
        return '---\n\n'
      
      case 'br':
        return '\n'
      
      default:
        return convertChildren(element)
    }
  }
  
  const convertChildren = (element: Element): string => {
    let result = ''
    for (const child of element.childNodes) {
      if (child.nodeType === Node.ELEMENT_NODE) {
        result += convertElement(child as Element)
      } else if (child.nodeType === Node.TEXT_NODE) {
        result += child.textContent || ''
      }
    }
    return result
  }
  
  const convertList = (listElement: Element, marker: string): string => {
    let result = ''
    const items = listElement.querySelectorAll('li')
    items.forEach((item, index) => {
      const itemMarker = marker === '1.' ? `${index + 1}.` : marker
      result += `${itemMarker} ${convertChildren(item)}\n`
    })
    return result
  }
  
  let markdown = convertElement(doc.body || doc.documentElement)
  
  // 清理多余的空行
  if (options.removeEmptyElements) {
    markdown = markdown.replace(/\n{3,}/g, '\n\n')
  }
  
  return markdown.trim()
}

// Markdown转HTML
const markdownToHtml = (markdown: string): string => {
  let html = markdown
  
  // 转换标题
  html = html.replace(/^# (.*$)/gm, '<h1>$1</h1>')
  html = html.replace(/^## (.*$)/gm, '<h2>$1</h2>')
  html = html.replace(/^### (.*$)/gm, '<h3>$1</h3>')
  html = html.replace(/^#### (.*$)/gm, '<h4>$1</h4>')
  html = html.replace(/^##### (.*$)/gm, '<h5>$1</h5>')
  html = html.replace(/^###### (.*$)/gm, '<h6>$1</h6>')
  
  // 转换粗体和斜体
  html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
  html = html.replace(/\*(.*?)\*/g, '<em>$1</em>')
  
  // 转换代码
  html = html.replace(/`([^`]+)`/g, '<code>$1</code>')
  
  // 转换代码块
  html = html.replace(/```([\s\S]*?)```/g, '<pre><code>$1</code></pre>')
  
  // 转换链接
  html = html.replace(/\[([^\]]+)\]\(([^)]+)\)/g, (match, text, url) => {
    const target = options.openLinksInNewTab ? ' target="_blank"' : ''
    return `<a href="${url}"${target}>${text}</a>`
  })
  
  // 转换图片
  html = html.replace(/!\[([^\]]*)\]\(([^)]+)\)/g, '<img src="$2" alt="$1">')
  
  // 转换无序列表
  html = html.replace(/^[\s]*[-*+]\s+(.*)$/gm, '<li>$1</li>')
  html = html.replace(/(<li>.*<\/li>)/s, '<ul>$1</ul>')
  
  // 转换有序列表
  html = html.replace(/^\d+\.\s+(.*)$/gm, '<li>$1</li>')
  
  // 转换段落
  html = html.split('\n\n').map(paragraph => {
    paragraph = paragraph.trim()
    if (!paragraph) return ''
    
    // 跳过已经是HTML标签的内容
    if (paragraph.startsWith('<') && paragraph.endsWith('>')) {
      return paragraph
    }
    
    return `<p>${paragraph}</p>`
  }).join('\n')
  
  // 转换换行
  if (options.addLineBreaks) {
    html = html.replace(/\n/g, '<br>')
  }
  
  return html
}

// 预览输入
const previewInput = () => {
  if (!inputContent.value.trim()) return

  try {
    if (inputFormat.value === 'html') {
      previewContent.value = inputContent.value
    } else {
      previewContent.value = markdownToHtml(inputContent.value)
    }
  } catch (error) {
    showStatus('预览失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// 预览输出
const previewOutput = () => {
  if (!outputContent.value.trim()) return

  try {
    if (outputFormat.value === 'html') {
      previewContent.value = outputContent.value
    } else {
      previewContent.value = markdownToHtml(outputContent.value)
    }
  } catch (error) {
    showStatus('预览失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// 关闭预览
const closePreview = () => {
  previewContent.value = ''
}

// 验证输出
const validateOutput = () => {
  if (!outputContent.value) return
  
  try {
    if (outputFormat.value === 'html') {
      const parser = new DOMParser()
      const doc = parser.parseFromString(outputContent.value, 'text/html')
      const errors = doc.getElementsByTagName('parsererror')
      
      if (errors.length > 0) {
        throw new Error('HTML格式错误')
      }
    }
    
    showStatus('输出格式正确', 'success')
  } catch (error) {
    showStatus('输出格式错误: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// 交换转换方向
const swapDirection = () => {
  inputFormat.value = inputFormat.value === 'html' ? 'markdown' : 'html'
  
  if (outputContent.value) {
    const temp = inputContent.value
    inputContent.value = outputContent.value
    outputContent.value = temp
    validateInput()
  }
}

// 复制结果
const copyResult = async () => {
  if (!outputContent.value) return
  
  try {
    await navigator.clipboard.writeText(outputContent.value)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2000)
    showStatus('复制成功', 'success')
  } catch (error) {
    showStatus('复制失败', 'error')
  }
}

// 下载结果
const downloadResult = () => {
  if (!outputContent.value) return
  
  const extension = outputFormat.value === 'html' ? '.html' : '.md'
  const filename = `converted_${Date.now()}${extension}`
  
  const blob = new Blob([outputContent.value], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = filename
  link.click()
  URL.revokeObjectURL(url)
  
  showStatus('文件下载完成', 'success')
}

// 加载示例
const loadSample = () => {
  if (inputFormat.value === 'html') {
    inputContent.value = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>示例HTML文档</title>
</head>
<body>
    <h1>欢迎使用HTML/Markdown转换器</h1>
    
    <p>这是一个<strong>示例HTML文档</strong>，包含了常见的HTML元素。</p>
    
    <h2>功能特性</h2>
    <ul>
        <li>支持HTML转Markdown</li>
        <li>支持Markdown转HTML</li>
        <li>保留<em>格式和样式</em></li>
        <li>提供<code>实时预览</code>功能</li>
    </ul>
    
    <h3>代码示例</h3>
    <pre><code>function hello() {
    console.log("Hello, World!");
}</code></pre>
    
    <p>访问我们的<a href="https://example.com">官方网站</a>了解更多信息。</p>
    
    <blockquote>
        <p>这是一个引用块的示例。</p>
    </blockquote>
</body>
</html>`
  } else {
    inputContent.value = `# 欢迎使用HTML/Markdown转换器

这是一个**示例Markdown文档**，包含了常见的Markdown语法。

## 功能特性

- 支持HTML转Markdown
- 支持Markdown转HTML  
- 保留*格式和样式*
- 提供\`实时预览\`功能

### 代码示例

\`\`\`javascript
function hello() {
    console.log("Hello, World!");
}
\`\`\`

访问我们的[官方网站](https://example.com)了解更多信息。

> 这是一个引用块的示例。

![示例图片](https://via.placeholder.com/300x200)`
  }
  validateInput()
}

// 清除所有
const clearAll = () => {
  inputContent.value = ''
  outputContent.value = ''
  previewContent.value = ''
  validationMessage.value = ''
  conversionStats.value = null
  statusMessage.value = ''
}

// 显示状态消息
const showStatus = (message: string, type: 'success' | 'error') => {
  statusMessage.value = message
  statusType.value = type
  setTimeout(() => {
    statusMessage.value = ''
  }, 3000)
}

// 监听选项变化，自动重新转换
watch(() => options, () => {
  if (inputContent.value.trim() && outputContent.value) {
    convertContent()
  }
}, { deep: true })

// 监听输入变化
watch(() => inputContent.value, () => {
  validateInput()
})
</script> 