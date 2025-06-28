<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="compressImage"
          :disabled="!originalImage || isCompressing"
          class="btn-primary"
        >
          <FontAwesomeIcon 
            :icon="isCompressing ? ['fas', 'spinner'] : ['fas', 'compress']" 
            :class="['mr-2', isCompressing && 'animate-spin']"
          />
          {{ t('tools.image_compressor.compress') }}
        </button>
        
        <button
          @click="downloadCompressedImage"
          :disabled="!compressedImage"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'download']" class="mr-2" />
          {{ t('tools.image_compressor.download') }}
        </button>
        
        <button
          @click="resetAll"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'trash']" class="mr-2" />
          {{ t('tools.image_compressor.reset') }}
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 上传和设置区域 -->
      <div class="space-y-4">
        <!-- 图片上传 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.image_compressor.upload_image') }}</h3>
          
          <div 
            @click="triggerFileUpload"
            @dragover.prevent="handleDragOver"
            @dragleave.prevent="handleDragLeave"
            @drop.prevent="handleFileDrop"
            :class="[
              'border-2 border-dashed rounded-lg p-8 cursor-pointer transition-colors text-center',
              isDragging ? 'border-primary bg-primary bg-opacity-5' : 'border-tertiary hover:border-primary-light'
            ]"
          >
            <FontAwesomeIcon :icon="['fas', 'cloud-upload-alt']" class="text-4xl text-tertiary mb-4" />
            <div class="text-secondary">
              <p>{{ t('tools.image_compressor.click_or_drag') }}</p>
              <p class="text-sm text-tertiary mt-1">支持 JPG, PNG, WebP 格式，最大 10MB</p>
            </div>
          </div>
          
          <input
            ref="fileInput"
            type="file"
            accept="image/jpeg,image/png,image/webp"
            class="hidden"
            @change="handleFileSelect"
          >
        </div>

        <!-- 压缩设置 -->
        <div v-if="originalImage" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.image_compressor.compression_settings') }}</h3>
          
          <div class="space-y-4">
            <!-- 压缩质量 -->
            <div>
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.image_compressor.quality') }}: {{ quality }}%
              </label>
              <input
                v-model="quality"
                type="range"
                min="10"
                max="100"
                step="5"
                class="w-full"
                @input="handleQualityChange"
              >
              <div class="flex justify-between text-xs text-tertiary mt-1">
                <span>10% (最小)</span>
                <span>100% (最佳)</span>
              </div>
            </div>

            <!-- 最大宽度 -->
            <div>
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.image_compressor.max_width') }} (px)
              </label>
              <input
                v-model="maxWidth"
                type="number"
                min="100"
                max="5000"
                class="input-field"
                :placeholder="originalImageInfo?.width?.toString() || '原始宽度'"
              >
            </div>

            <!-- 最大高度 -->
            <div>
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.image_compressor.max_height') }} (px)
              </label>
              <input
                v-model="maxHeight"
                type="number"
                min="100"
                max="5000"
                class="input-field"
                :placeholder="originalImageInfo?.height?.toString() || '原始高度'"
              >
            </div>

            <!-- 保持宽高比 -->
            <div class="flex items-center space-x-2">
              <input
                v-model="keepAspectRatio"
                type="checkbox"
                id="keepAspectRatio"
                class="rounded"
              >
              <label for="keepAspectRatio" class="text-sm text-secondary">
                {{ t('tools.image_compressor.keep_aspect_ratio') }}
              </label>
            </div>

            <!-- 输出格式 -->
            <div>
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.image_compressor.output_format') }}
              </label>
              <select v-model="outputFormat" class="select-field">
                <option value="auto">自动 (保持原格式)</option>
                <option value="image/jpeg">JPEG</option>
                <option value="image/png">PNG</option>
                <option value="image/webp">WebP</option>
              </select>
            </div>
          </div>
        </div>

        <!-- 原始图片信息 -->
        <div v-if="originalImageInfo" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.image_compressor.original_info') }}</h3>
          <div class="space-y-2">
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.size') }}:</span>
              <span class="text-primary font-medium">{{ originalImageInfo.size }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.dimensions') }}:</span>
              <span class="text-primary font-medium">{{ originalImageInfo.width }} × {{ originalImageInfo.height }}px</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.format') }}:</span>
              <span class="text-primary font-medium">{{ originalImageInfo.format }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 预览对比区域 -->
      <div class="space-y-4">
        <!-- 原始图片预览 -->
        <div v-if="originalImage" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.image_compressor.original_preview') }}</h3>
          <div class="bg-block rounded-lg p-4">
            <img 
              :src="originalImage" 
              alt="原始图片"
              class="max-w-full max-h-64 mx-auto rounded border border-primary border-opacity-20"
            >
          </div>
        </div>

        <!-- 压缩后预览 -->
        <div v-if="compressedImage" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.image_compressor.compressed_preview') }}</h3>
          <div class="bg-block rounded-lg p-4">
            <img 
              :src="compressedImage" 
              alt="压缩后图片"
              class="max-w-full max-h-64 mx-auto rounded border border-primary border-opacity-20"
            >
          </div>
          
          <!-- 压缩结果信息 -->
          <div v-if="compressedImageInfo" class="mt-4 space-y-2">
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.compressed_size') }}:</span>
              <span class="text-primary font-medium">{{ compressedImageInfo.size }}</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.compression_ratio') }}:</span>
              <span class="text-primary font-medium">{{ compressionRatio }}%</span>
            </div>
            <div class="flex justify-between">
              <span class="text-secondary">{{ t('tools.image_compressor.size_reduction') }}:</span>
              <span class="text-success font-medium">{{ sizeReduction }}</span>
            </div>
          </div>
        </div>

        <!-- 压缩中状态 -->
        <div v-if="isCompressing" class="card p-4">
          <div class="text-center py-8">
            <FontAwesomeIcon :icon="['fas', 'spinner']" class="text-4xl text-primary animate-spin mb-4" />
            <div class="text-secondary">{{ t('tools.image_compressor.compressing') }}</div>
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
import { ref, computed, nextTick } from 'vue'
import { useLanguage } from '@/composables/useLanguage'
import Compressor from 'compressorjs'

const { t } = useLanguage()

// 响应式状态
const originalImage = ref('')
const compressedImage = ref('')
const isDragging = ref(false)
const isCompressing = ref(false)
const statusMessage = ref('')
const statusType = ref<'success' | 'error'>('success')

// 压缩设置
const quality = ref(80)
const maxWidth = ref<number | null>(null)
const maxHeight = ref<number | null>(null)
const keepAspectRatio = ref(true)
const outputFormat = ref('auto')

// 文件信息
const originalImageInfo = ref<{
  size: string
  width: number
  height: number
  format: string
} | null>(null)

const compressedImageInfo = ref<{
  size: string
  sizeBytes: number
} | null>(null)

// 文件引用
const fileInput = ref<HTMLInputElement>()
const originalFile = ref<File | null>(null)

// 计算压缩比率
const compressionRatio = computed(() => {
  if (!originalImageInfo.value || !compressedImageInfo.value) return '0'
  const originalBytes = originalFile.value?.size || 0
  const compressedBytes = compressedImageInfo.value.sizeBytes
  const ratio = ((compressedBytes / originalBytes) * 100).toFixed(1)
  return ratio
})

// 计算减少的大小
const sizeReduction = computed(() => {
  if (!originalImageInfo.value || !compressedImageInfo.value) return '0'
  const originalBytes = originalFile.value?.size || 0
  const compressedBytes = compressedImageInfo.value.sizeBytes
  const reduction = originalBytes - compressedBytes
  return formatFileSize(reduction)
})

// 处理文件选择
const handleFileSelect = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    loadImageFile(file)
  }
}

