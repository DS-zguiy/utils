<template>
  <div class="space-y-6">
    <!-- JWT 输入区域 -->
    <div class="card p-6">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-lg font-medium text-primary">JWT 解码器</h2>
        <div class="flex gap-2">
          <button @click="loadExample" class="btn-secondary text-sm">
            <FontAwesomeIcon :icon="['fas', 'sync']" class="mr-1" />
            示例
          </button>
          <button @click="clearAll" class="btn-secondary text-sm">
            <FontAwesomeIcon :icon="['fas', 'eraser']" class="mr-1" />
            清空
          </button>
        </div>
      </div>
      
      <div class="space-y-4">
        <div>
          <label class="block text-sm text-secondary font-medium mb-2">JWT Token</label>
          <textarea
            v-model="jwtToken"
            class="textarea-field h-24 w-full resize-none font-mono text-sm"
            placeholder="粘贴你的 JWT token 到这里..."
          />
        </div>
        
        <!-- 错误和成功消息 -->
        <div v-if="error" class="p-3 bg-red-900/20 border border-red-700/30 text-error rounded-lg">
          <FontAwesomeIcon :icon="['fas', 'exclamation-triangle']" class="mr-2" />
          {{ error }}
        </div>
        
        <div v-if="success" class="p-3 bg-green-900/20 border border-green-700/30 text-green-400 rounded-lg">
          <FontAwesomeIcon :icon="['fas', 'check']" class="mr-2" />
          {{ success }}
        </div>
      </div>
    </div>

    <!-- JWT 信息展示 -->
    <div v-if="decodedJwt" class="space-y-6">
      <!-- Token 状态信息 -->
      <div class="card p-6">
        <h3 class="text-md font-medium text-primary mb-4">Token 状态</h3>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <!-- 过期状态 -->
          <div class="bg-block rounded-lg p-4">
            <div class="text-sm text-secondary mb-1">过期状态</div>
            <div :class="getExpirationStatusClass()">
              {{ getExpirationStatusText() }}
            </div>
            <div v-if="decodedJwt.expiresIn" class="text-xs text-tertiary mt-1">
              剩余: {{ decodedJwt.expiresIn }}
            </div>
          </div>
          
          <!-- 算法 -->
          <div class="bg-block rounded-lg p-4">
            <div class="text-sm text-secondary mb-1">签名算法</div>
            <div class="text-sm font-medium text-primary">
              {{ decodedJwt.header.alg }}
            </div>
          </div>
          
          <!-- 类型 -->
          <div class="bg-block rounded-lg p-4">
            <div class="text-sm text-secondary mb-1">Token 类型</div>
            <div class="text-sm font-medium text-primary">
              {{ decodedJwt.header.typ }}
            </div>
          </div>
        </div>
      </div>

      <!-- Token 可视化 -->
      <div class="card p-6">
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-md font-medium text-primary">Token 结构</h3>
          <button
            @click="showTokenParts = !showTokenParts"
            class="btn-secondary text-sm"
          >
            {{ showTokenParts ? '隐藏结构' : '显示结构' }}
          </button>
        </div>
        
        <div v-if="showTokenParts" class="space-y-3">
          <div class="text-xs text-tertiary">JWT由三部分组成，用"."分隔：</div>
          
          <div class="grid grid-cols-1 gap-2 font-mono text-xs">
            <div class="flex items-center gap-2">
              <span class="bg-blue-500 text-white px-2 py-1 rounded">Header</span>
              <span class="text-secondary break-all">{{ getTokenParts().header }}</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="bg-purple-500 text-white px-2 py-1 rounded">Payload</span>
              <span class="text-secondary break-all">{{ getTokenParts().payload }}</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="bg-green-500 text-white px-2 py-1 rounded">Signature</span>
              <span class="text-secondary break-all">{{ getTokenParts().signature }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- JWT 内容标签页 -->
      <div class="card p-6">
        <div class="flex items-center justify-between mb-4">
          <div class="flex border-b border-gray-200">
            <button
              v-for="tab in tabs"
              :key="tab"
              :class="[
                'px-4 py-2 font-medium text-sm transition-colors',
                activeTab === tab 
                  ? 'text-primary border-b-2 border-primary' 
                  : 'text-tertiary hover:text-secondary'
              ]"
              @click="activeTab = tab"
            >
              {{ getTabLabel(tab) }}
            </button>
          </div>
          
          <button
            @click="copyToClipboard"
            class="btn-secondary text-sm"
          >
            <FontAwesomeIcon :icon="copied ? ['fas', 'check'] : ['fas', 'copy']" class="mr-1" />
            {{ copied ? '已复制' : '复制' }}
          </button>
        </div>
        
        <!-- 内容显示 -->
        <div class="bg-block border border-gray-200 rounded-lg">
          <pre class="h-80 p-4 overflow-auto text-sm font-mono whitespace-pre-wrap">{{ getCurrentTabContent() }}</pre>
        </div>
      </div>

      <!-- Payload 关键信息 -->
      <div v-if="activeTab === 'payload'" class="card p-6">
        <h3 class="text-md font-medium text-primary mb-4">Payload 关键信息</h3>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- 标准声明 -->
          <div v-if="hasStandardClaims()" class="space-y-3">
            <h4 class="text-sm font-medium text-secondary">标准声明</h4>
            
            <div v-if="decodedJwt.payload.sub" class="bg-block rounded-lg p-3">
              <div class="text-xs text-tertiary">Subject (sub)</div>
              <div class="text-sm text-primary font-mono">{{ decodedJwt.payload.sub }}</div>
            </div>
            
            <div v-if="decodedJwt.payload.iat" class="bg-block rounded-lg p-3">
              <div class="text-xs text-tertiary">Issued At (iat)</div>
              <div class="text-sm text-primary">{{ formatTimestamp(decodedJwt.payload.iat) }}</div>
            </div>
            
            <div v-if="decodedJwt.payload.exp" class="bg-block rounded-lg p-3">
              <div class="text-xs text-tertiary">Expiration (exp)</div>
              <div class="text-sm text-primary">{{ formatTimestamp(decodedJwt.payload.exp) }}</div>
            </div>
          </div>
          
          <!-- 自定义声明 -->
          <div class="space-y-3">
            <h4 class="text-sm font-medium text-secondary">自定义声明</h4>
            <div class="space-y-2">
              <div
                v-for="[key, value] in getCustomClaims()"
                :key="key"
                class="bg-block rounded-lg p-3"
              >
                <div class="text-xs text-tertiary">{{ key }}</div>
                <div class="text-sm text-primary font-mono break-all">
                  {{ formatValue(value) }}
                </div>
              </div>
            </div>
            
            <div v-if="getCustomClaims().length === 0" class="text-sm text-tertiary text-center py-4">
              暂无自定义声明
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 使用说明 -->
    <div v-if="!decodedJwt" class="card p-6">
      <h3 class="text-md font-medium text-primary mb-4">
        <FontAwesomeIcon :icon="['fas', 'info-circle']" class="mr-2" />
        使用说明
      </h3>
      
      <div class="text-sm text-secondary space-y-2">
        <p>• JWT（JSON Web Token）是一种开放标准（RFC 7519），用于在各方之间安全地传输信息</p>
        <p>• JWT由三部分组成：Header（头部）、Payload（载荷）和Signature（签名）</p>
        <p>• 这个工具只解码JWT内容，不验证签名的有效性</p>
        <p>• 请不要在这里输入包含敏感信息的生产环境JWT</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'

