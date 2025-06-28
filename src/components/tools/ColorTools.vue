<template>
  <div class="space-y-6">
    <!-- 主颜色输入和预览 -->
    <div class="card p-6">
      <h2 class="text-lg font-medium text-primary mb-4">颜色转换器</h2>
      
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- 颜色输入区域 -->
        <div class="space-y-4">
          <div>
            <label class="block text-sm text-secondary font-medium mb-2">选择颜色</label>
            <div class="flex items-center gap-3">
              <input
                v-model="mainColor"
                type="color"
                class="w-16 h-16 cursor-pointer rounded-md border-2 border-gray-300"
                @input="handleColorChange"
              />
              <div class="flex-1">
                <input
                  v-model="mainColor"
                  type="text"
                  class="input-field w-full"
                  placeholder="#6366F1"
                  @input="handleColorChange"
                />
              </div>
              <button
                @click="generateRandomColor"
                class="btn-secondary px-3 py-2"
              >
                <FontAwesomeIcon :icon="['fas', 'random']" />
              </button>
            </div>
          </div>
        </div>
        
        <!-- 颜色预览区域 -->
        <div class="space-y-4">
          <div>
            <label class="block text-sm text-secondary font-medium mb-2">颜色预览</label>
            <div 
              class="h-32 rounded-md flex items-center justify-center relative overflow-hidden border"
              :style="{ backgroundColor: mainColor }"
            >
              <div class="bg-black bg-opacity-40 px-4 py-2 rounded-md text-white">
                示例文本
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 颜色值显示和复制 -->
    <div class="card p-6">
      <h3 class="text-md font-medium text-primary mb-4">颜色值</h3>
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div
          v-for="(value, format) in colorValues"
          :key="format"
          class="bg-block rounded-lg p-4"
        >
          <div class="flex items-center justify-between mb-2">
            <h4 class="text-sm font-medium text-primary">{{ format.toUpperCase() }}</h4>
            <button
              @click="() => copyColorValue(format)"
              class="text-secondary hover:text-primary transition-colors"
            >
              <FontAwesomeIcon :icon="copiedFormat === format ? ['fas', 'check'] : ['fas', 'copy']" />
            </button>
          </div>
          <code class="text-xs font-mono text-secondary break-all">{{ value }}</code>
        </div>
      </div>
    </div>

    <!-- 颜色色阶 -->
    <div class="card p-6">
      <h3 class="text-md font-medium text-primary mb-4">颜色色阶</h3>
      
      <div class="grid grid-cols-5 md:grid-cols-9 gap-2">
        <div
          v-for="(shade, index) in colorShades"
          :key="index"
          class="h-16 rounded-md flex items-center justify-center transition-all duration-200 cursor-pointer hover:transform hover:scale-105 border"
          :style="{ backgroundColor: shade }"
          @click="() => selectShade(shade)"
        >
          <span class="text-xs font-mono text-white bg-black bg-opacity-40 px-1 rounded">
            {{ shade }}
          </span>
        </div>
      </div>
      
      <p class="text-xs text-tertiary mt-2">点击任意色阶来使用该颜色</p>
    </div>

    <!-- 和谐色彩 -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- 互补色 -->
      <div class="card p-6">
        <h3 class="text-md font-medium text-primary mb-4">互补色</h3>
        
        <div class="grid grid-cols-2 gap-2">
          <div
            v-for="(color, index) in complementaryColors"
            :key="index"
            class="h-24 rounded-md flex items-center justify-center transition-transform cursor-pointer hover:scale-105 border"
            :style="{ backgroundColor: color }"
            @click="() => selectShade(color)"
          >
            <span class="text-xs font-mono text-white bg-black bg-opacity-40 px-1 rounded">
              {{ color }}
            </span>
          </div>
        </div>
      </div>
      
      <!-- 邻近色 -->
      <div class="card p-6">
        <h3 class="text-md font-medium text-primary mb-4">邻近色</h3>
        
        <div class="grid grid-cols-3 gap-2">
          <div
            v-for="(color, index) in analogousColors"
            :key="index"
            class="h-24 rounded-md flex items-center justify-center transition-transform cursor-pointer hover:scale-105 border"
            :style="{ backgroundColor: color }"
            @click="() => selectShade(color)"
          >
            <span class="text-xs font-mono text-white bg-black bg-opacity-40 px-1 rounded">
              {{ color }}
            </span>
          </div>
        </div>
      </div>
    </div>

    <!-- 调色板 -->
    <div class="card p-6">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-md font-medium text-primary">我的调色板</h3>
        <button
          @click="showPaletteInput = !showPaletteInput"
          class="btn-secondary text-sm"
        >
          <FontAwesomeIcon :icon="['fas', 'plus']" class="mr-1" />
          添加颜色
        </button>
      </div>
      
      <!-- 添加新颜色输入 -->
      <div v-if="showPaletteInput" class="mb-4 p-4 bg-block rounded-lg">
        <div class="flex items-end gap-3">
          <div class="flex-1">
            <label class="block text-sm text-secondary font-medium mb-2">颜色名称</label>
            <input
              v-model="newPaletteName"
              type="text"
              class="input-field w-full"
              placeholder="输入颜色名称..."
              @keydown.enter="addToPalette"
            />
          </div>
          <button
            @click="addToPalette"
            class="btn-primary px-4 py-2"
            :disabled="!newPaletteName.trim()"
          >
            添加
          </button>
          <button
            @click="showPaletteInput = false"
            class="btn-secondary px-4 py-2"
          >
            取消
          </button>
        </div>
      </div>
      
      <!-- 调色板颜色列表 -->
      <div class="space-y-2">
        <div
          v-for="color in palette"
          :key="color.id"
          class="flex items-center justify-between p-2 rounded-md hover:bg-hover transition-colors"
        >
          <div class="flex items-center gap-3">
            <div
              class="w-8 h-8 rounded-md cursor-pointer border"
              :style="{ backgroundColor: color.hex }"
              @click="() => selectFromPalette(color.hex)"
            />
            <div>
              <div class="text-sm text-primary">{{ color.name }}</div>
              <div class="text-xs text-secondary font-mono">{{ color.hex }}</div>
            </div>
          </div>
          <div class="flex items-center gap-2">
            <button
              @click="() => copyColorValue('hex', color.hex)"
              class="text-secondary hover:text-primary transition-colors"
            >
              <FontAwesomeIcon :icon="['fas', 'copy']" />
            </button>
            <button
              @click="() => removeFromPalette(color.id)"
              class="text-secondary hover:text-error transition-colors"
            >
              <FontAwesomeIcon :icon="['fas', 'trash']" />
            </button>
          </div>
        </div>
      </div>
      
      <div v-if="palette.length === 0" class="text-center py-8 text-tertiary">
        <FontAwesomeIcon :icon="['fas', 'info-circle']" class="mb-2" />
        <div>暂无保存的颜色，点击"添加颜色"开始创建调色板</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'