// 处理文件拖拽
const handleFileDrop = (event: DragEvent) => {
  isDragging.value = false
  const files = event.dataTransfer?.files
  if (files && files.length > 0) {
    const file = files[0]
    if (file.type.startsWith('image/')) {
      loadImageFile(file)
    } else {
      showStatus('请选择图片文件', 'error')
    }
  }
}

const handleDragOver = () => {
  isDragging.value = true
}

const handleDragLeave = () => {
  isDragging.value = false
}

// 加载图片文件
const loadImageFile = (file: File) => {
  if (!file.type.startsWith('image/')) {
    showStatus('请选择图片文件', 'error')
    return
  }

  if (file.size > 10 * 1024 * 1024) { // 10MB
    showStatus('文件大小不能超过 10MB', 'error')
    return
  }

  originalFile.value = file
  
  const reader = new FileReader()
  reader.onload = (e) => {
    const result = e.target?.result as string
    originalImage.value = result
    
    // 获取图片信息
    const img = new Image()
    img.onload = () => {
      originalImageInfo.value = {
        size: formatFileSize(file.size),
        width: img.width,
        height: img.height,
        format: file.type.split('/')[1].toUpperCase()
      }
      
      // 设置默认的最大尺寸
      if (!maxWidth.value) maxWidth.value = img.width
      if (!maxHeight.value) maxHeight.value = img.height
    }
    img.src = result
    
    // 清除之前的压缩结果
    compressedImage.value = ''
    compressedImageInfo.value = null
  }
  
  reader.onerror = () => {
    showStatus('文件读取失败', 'error')
  }
  
  reader.readAsDataURL(file)
}

