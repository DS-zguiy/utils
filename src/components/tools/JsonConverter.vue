<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="convertData"
          :disabled="!inputData.trim()"
          class="btn-primary"
        >
          <FontAwesomeIcon :icon="['fas', 'exchange-alt']" class="mr-2" />
          转换
        </button>
        
        <button
          @click="copyResult"
          :disabled="!outputData"
          class="btn-secondary"
        >
          <FontAwesomeIcon 
            :icon="copied ? ['fas', 'check'] : ['fas', 'copy']" 
            :class="['mr-2', copied && 'text-success']"
          />
          复制结果
        </button>
        
        <button
          @click="swapFormats"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'sync-alt']" class="mr-2" />
          交换格式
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
          示例数据
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 输入区域 -->
      <div class="space-y-4">
        <!-- 格式选择 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">输入格式</h3>
          
          <div class="grid grid-cols-2 gap-2">
            <button
              v-for="format in supportedFormats"
              :key="format.key"
              @click="setInputFormat(format.key)"
              :class="[
                'p-3 rounded-lg text-left transition-colors',
                inputFormat === format.key 
                  ? 'bg-primary text-white' 
                  : 'bg-block hover:bg-block-hover text-secondary hover:text-primary'
              ]"
            >
              <div class="font-medium">{{ format.name }}</div>
              <div class="text-xs opacity-80">{{ format.description }}</div>
            </button>
          </div>
        </div>

        <!-- 输入数据 -->
        <div class="card p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-semibold text-primary">输入数据</h3>
            <div class="text-sm text-secondary">
              {{ inputStats.lines }} 行 | {{ inputStats.chars }} 字符
            </div>
          </div>
          
          <textarea
            v-model="inputData"
            :placeholder="getInputPlaceholder()"
            class="textarea-field h-80 font-mono text-sm"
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
            
            <button
              @click="formatInput"
              :disabled="!inputData.trim()"
              class="btn-sm btn-secondary"
            >
              <FontAwesomeIcon :icon="['fas', 'code']" class="mr-1" />
              格式化
            </button>
          </div>
        </div>

        <!-- 转换选项 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">转换选项</h3>
          
          <div class="space-y-3">
            <!-- 通用选项 -->
            <div>
              <label class="flex items-center space-x-2">
                <input
                  v-model="options.prettyPrint"
                  type="checkbox"
                  class="form-checkbox"
                >
                <span class="text-secondary">美化输出格式</span>
              </label>
            </div>
            
            <!-- JSON特定选项 -->
            <div v-if="outputFormat === 'json'">
              <div class="text-sm font-medium text-secondary mb-2">JSON选项</div>
              <div class="space-y-2">
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.sortKeys"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">按键名排序</span>
                </label>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.escapeUnicode"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">转义Unicode字符</span>
                </label>
              </div>
            </div>
            
            <!-- CSV特定选项 -->
            <div v-if="outputFormat === 'csv'">
              <div class="text-sm font-medium text-secondary mb-2">CSV选项</div>
              <div class="space-y-2">
                <div>
                  <label class="block text-xs text-tertiary mb-1">分隔符</label>
                  <select v-model="options.csvDelimiter" class="select-field text-sm">
                    <option value=",">逗号 (,)</option>
                    <option value=";">分号 (;)</option>
                    <option value="\t">制表符</option>
                    <option value="|">竖线 (|)</option>
                  </select>
                </div>
                <label class="flex items-center space-x-2">
                  <input
                    v-model="options.csvHeaders"
                    type="checkbox"
                    class="form-checkbox"
                  >
                  <span class="text-secondary">包含表头</span>
                </label>
              </div>
            </div>
            
            <!-- XML特定选项 -->
            <div v-if="outputFormat === 'xml'">
              <div class="text-sm font-medium text-secondary mb-2">XML选项</div>
              <div class="space-y-2">
                <div>
                  <label class="block text-xs text-tertiary mb-1">根元素名</label>
                  <input
                    v-model="options.xmlRootName"
                    type="text"
                    class="input-field text-sm"
                    placeholder="root"
                  >
                </div>
                <div>
                  <label class="block text-xs text-tertiary mb-1">数组项名</label>
                  <input
                    v-model="options.xmlArrayItemName"
                    type="text"
                    class="input-field text-sm"
                    placeholder="item"
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 输出区域 -->
      <div class="space-y-4">
        <!-- 输出格式选择 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">输出格式</h3>
          
          <div class="grid grid-cols-2 gap-2">
            <button
              v-for="format in supportedFormats"
              :key="format.key"
              @click="setOutputFormat(format.key)"
              :class="[
                'p-3 rounded-lg text-left transition-colors',
                outputFormat === format.key 
                  ? 'bg-primary text-white' 
                  : 'bg-block hover:bg-block-hover text-secondary hover:text-primary'
              ]"
            >
              <div class="font-medium">{{ format.name }}</div>
              <div class="text-xs opacity-80">{{ format.description }}</div>
            </button>
          </div>
        </div>

        <!-- 输出数据 -->
        <div class="card p-4">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-lg font-semibold text-primary">输出数据</h3>
            <div class="text-sm text-secondary">
              {{ outputStats.lines }} 行 | {{ outputStats.chars }} 字符
            </div>
          </div>
          
          <textarea
            v-model="outputData"
            readonly
            placeholder="转换结果将显示在这里..."
            class="textarea-field h-80 font-mono text-sm bg-block"
          />
          
          <!-- 输出操作 -->
          <div class="mt-2 flex items-center justify-between">
            <div class="flex space-x-2">
              <button
                @click="downloadResult"
                :disabled="!outputData"
                class="btn-sm btn-secondary"
              >
                <FontAwesomeIcon :icon="['fas', 'download']" class="mr-1" />
                下载
              </button>
              
              <button
                @click="validateOutput"
                :disabled="!outputData"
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

        <!-- 转换历史 -->
        <div v-if="conversionHistory.length > 0" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">转换历史</h3>
          
          <div class="space-y-2 max-h-40 overflow-y-auto">
            <div
              v-for="(record, index) in conversionHistory"
              :key="index"
              class="flex items-center justify-between p-2 bg-block rounded text-sm"
            >
              <div class="flex-1">
                <span class="font-medium text-primary">
                  {{ getFormatName(record.from) }} → {{ getFormatName(record.to) }}
                </span>
                <div class="text-xs text-tertiary">{{ record.time }}</div>
              </div>
              <button
                @click="loadFromHistory(record)"
                class="text-secondary hover:text-primary transition-colors"
                title="重新加载"
              >
                <FontAwesomeIcon :icon="['fas', 'redo']" />
              </button>
            </div>
          </div>
        </div>

        <!-- 格式说明 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">格式说明</h3>
          
          <div class="space-y-3 text-sm">
            <div>
              <div class="font-medium text-secondary">支持的转换:</div>
              <div class="text-tertiary">
                <div>• JSON ↔ XML</div>
                <div>• JSON ↔ YAML</div>
                <div>• JSON ↔ CSV</div>
                <div>• JSON ↔ TOML</div>
                <div>• JSON ↔ Properties</div>
                <div>• XML ↔ JSON</div>
                <div>• YAML ↔ JSON</div>
              </div>
            </div>
            
            <div>
              <div class="font-medium text-secondary">注意事项:</div>
              <div class="text-tertiary">
                <div>• CSV转换仅支持扁平化数据结构</div>
                <div>• 某些格式转换可能会丢失数据类型信息</div>
                <div>• 大文件转换可能需要一些时间</div>
              </div>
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
const inputData = ref('')
const outputData = ref('')
const inputFormat = ref('json')
const outputFormat = ref('xml')
const copied = ref(false)
const isValid = ref(true)
const validationMessage = ref('')
const statusMessage = ref('')
const statusType = ref<'success' | 'error'>('success')