// JWT 结构接口
interface JwtPayload {
  exp?: number
  iat?: number
  sub?: string
  [key: string]: unknown
}

interface JwtHeader {
  alg: string
  typ: string
  [key: string]: unknown
}

interface DecodedJwt {
  header: JwtHeader
  payload: JwtPayload
  signature: string
  isValid: boolean
  expirationStatus: 'valid' | 'expired' | 'not-set'
  expiresIn?: string
}

// 响应式状态
const jwtToken = ref('')
const decodedJwt = ref<DecodedJwt | null>(null)
const activeTab = ref<'header' | 'payload' | 'signature'>('payload')
const error = ref('')
const success = ref('')
const copied = ref(false)
const showTokenParts = ref(false)

// 标签页选项
const tabs: ('header' | 'payload' | 'signature')[] = ['header', 'payload', 'signature']

// 标准JWT声明字段
const standardClaims = ['iss', 'sub', 'aud', 'exp', 'nbf', 'iat', 'jti']

// 获取标签页标签
const getTabLabel = (tab: 'header' | 'payload' | 'signature'): string => {
  const labels = {
    header: 'Header (头部)',
    payload: 'Payload (载荷)',
    signature: 'Signature (签名)'
  }
  return labels[tab]
}

// 获取当前标签页内容
const getCurrentTabContent = (): string => {
  if (!decodedJwt.value) return ''
  
  switch (activeTab.value) {
    case 'header':
      return JSON.stringify(decodedJwt.value.header, null, 2)
    case 'payload':
      return JSON.stringify(decodedJwt.value.payload, null, 2)
    case 'signature':
      return decodedJwt.value.signature
    default:
      return ''
  }
}