// 调色板颜色类型
interface PaletteColor {
  id: string
  hex: string
  name: string
}

// 响应式状态
const mainColor = ref('#6366F1')
const colorShades = ref<string[]>([])
const complementaryColors = ref<string[]>([])
const analogousColors = ref<string[]>([])
const palette = ref<PaletteColor[]>([])
const showPaletteInput = ref(false)
const newPaletteName = ref('')
const copiedFormat = ref<string | null>(null)

// 计算颜色值
const colorValues = computed(() => {
  const hex = mainColor.value
  const rgb = hexToRgb(hex)
  const hsl = rgbToHsl(rgb[0], rgb[1], rgb[2])
  
  return {
    hex: hex,
    rgb: `rgb(${rgb[0]}, ${rgb[1]}, ${rgb[2]})`,
    hsl: `hsl(${Math.round(hsl[0])}, ${Math.round(hsl[1] * 100)}%, ${Math.round(hsl[2] * 100)}%)`
  }
})

// 颜色转换函数
const hexToRgb = (hex: string): [number, number, number] => {
  const r = parseInt(hex.slice(1, 3), 16)
  const g = parseInt(hex.slice(3, 5), 16)
  const b = parseInt(hex.slice(5, 7), 16)
  return [r, g, b]
}

const rgbToHsl = (r: number, g: number, b: number): [number, number, number] => {
  r /= 255
  g /= 255
  b /= 255
  
  const max = Math.max(r, g, b)
  const min = Math.min(r, g, b)
  const diff = max - min
  
  let h = 0
  if (max === min) {
    h = 0
  } else if (max === r) {
    h = ((g - b) / diff + (g < b ? 6 : 0)) * 60
  } else if (max === g) {
    h = ((b - r) / diff + 2) * 60
  } else {
    h = ((r - g) / diff + 4) * 60
  }
  
  const l = (max + min) / 2
  const s = diff === 0 ? 0 : diff / (1 - Math.abs(2 * l - 1))
  
  return [h, s, l]
}