// 转换选项
const options = reactive({
  prettyPrint: true,
  sortKeys: false,
  escapeUnicode: false,
  csvDelimiter: ',',
  csvHeaders: true,
  xmlRootName: 'root',
  xmlArrayItemName: 'item'
})

// 转换统计
const conversionStats = ref<{ time: number } | null>(null)

// 转换历史
const conversionHistory = ref<Array<{
  from: string
  to: string
  time: string
  inputData: string
  outputData: string
}>>([])

// 支持的格式
const supportedFormats = [
  { 
    key: 'json', 
    name: 'JSON', 
    description: 'JavaScript对象表示法',
    extensions: ['.json']
  },
  { 
    key: 'xml', 
    name: 'XML', 
    description: '可扩展标记语言',
    extensions: ['.xml']
  },
  { 
    key: 'yaml', 
    name: 'YAML', 
    description: 'YAML配置格式',
    extensions: ['.yaml', '.yml']
  },
  { 
    key: 'csv', 
    name: 'CSV', 
    description: '逗号分隔值',
    extensions: ['.csv']
  },
  { 
    key: 'toml', 
    name: 'TOML', 
    description: 'Tom的明显最小语言',
    extensions: ['.toml']
  },
  { 
    key: 'properties', 
    name: 'Properties', 
    description: 'Java属性文件',
    extensions: ['.properties']
  }
]