// 获取过期状态样式类
const getExpirationStatusClass = (): string => {
  if (!decodedJwt.value) return ''
  
  const status = decodedJwt.value.expirationStatus
  if (status === 'valid') return 'px-2 py-1 rounded-md text-xs bg-green-900/20 text-green-400'
  if (status === 'expired') return 'px-2 py-1 rounded-md text-xs bg-red-900/20 text-error'
  return 'px-2 py-1 rounded-md text-xs bg-gray-500/20 text-tertiary'
}

// 获取过期状态文本
const getExpirationStatusText = (): string => {
  if (!decodedJwt.value) return ''
  
  const status = decodedJwt.value.expirationStatus
  if (status === 'valid') return '有效'
  if (status === 'expired') return '已过期'
  return '未设置过期时间'
}

// 检查是否有标准声明
const hasStandardClaims = (): boolean => {
  if (!decodedJwt.value?.payload) return false
  
  return standardClaims.some(claim => 
    decodedJwt.value?.payload[claim] !== undefined
  )
}

// 获取自定义声明
const getCustomClaims = (): [string, unknown][] => {
  if (!decodedJwt.value?.payload) return []
  
  return Object.entries(decodedJwt.value.payload).filter(
    ([key]) => !standardClaims.includes(key)
  )
}

// 获取Token各部分
const getTokenParts = () => {
  if (!jwtToken.value) return { header: '', payload: '', signature: '' }
  
  const parts = jwtToken.value.split('.')
  return {
    header: parts[0] || '',
    payload: parts[1] || '',
    signature: parts[2] || ''
  }
}

// 格式化时间戳
const formatTimestamp = (timestamp: number): string => {
  const date = new Date(timestamp * 1000)
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
}

// 格式化值
const formatValue = (value: unknown): string => {
  if (typeof value === 'string') return value
  if (typeof value === 'number') return value.toString()
  if (typeof value === 'boolean') return value.toString()
  return JSON.stringify(value)
}

// Base64 URL解码
const base64UrlDecode = (str: string): string => {
  // 替换URL安全Base64字符为标准Base64
  let base64 = str.replace(/-/g, '+').replace(/_/g, '/')
  // 添加填充字符
  while (base64.length % 4) {
    base64 += '='
  }
  
  try {
    // 解码
    return decodeURIComponent(
      atob(base64)
        .split('')
        .map(c => '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2))
        .join('')
    )
  } catch {
    throw new Error('无效的Base64编码')
  }
}

// 计算剩余时间
const getTimeRemaining = (expirationDate: Date): string => {
  const now = new Date()
  const diff = expirationDate.getTime() - now.getTime()
  
  if (diff <= 0) {
    return '已过期'
  }
  
  const days = Math.floor(diff / (1000 * 60 * 60 * 24))
  const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
  const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60))
  const seconds = Math.floor((diff % (1000 * 60)) / 1000)
  
  let timeStr = ''
  if (days > 0) timeStr += `${days}天 `
  if (hours > 0 || days > 0) timeStr += `${hours}小时 `
  if (minutes > 0 || hours > 0 || days > 0) timeStr += `${minutes}分钟 `
  timeStr += `${seconds}秒`
  
  return timeStr
}