// 触发文件上传
const triggerFileUpload = () => {
  fileInput.value?.click()
}

// 压缩图片
const compressImage = async () => {
  if (!originalFile.value) {
    showStatus('请先选择图片', 'error')
    return
  }

  isCompressing.value = true
  statusMessage.value = ''

  try {
    await nextTick()

    const options: Compressor.Options = {
      quality: quality.value / 100,
      maxWidth: maxWidth.value || undefined,
      maxHeight: maxHeight.value || undefined,
      convertTypes: outputFormat.value === 'auto' ? undefined : [outputFormat.value],
      convertSize: outputFormat.value === 'auto' ? 5000000 : undefined, // 5MB 以上才转换格式
      success: (compressedFile: File) => {
        // 创建预览URL
        const reader = new FileReader()
        reader.onload = (e) => {
          compressedImage.value = e.target?.result as string
          compressedImageInfo.value = {
            size: formatFileSize(compressedFile.size),
            sizeBytes: compressedFile.size
          }
          
          showStatus('图片压缩成功', 'success')
          isCompressing.value = false
        }
        reader.readAsDataURL(compressedFile)
        
        // 保存压缩后的文件用于下载
        compressedFile.name = `compressed_${originalFile.value?.name || 'image'}`
        ;(window as any).compressedFileForDownload = compressedFile
      },
      error: (err: Error) => {
        console.error('压缩失败:', err)
        showStatus('压缩失败: ' + err.message, 'error')
        isCompressing.value = false
      }
    }

    new Compressor(originalFile.value, options)
    
  } catch (error) {
    console.error('压缩过程出错:', error)
    showStatus('压缩过程出错: ' + (error instanceof Error ? error.message : '未知错误'), 'error')
    isCompressing.value = false
  }
}

// 下载压缩后的图片
const downloadCompressedImage = () => {
  const compressedFile = (window as any).compressedFileForDownload as File
  if (!compressedFile) {
    showStatus('没有可下载的压缩图片', 'error')
    return
  }

  try {
    const url = URL.createObjectURL(compressedFile)
    const link = document.createElement('a')
    link.download = compressedFile.name
    link.href = url
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
    showStatus('图片下载成功', 'success')
  } catch (error) {
    console.error('下载失败:', error)
    showStatus('下载失败', 'error')
  }
}

// 重置所有数据
const resetAll = () => {
  originalImage.value = ''
  compressedImage.value = ''
  originalImageInfo.value = null
  compressedImageInfo.value = null
  originalFile.value = null
  maxWidth.value = null
  maxHeight.value = null
  quality.value = 80
  outputFormat.value = 'auto'
  statusMessage.value = ''
  
  if (fileInput.value) {
    fileInput.value.value = ''
  }
  
  // 清除下载缓存
  delete (window as any).compressedFileForDownload
}

// 处理质量变化
const handleQualityChange = () => {
  // 可以实时预览质量变化
  // 这里可以添加防抖逻辑来避免频繁压缩
}

// 显示状态消息
const showStatus = (message: string, type: 'success' | 'error') => {
  statusMessage.value = message
  statusType.value = type
  setTimeout(() => {
    statusMessage.value = ''
  }, 3000)
}

// 格式化文件大小
const formatFileSize = (bytes: number): string => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}
</script> 