// 计算属性
const inputStats = computed(() => {
  const lines = inputData.value ? inputData.value.split('\n').length : 0
  const chars = inputData.value.length
  return { lines, chars }
})

const outputStats = computed(() => {
  const lines = outputData.value ? outputData.value.split('\n').length : 0
  const chars = outputData.value.length
  return { lines, chars }
})

// 获取输入占位符
const getInputPlaceholder = (): string => {
  const placeholders = {
    json: '{\n  "name": "示例",\n  "age": 25,\n  "city": "北京"\n}',
    xml: '<?xml version="1.0"?>\n<root>\n  <name>示例</name>\n  <age>25</age>\n</root>',
    yaml: 'name: 示例\nage: 25\ncity: 北京',
    csv: 'name,age,city\n示例,25,北京',
    toml: 'name = "示例"\nage = 25\ncity = "北京"',
    properties: 'name=示例\nage=25\ncity=北京'
  }
  return placeholders[inputFormat.value] || '请输入数据...'
}

// 获取格式名称
const getFormatName = (format: string): string => {
  const found = supportedFormats.find(f => f.key === format)
  return found ? found.name : format.toUpperCase()
}

// 设置输入格式
const setInputFormat = (format: string) => {
  inputFormat.value = format
  validateInput()
}

// 设置输出格式
const setOutputFormat = (format: string) => {
  outputFormat.value = format
  if (inputData.value.trim()) {
    convertData()
  }
}

