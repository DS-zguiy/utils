<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="() => convert('yml-to-properties')"
          class="btn-primary"
        >
          <FontAwesomeIcon :icon="['fas', 'arrow-right']" class="mr-2" />
          YML → Properties
        </button>
        
        <button
          @click="() => convert('properties-to-yml')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'arrow-left']" class="mr-2" />
          Properties → YML
        </button>
        
        <button
          @click="() => convert('yml-to-json')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'code']" class="mr-2" />
          YML → JSON
        </button>
        
        <button
          @click="() => convert('json-to-yml')"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'file-code']" class="mr-2" />
          JSON → YML
        </button>
        
        <button
          @click="clearAll"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'trash']" class="mr-2" />
          清空
        </button>
      </div>
    </div>

    <!-- 输入输出区域 -->
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 输入区域 -->
      <div class="card p-4">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-lg font-semibold text-primary">输入</h3>
          <div class="flex space-x-2">
            <select
              v-model="inputFormat"
              class="input-field text-sm py-1 px-2"
            >
              <option value="yml">YAML/YML</option>
              <option value="properties">Properties</option>
              <option value="json">JSON</option>
            </select>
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
          :placeholder="getInputPlaceholder()"
          class="textarea-field h-80 font-mono text-sm"
        />
      </div>

      <!-- 输出区域 -->
      <div class="card p-4">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-lg font-semibold text-primary">输出</h3>
          <div class="flex space-x-2">
            <select
              v-model="outputFormat"
              class="input-field text-sm py-1 px-2"
            >
              <option value="yml">YAML/YML</option>
              <option value="properties">Properties</option>
              <option value="json">JSON</option>
            </select>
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
          placeholder="转换结果将显示在这里..."
          class="textarea-field h-80 font-mono text-sm"
          readonly
        />
      </div>
    </div>

    <!-- 状态信息 -->
    <div v-if="statusMessage" class="card p-4">
      <div :class="[
        'flex items-center space-x-2',
        statusMessage.type === 'success' ? 'text-success' : 'text-error'
      ]">
        <FontAwesomeIcon 
          :icon="statusMessage.type === 'success' ? ['fas', 'check'] : ['fas', 'exclamation-triangle']" 
        />
        <span>{{ statusMessage.text }}</span>
      </div>
    </div>

    <!-- 示例 -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <!-- YAML 示例 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">YAML 示例</h3>
        <button
          @click="() => useExample(yamlExample)"
          class="btn-secondary mb-3 w-full"
        >
          使用此示例
        </button>
        <pre class="bg-block p-3 rounded text-xs overflow-x-auto"><code>{{ yamlExample }}</code></pre>
      </div>

      <!-- Properties 示例 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">Properties 示例</h3>
        <button
          @click="() => useExample(propertiesExample)"
          class="btn-secondary mb-3 w-full"
        >
          使用此示例
        </button>
        <pre class="bg-block p-3 rounded text-xs overflow-x-auto"><code>{{ propertiesExample }}</code></pre>
      </div>

      <!-- JSON 示例 -->
      <div class="card p-4">
        <h3 class="text-lg font-semibold text-primary mb-3">JSON 示例</h3>
        <button
          @click="() => useExample(jsonExample)"
          class="btn-secondary mb-3 w-full"
        >
          使用此示例
        </button>
        <pre class="bg-block p-3 rounded text-xs overflow-x-auto"><code>{{ jsonExample }}</code></pre>
      </div>
    </div>

    <!-- 格式说明 -->
    <div class="card p-4">
      <h3 class="text-lg font-semibold text-primary mb-3">格式说明</h3>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="bg-block p-3 rounded">
          <h4 class="font-medium text-secondary mb-2">YAML/YML</h4>
          <ul class="text-sm space-y-1">
            <li>• 使用缩进表示层级关系</li>
            <li>• 支持列表和对象结构</li>
            <li>• 可读性强，常用于配置文件</li>
            <li>• 不支持注释的转换</li>
          </ul>
        </div>
        
        <div class="bg-block p-3 rounded">
          <h4 class="font-medium text-secondary mb-2">Properties</h4>
          <ul class="text-sm space-y-1">
            <li>• 键值对格式 key=value</li>
            <li>• 使用点号表示层级</li>
            <li>• Java 项目常用配置格式</li>
            <li>• 扁平化结构</li>
          </ul>
        </div>
        
        <div class="bg-block p-3 rounded">
          <h4 class="font-medium text-secondary mb-2">JSON</h4>
          <ul class="text-sm space-y-1">
            <li>• JavaScript 对象标记法</li>
            <li>• 支持复杂数据结构</li>
            <li>• API 和数据交换常用格式</li>
            <li>• 严格的语法规则</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

// 响应式状态
const inputText = ref('')
const outputText = ref('')
const inputFormat = ref('yml')
const outputFormat = ref('properties')
const copied = ref(false)
const statusMessage = ref<{ type: 'success' | 'error', text: string } | null>(null)

// 示例数据
const yamlExample = `server:
  port: 8080
  host: localhost
  
database:
  url: jdbc:mysql://localhost:3306/mydb
  username: root
  password: secret
  
logging:
  level:
    root: INFO
    com.example: DEBUG`

const propertiesExample = `server.port=8080
server.host=localhost
database.url=jdbc:mysql://localhost:3306/mydb
database.username=root
database.password=secret
logging.level.root=INFO
logging.level.com.example=DEBUG`