// 解码JWT令牌
const decodeJwt = (token: string): DecodedJwt => {
  if (!token) {
    throw new Error('Token为空')
  }
  
  const parts = token.split('.')
  if (parts.length !== 3) {
    throw new Error('无效的JWT格式，应包含三个部分')
  }
  
  try {
    // 解码header和payload
    const header = JSON.parse(base64UrlDecode(parts[0])) as JwtHeader
    const payload = JSON.parse(base64UrlDecode(parts[1])) as JwtPayload
    const signature = parts[2]
    
    // 计算过期状态
    let expirationStatus: 'valid' | 'expired' | 'not-set' = 'not-set'
    let expiresIn: string | undefined
    
    if (payload.exp) {
      const expiration = new Date(payload.exp * 1000)
      const now = new Date()
      
      if (expiration > now) {
        expirationStatus = 'valid'
        expiresIn = getTimeRemaining(expiration)
      } else {
        expirationStatus = 'expired'
      }
    }
    
    // 简单验证
    const isValid = parts.length === 3 && !!parts[2]
    
    return {
      header,
      payload,
      signature,
      isValid,
      expirationStatus,
      expiresIn
    }
  } catch {
    throw new Error('解析失败，无效的JWT内容')
  }
}

// 复制当前标签内容到剪贴板
const copyToClipboard = async () => {
  if (!decodedJwt.value) return
  
  try {
    const content = getCurrentTabContent()
    await navigator.clipboard.writeText(content)
    copied.value = true
    success.value = '复制成功'
    
    setTimeout(() => {
      copied.value = false
      success.value = ''
    }, 2000)
  } catch (err) {
    console.error('复制失败:', err)
    error.value = '复制失败'
  }
}

// 清空所有内容
const clearAll = () => {
  jwtToken.value = ''
  decodedJwt.value = null
  error.value = ''
  success.value = ''
  copied.value = false
  showTokenParts.value = false
}

// 加载示例JWT
const loadExample = () => {
  // 创建一个示例JWT（不包含敏感信息）
  const header = { alg: 'HS256', typ: 'JWT' }
  const payload = {
    sub: 'user123',
    name: 'John Doe',
    iat: Math.floor(Date.now() / 1000),
    exp: Math.floor(Date.now() / 1000) + 3600, // 1小时后过期
    role: 'admin'
  }
  
  // 简单的Base64URL编码
  const base64UrlEncode = (obj: object): string => {
    return btoa(JSON.stringify(obj))
      .replace(/\+/g, '-')
      .replace(/\//g, '_')
      .replace(/=/g, '')
  }
  
  const encodedHeader = base64UrlEncode(header)
  const encodedPayload = base64UrlEncode(payload)
  const signature = 'example-signature-not-real'
  
  jwtToken.value = `${encodedHeader}.${encodedPayload}.${signature}`
  
  success.value = '示例JWT已加载'
  setTimeout(() => {
    success.value = ''
  }, 2000)
}

// 监听JWT变化并解析
watch(jwtToken, (newToken) => {
  if (!newToken.trim()) {
    decodedJwt.value = null
    error.value = ''
    return
  }
  
  try {
    const result = decodeJwt(newToken)
    decodedJwt.value = result
    error.value = ''
  } catch (err) {
    if (err instanceof Error) {
      error.value = err.message
    } else {
      error.value = '解析错误'
    }
    decodedJwt.value = null
  }
})
</script> 