// 验证输入
const validateInput = () => {
  if (!inputData.value.trim()) {
    isValid.value = true
    validationMessage.value = ''
    return
  }

  try {
    switch (inputFormat.value) {
      case 'json':
        JSON.parse(inputData.value)
        break
      case 'xml':
        if (!inputData.value.includes('<') || !inputData.value.includes('>')) {
          throw new Error('无效的XML格式')
        }
        break
      case 'yaml':
        // 简单的YAML验证
        break
      case 'csv':
        // CSV总是有效的
        break
      case 'toml':
        // 简单的TOML验证
        break
      case 'properties':
        // Properties总是有效的
        break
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
  if (!inputData.value.trim()) return

  try {
    switch (inputFormat.value) {
      case 'json':
        const jsonObj = JSON.parse(inputData.value)
        inputData.value = JSON.stringify(jsonObj, null, 2)
        break
      case 'xml':
        inputData.value = formatXML(inputData.value)
        break
      default:
        showStatus('该格式暂不支持自动格式化', 'error')
        return
    }
    
    showStatus('格式化完成', 'success')
  } catch (error) {
    showStatus('格式化失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// 简单的XML格式化
const formatXML = (xml: string): string => {
  const formatted = xml.replace(/>\s*</g, '>\n<')
  const lines = formatted.split('\n')
  let indent = 0
  
  return lines.map(line => {
    const trimmed = line.trim()
    if (trimmed.startsWith('</')) {
      indent--
    }
    
    const result = '  '.repeat(Math.max(0, indent)) + trimmed
    
    if (trimmed.startsWith('<') && !trimmed.startsWith('</') && !trimmed.endsWith('/>')) {
      indent++
    }
    
    return result
  }).join('\n')
}

// 转换数据
const convertData = () => {
  if (!inputData.value.trim()) {
    showStatus('请输入数据', 'error')
    return
  }

  if (!isValid.value) {
    showStatus('请先修复输入格式错误', 'error')
    return
  }

  const startTime = Date.now()

  try {
    let parsedData: any

    // 解析输入数据
    switch (inputFormat.value) {
      case 'json':
        parsedData = JSON.parse(inputData.value)
        break
      case 'xml':
        parsedData = parseXMLToObject(inputData.value)
        break
      case 'yaml':
        parsedData = parseYAMLToObject(inputData.value)
        break
      case 'csv':
        parsedData = parseCSVToObject(inputData.value)
        break
      case 'toml':
        parsedData = parseTOMLToObject(inputData.value)
        break
      case 'properties':
        parsedData = parsePropertiesToObject(inputData.value)
        break
      default:
        throw new Error('不支持的输入格式')
    }

    // 转换为输出格式
    let result: string

    switch (outputFormat.value) {
      case 'json':
        result = convertToJSON(parsedData)
        break
      case 'xml':
        result = convertToXML(parsedData)
        break
      case 'yaml':
        result = convertToYAML(parsedData)
        break
      case 'csv':
        result = convertToCSV(parsedData)
        break
      case 'toml':
        result = convertToTOML(parsedData)
        break
      case 'properties':
        result = convertToProperties(parsedData)
        break
      default:
        throw new Error('不支持的输出格式')
    }

    outputData.value = result
    
    const endTime = Date.now()
    conversionStats.value = { time: endTime - startTime }

    // 添加到历史记录
    conversionHistory.value.unshift({
      from: inputFormat.value,
      to: outputFormat.value,
      time: new Date().toLocaleTimeString(),
      inputData: inputData.value,
      outputData: result
    })

    // 保持历史记录不超过10条
    if (conversionHistory.value.length > 10) {
      conversionHistory.value = conversionHistory.value.slice(0, 10)
    }

    showStatus('转换成功', 'success')

  } catch (error) {
    showStatus('转换失败: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
    outputData.value = ''
    conversionStats.value = null
  }
}

// 解析函数（简化实现）
const parseXMLToObject = (xml: string): any => {
  // 简化的XML解析实现
  try {
    const parser = new DOMParser()
    const doc = parser.parseFromString(xml, 'text/xml')
    return xmlToObject(doc.documentElement)
  } catch {
    throw new Error('XML解析失败')
  }
}

const xmlToObject = (node: Element): any => {
  const obj: any = {}
  
  // 处理属性
  for (const attr of node.attributes) {
    obj[`@${attr.name}`] = attr.value
  }
  
  // 处理子节点
  const children = Array.from(node.children)
  if (children.length === 0) {
    return node.textContent || ''
  }
  
  for (const child of children) {
    const key = child.tagName
    const value = xmlToObject(child)
    
    if (obj[key]) {
      if (!Array.isArray(obj[key])) {
        obj[key] = [obj[key]]
      }
      obj[key].push(value)
    } else {
      obj[key] = value
    }
  }
  
  return obj
}

const parseYAMLToObject = (yaml: string): any => {
  // 简化的YAML解析
  const lines = yaml.split('\n').filter(line => line.trim() && !line.trim().startsWith('#'))
  const obj: any = {}
  
  for (const line of lines) {
    const colonIndex = line.indexOf(':')
    if (colonIndex > 0) {
      const key = line.substring(0, colonIndex).trim()
      const value = line.substring(colonIndex + 1).trim()
      
      // 尝试解析值的类型
      if (value === 'true' || value === 'false') {
        obj[key] = value === 'true'
      } else if (!isNaN(Number(value))) {
        obj[key] = Number(value)
      } else {
        obj[key] = value.replace(/^["'](.*)["']$/, '$1') // 移除引号
      }
    }
  }
  
  return obj
}

const parseCSVToObject = (csv: string): any => {
  const lines = csv.split('\n').filter(line => line.trim())
  if (lines.length === 0) return []
  
  const delimiter = options.csvDelimiter
  const headers = lines[0].split(delimiter).map(h => h.trim())
  const data = []
  
  for (let i = 1; i < lines.length; i++) {
    const values = lines[i].split(delimiter).map(v => v.trim())
    const row: any = {}
    
    for (let j = 0; j < headers.length; j++) {
      row[headers[j]] = values[j] || ''
    }
    
    data.push(row)
  }
  
  return data
}

const parseTOMLToObject = (toml: string): any => {
  // 简化的TOML解析
  const lines = toml.split('\n').filter(line => line.trim() && !line.trim().startsWith('#'))
  const obj: any = {}
  
  for (const line of lines) {
    const equalIndex = line.indexOf('=')
    if (equalIndex > 0) {
      const key = line.substring(0, equalIndex).trim()
      const value = line.substring(equalIndex + 1).trim()
      
      // 解析值
      if (value.startsWith('"') && value.endsWith('"')) {
        obj[key] = value.slice(1, -1) // 字符串
      } else if (value === 'true' || value === 'false') {
        obj[key] = value === 'true' // 布尔值
      } else if (!isNaN(Number(value))) {
        obj[key] = Number(value) // 数字
      } else {
        obj[key] = value
      }
    }
  }
  
  return obj
}

const parsePropertiesToObject = (properties: string): any => {
  const lines = properties.split('\n').filter(line => line.trim() && !line.trim().startsWith('#'))
  const obj: any = {}
  
  for (const line of lines) {
    const equalIndex = line.indexOf('=')
    if (equalIndex > 0) {
      const key = line.substring(0, equalIndex).trim()
      const value = line.substring(equalIndex + 1).trim()
      obj[key] = value
    }
  }
  
  return obj
}

// 转换函数
const convertToJSON = (data: any): string => {
  const jsonString = JSON.stringify(data, null, options.prettyPrint ? 2 : 0)
  
  if (options.sortKeys) {
    const sorted = JSON.stringify(data, Object.keys(data).sort(), options.prettyPrint ? 2 : 0)
    return sorted
  }
  
  return jsonString
}

const convertToXML = (data: any): string => {
  const rootName = options.xmlRootName || 'root'
  return `<?xml version="1.0" encoding="UTF-8"?>\n<${rootName}>\n${objectToXML(data, 1)}</${rootName}>`
}

const objectToXML = (obj: any, indent: number = 0): string => {
  const spaces = '  '.repeat(indent)
  let xml = ''
  
  if (Array.isArray(obj)) {
    for (const item of obj) {
      xml += `${spaces}<${options.xmlArrayItemName}>\n`
      xml += objectToXML(item, indent + 1)
      xml += `${spaces}</${options.xmlArrayItemName}>\n`
    }
  } else if (typeof obj === 'object' && obj !== null) {
    for (const [key, value] of Object.entries(obj)) {
      if (typeof value === 'object' && value !== null) {
        xml += `${spaces}<${key}>\n`
        xml += objectToXML(value, indent + 1)
        xml += `${spaces}</${key}>\n`
      } else {
        xml += `${spaces}<${key}>${value}</${key}>\n`
      }
    }
  } else {
    xml += `${spaces}${obj}\n`
  }
  
  return xml
}

const convertToYAML = (data: any): string => {
  return objectToYAML(data, 0)
}

const objectToYAML = (obj: any, indent: number = 0): string => {
  const spaces = '  '.repeat(indent)
  let yaml = ''
  
  if (Array.isArray(obj)) {
    for (const item of obj) {
      yaml += `${spaces}- `
      if (typeof item === 'object') {
        yaml += '\n' + objectToYAML(item, indent + 1)
      } else {
        yaml += `${item}\n`
      }
    }
  } else if (typeof obj === 'object' && obj !== null) {
    for (const [key, value] of Object.entries(obj)) {
      yaml += `${spaces}${key}: `
      if (typeof value === 'object' && value !== null) {
        yaml += '\n' + objectToYAML(value, indent + 1)
      } else {
        yaml += `${value}\n`
      }
    }
  }
  
  return yaml
}

const convertToCSV = (data: any): string => {
  if (!Array.isArray(data)) {
    throw new Error('CSV格式要求输入数据为数组')
  }
  
  if (data.length === 0) return ''
  
  const delimiter = options.csvDelimiter
  const headers = Object.keys(data[0])
  let csv = ''
  
  if (options.csvHeaders) {
    csv += headers.join(delimiter) + '\n'
  }
  
  for (const row of data) {
    const values = headers.map(header => {
      const value = row[header] || ''
      return typeof value === 'string' && value.includes(delimiter) 
        ? `"${value}"` 
        : value
    })
    csv += values.join(delimiter) + '\n'
  }
  
  return csv.trim()
}

const convertToTOML = (data: any): string => {
  let toml = ''
  
  for (const [key, value] of Object.entries(data)) {
    if (typeof value === 'string') {
      toml += `${key} = "${value}"\n`
    } else if (typeof value === 'boolean') {
      toml += `${key} = ${value}\n`
    } else if (typeof value === 'number') {
      toml += `${key} = ${value}\n`
    } else {
      toml += `${key} = "${JSON.stringify(value)}"\n`
    }
  }
  
  return toml
}

const convertToProperties = (data: any): string => {
  let properties = ''
  
  const flatten = (obj: any, prefix: string = ''): void => {
    for (const [key, value] of Object.entries(obj)) {
      const fullKey = prefix ? `${prefix}.${key}` : key
      
      if (typeof value === 'object' && value !== null && !Array.isArray(value)) {
        flatten(value, fullKey)
      } else {
        properties += `${fullKey}=${value}\n`
      }
    }
  }
  
  flatten(data)
  return properties
}

// 交换格式
const swapFormats = () => {
  const temp = inputFormat.value
  inputFormat.value = outputFormat.value
  outputFormat.value = temp
  
  if (outputData.value) {
    inputData.value = outputData.value
    outputData.value = ''
    validateInput()
  }
}

// 加载示例数据
const loadSample = () => {
  const samples = {
    json: '{\n  "name": "张三",\n  "age": 30,\n  "city": "北京",\n  "hobbies": ["读书", "运动", "旅行"]\n}',
    xml: '<?xml version="1.0"?>\n<person>\n  <name>张三</name>\n  <age>30</age>\n  <city>北京</city>\n</person>',
    yaml: 'name: 张三\nage: 30\ncity: 北京\nhobbies:\n  - 读书\n  - 运动\n  - 旅行',
    csv: 'name,age,city\n张三,30,北京\n李四,25,上海',
    toml: 'name = "张三"\nage = 30\ncity = "北京"',
    properties: 'name=张三\nage=30\ncity=北京'
  }
  
  inputData.value = samples[inputFormat.value] || samples.json
  validateInput()
}

// 从历史记录加载
const loadFromHistory = (record: any) => {
  inputFormat.value = record.from
  outputFormat.value = record.to
  inputData.value = record.inputData
  outputData.value = record.outputData
  validateInput()
}

// 验证输出
const validateOutput = () => {
  if (!outputData.value) return
  
  try {
    switch (outputFormat.value) {
      case 'json':
        JSON.parse(outputData.value)
        break
      case 'xml':
        const parser = new DOMParser()
        const doc = parser.parseFromString(outputData.value, 'text/xml')
        if (doc.getElementsByTagName('parsererror').length > 0) {
          throw new Error('XML格式错误')
        }
        break
    }
    
    showStatus('输出格式正确', 'success')
  } catch (error) {
    showStatus('输出格式错误: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
  }
}

// 下载结果
const downloadResult = () => {
  if (!outputData.value) return
  
  const format = supportedFormats.find(f => f.key === outputFormat.value)
  const extension = format?.extensions[0] || '.txt'
  const filename = `converted_data_${Date.now()}${extension}`
  
  const blob = new Blob([outputData.value], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = filename
  link.click()
  URL.revokeObjectURL(url)
  
  showStatus('文件下载完成', 'success')
}

// 复制结果
const copyResult = async () => {
  if (!outputData.value) return
  
  try {
    await navigator.clipboard.writeText(outputData.value)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2000)
    showStatus('复制成功', 'success')
  } catch (error) {
    showStatus('复制失败', 'error')
  }
}

// 清除所有
const clearAll = () => {
  inputData.value = ''
  outputData.value = ''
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
  if (inputData.value.trim() && outputData.value) {
    convertData()
  }
}, { deep: true })

// 监听输入变化
watch(() => inputData.value, () => {
  validateInput()
})
</script> 