const jsonExample = `{
  "server": {
    "port": 8080,
    "host": "localhost"
  },
  "database": {
    "url": "jdbc:mysql://localhost:3306/mydb",
    "username": "root", 
    "password": "secret"
  },
  "logging": {
    "level": {
      "root": "INFO",
      "com.example": "DEBUG"
    }
  }
}`

// 获取输入提示
const getInputPlaceholder = (): string => {
  switch (inputFormat.value) {
    case 'yml':
      return '输入YAML格式的配置...'
    case 'properties':
      return '输入Properties格式的配置...'
    case 'json':
      return '输入JSON格式的配置...'
    default:
      return '输入要转换的内容...'
  }
}

// 简单的 YAML 解析器
const parseYaml = (yamlStr: string): any => {
  const lines = yamlStr.split('\n').filter(line => line.trim() && !line.trim().startsWith('#'))
  const result: any = {}
  
  for (const line of lines) {
    const trimmed = line.trim()
    if (!trimmed.includes(':')) continue
    
    const [key, ...valueParts] = trimmed.split(':')
    const value = valueParts.join(':').trim()
    
    const keys = key.trim().split('.')
    let current = result
    
    for (let i = 0; i < keys.length - 1; i++) {
      if (!current[keys[i]]) {
        current[keys[i]] = {}
      }
      current = current[keys[i]]
    }
    
    current[keys[keys.length - 1]] = value || ''
  }
  
  return result
}

// 简单的 YAML 生成器
const generateYaml = (obj: any, indent: number = 0): string => {
  const spaces = '  '.repeat(indent)
  let result = ''
  
  for (const [key, value] of Object.entries(obj)) {
    if (typeof value === 'object' && value !== null) {
      result += `${spaces}${key}:\n`
      result += generateYaml(value, indent + 1)
    } else {
      result += `${spaces}${key}: ${value}\n`
    }
  }
  
  return result
}

// 对象转 Properties
const objectToProperties = (obj: any, prefix: string = ''): string => {
  let result = ''
  
  for (const [key, value] of Object.entries(obj)) {
    const fullKey = prefix ? `${prefix}.${key}` : key
    
    if (typeof value === 'object' && value !== null) {
      result += objectToProperties(value, fullKey)
    } else {
      result += `${fullKey}=${value}\n`
    }
  }
  
  return result
}

// Properties 转对象
const propertiesToObject = (propertiesStr: string): any => {
  const result: any = {}
  const lines = propertiesStr.split('\n').filter(line => line.trim() && !line.trim().startsWith('#'))
  
  for (const line of lines) {
    const [key, ...valueParts] = line.split('=')
    if (!key || valueParts.length === 0) continue
    
    const value = valueParts.join('=').trim()
    const keys = key.trim().split('.')
    
    let current = result
    for (let i = 0; i < keys.length - 1; i++) {
      if (!current[keys[i]]) {
        current[keys[i]] = {}
      }
      current = current[keys[i]]
    }
    
    current[keys[keys.length - 1]] = value
  }
  
  return result
}

// 转换函数
const convert = (type: string) => {
  if (!inputText.value.trim()) {
    statusMessage.value = { type: 'error', text: '请输入要转换的内容' }
    return
  }
  
  try {
    let result = ''
    
    switch (type) {
      case 'yml-to-properties': {
        const obj = parseYaml(inputText.value)
        result = objectToProperties(obj)
        break
      }
      
      case 'properties-to-yml': {
        const obj = propertiesToObject(inputText.value)
        result = generateYaml(obj)
        break
      }
      
      case 'yml-to-json': {
        const obj = parseYaml(inputText.value)
        result = JSON.stringify(obj, null, 2)
        break
      }
      
      case 'json-to-yml': {
        const obj = JSON.parse(inputText.value)
        result = generateYaml(obj)
        break
      }
      
      default:
        throw new Error('不支持的转换类型')
    }
    
    outputText.value = result
    statusMessage.value = { type: 'success', text: '转换成功' }
  } catch (error) {
    outputText.value = ''
    statusMessage.value = { 
      type: 'error', 
      text: '转换失败: ' + (error instanceof Error ? error.message : '未知错误')
    }
  }
}

// 自动转换
const autoConvert = () => {
  if (!inputText.value.trim()) {
    outputText.value = ''
    return
  }
  
  const conversionMap: Record<string, string> = {
    'yml-properties': 'yml-to-properties',
    'yml-json': 'yml-to-json',
    'properties-yml': 'properties-to-yml',
    'properties-json': 'properties-to-yml',
    'json-yml': 'json-to-yml',
    'json-properties': 'json-to-yml'
  }
  
  const key = `${inputFormat.value}-${outputFormat.value}`
  const conversionType = conversionMap[key]
  
  if (conversionType) {
    convert(conversionType)
  }
}

// 使用示例
const useExample = (example: string) => {
  inputText.value = example
  autoConvert()
}

// 清空内容
const clearAll = () => {
  inputText.value = ''
  outputText.value = ''
  statusMessage.value = null
}

// 粘贴功能
const pasteFromClipboard = async () => {
  try {
    const text = await navigator.clipboard.readText()
    inputText.value = text
    autoConvert()
  } catch (error) {
    console.error('粘贴失败:', error)
  }
}

// 复制功能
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

// 监听格式变化，自动转换
watch([inputFormat, outputFormat], () => {
  if (inputText.value.trim()) {
    autoConvert()
  }
})

// 监听输入变化，自动转换
watch(inputText, () => {
  if (inputText.value.trim()) {
    autoConvert()
  } else {
    outputText.value = ''
    statusMessage.value = null
  }
}, { immediate: true })
</script> 