const hslToRgb = (h: number, s: number, l: number): [number, number, number] => {
  h /= 360
  
  const hue2rgb = (p: number, q: number, t: number) => {
    if (t < 0) t += 1
    if (t > 1) t -= 1
    if (t < 1/6) return p + (q - p) * 6 * t
    if (t < 1/2) return q
    if (t < 2/3) return p + (q - p) * (2/3 - t) * 6
    return p
  }
  
  if (s === 0) {
    return [l * 255, l * 255, l * 255]
  }
  
  const q = l < 0.5 ? l * (1 + s) : l + s - l * s
  const p = 2 * l - q
  
  const r = hue2rgb(p, q, h + 1/3)
  const g = hue2rgb(p, q, h)
  const b = hue2rgb(p, q, h - 1/3)
  
  return [Math.round(r * 255), Math.round(g * 255), Math.round(b * 255)]
}

const rgbToHex = (r: number, g: number, b: number): string => {
  return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`
}

// 计算颜色变体
const calculateColorShades = (hexColor: string) => {
  const shades: string[] = []
  const [r, g, b] = hexToRgb(hexColor)
  
  // 创建9个亮度变体
  for (let i = 0.1; i <= 0.9; i += 0.1) {
    const factor = i
    const newR = Math.round(r * factor)
    const newG = Math.round(g * factor)
    const newB = Math.round(b * factor)
    
    const newHex = rgbToHex(newR, newG, newB)
    shades.push(newHex)
  }
  
  colorShades.value = shades.reverse()
}

// 计算互补色和邻近色
const calculateHarmonicColors = (hexColor: string) => {
  const [r, g, b] = hexToRgb(hexColor)
  const [h, s, l] = rgbToHsl(r, g, b)
  
  // 互补色
  const complementaryH = (h + 180) % 360
  const complementaryRgb = hslToRgb(complementaryH, s, l)
  const complementaryHex = rgbToHex(complementaryRgb[0], complementaryRgb[1], complementaryRgb[2])
  complementaryColors.value = [hexColor, complementaryHex]
  
  // 邻近色
  const analogous = []
  for (let offset of [-30, 0, 30]) {
    const analogousH = (h + offset + 360) % 360
    const analogousRgb = hslToRgb(analogousH, s, l)
    const analogousHex = rgbToHex(analogousRgb[0], analogousRgb[1], analogousRgb[2])
    analogous.push(analogousHex)
  }
  analogousColors.value = analogous
}

// 更新所有颜色计算
const updateColorValues = (color: string) => {
  if (!/^#[0-9A-Fa-f]{6}$/.test(color)) {
    return
  }
  
  calculateColorShades(color)
  calculateHarmonicColors(color)
}

// 事件处理
const handleColorChange = () => {
  updateColorValues(mainColor.value)
}

const copyColorValue = async (format: string, customValue?: string) => {
  try {
    const value = customValue || colorValues.value[format as keyof typeof colorValues.value]
    await navigator.clipboard.writeText(value)
    copiedFormat.value = format
    setTimeout(() => {
      copiedFormat.value = null
    }, 2000)
  } catch (error) {
    console.error('复制失败:', error)
  }
}

const selectShade = (color: string) => {
  mainColor.value = color
  updateColorValues(color)
}

const selectFromPalette = (hex: string) => {
  mainColor.value = hex
  updateColorValues(hex)
}

const generateRandomColor = () => {
  const randomColor = `#${Math.floor(Math.random()*16777215).toString(16).padStart(6, '0')}`
  mainColor.value = randomColor
  updateColorValues(randomColor)
}

// 调色板管理
const addToPalette = () => {
  if (!newPaletteName.value.trim()) return
  
  const newColor: PaletteColor = {
    id: Date.now().toString(),
    hex: mainColor.value,
    name: newPaletteName.value.trim()
  }
  
  palette.value.push(newColor)
  newPaletteName.value = ''
  showPaletteInput.value = false
  
  // 保存到本地存储
  savePalette()
}

const removeFromPalette = (id: string) => {
  palette.value = palette.value.filter(color => color.id !== id)
  savePalette()
}

const savePalette = () => {
  localStorage.setItem('colorPalette', JSON.stringify(palette.value))
}

const loadPalette = () => {
  const saved = localStorage.getItem('colorPalette')
  if (saved) {
    palette.value = JSON.parse(saved)
  } else {
    // 默认示例调色板
    palette.value = [
      { id: 'primary', hex: '#6366F1', name: '主色' },
      { id: 'secondary', hex: '#8B5CF6', name: '辅助色' },
      { id: 'accent', hex: '#EC4899', name: '强调色' },
      { id: 'dark', hex: '#1E293B', name: '深色' },
      { id: 'light', hex: '#F1F5F9', name: '浅色' }
    ]
  }
}

// 监听主颜色变化
watch(mainColor, (newColor) => {
  updateColorValues(newColor)
})

// 初始化
onMounted(() => {
  loadPalette()
  updateColorValues(mainColor.value)
})
</script> 