<template>
  <div class="space-y-6">
    <!-- 工具栏 -->
    <div class="card p-4">
      <div class="flex flex-wrap gap-2">
        <button
          @click="generateCron"
          class="btn-primary"
        >
          <FontAwesomeIcon :icon="['fas', 'calendar-alt']" class="mr-2" />
          {{ t('tools.cron_generator.generate') }}
        </button>
        
        <button
          @click="copyCronExpression"
          :disabled="!cronExpression"
          class="btn-secondary"
        >
          <FontAwesomeIcon 
            :icon="copied ? ['fas', 'check'] : ['fas', 'copy']" 
            :class="['mr-2', copied && 'text-success']"
          />
          {{ t('tools.cron_generator.copy') }}
        </button>
        
        <button
          @click="resetSettings"
          class="btn-secondary"
        >
          <FontAwesomeIcon :icon="['fas', 'refresh']" class="mr-2" />
          {{ t('tools.cron_generator.reset') }}
        </button>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      <!-- 配置区域 -->
      <div class="space-y-4">
        <!-- 预设任务 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.presets') }}</h3>
          <div class="grid grid-cols-1 gap-2">
            <button
              v-for="preset in presets"
              :key="preset.name"
              @click="applyPreset(preset)"
              class="text-left p-3 rounded bg-block hover:bg-block-hover text-secondary hover:text-primary transition-colors"
            >
              <div class="font-medium">{{ preset.name }}</div>
              <div class="text-sm text-tertiary">{{ preset.description }}</div>
              <div class="text-xs text-tertiary font-mono mt-1">{{ preset.expression }}</div>
            </button>
          </div>
        </div>

        <!-- 自定义配置 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.custom_config') }}</h3>
          
          <div class="space-y-4">
            <!-- 执行频率类型 -->
            <div>
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.frequency_type') }}
              </label>
              <select v-model="frequencyType" class="select-field" @change="handleFrequencyChange">
                <option value="minutes">每分钟</option>
                <option value="hourly">每小时</option>
                <option value="daily">每天</option>
                <option value="weekly">每周</option>
                <option value="monthly">每月</option>
                <option value="yearly">每年</option>
                <option value="custom">自定义</option>
              </select>
            </div>

            <!-- 分钟设置 -->
            <div v-if="showMinutes">
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.minutes') }} (0-59)
              </label>
              <div class="grid grid-cols-2 gap-2">
                <select v-model="cronConfig.minuteType" class="select-field">
                  <option value="*">每分钟</option>
                  <option value="specific">指定分钟</option>
                  <option value="interval">间隔</option>
                </select>
                <input
                  v-if="cronConfig.minuteType !== '*'"
                  v-model="cronConfig.minuteValue"
                  type="number"
                  min="0"
                  max="59"
                  class="input-field"
                  :placeholder="cronConfig.minuteType === 'specific' ? '分钟' : '间隔'"
                >
              </div>
            </div>

            <!-- 小时设置 -->
            <div v-if="showHours">
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.hours') }} (0-23)
              </label>
              <div class="grid grid-cols-2 gap-2">
                <select v-model="cronConfig.hourType" class="select-field">
                  <option value="*">每小时</option>
                  <option value="specific">指定小时</option>
                  <option value="interval">间隔</option>
                </select>
                <input
                  v-if="cronConfig.hourType !== '*'"
                  v-model="cronConfig.hourValue"
                  type="number"
                  min="0"
                  max="23"
                  class="input-field"
                  :placeholder="cronConfig.hourType === 'specific' ? '小时' : '间隔'"
                >
              </div>
            </div>

            <!-- 日期设置 -->
            <div v-if="showDays">
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.days') }} (1-31)
              </label>
              <div class="grid grid-cols-2 gap-2">
                <select v-model="cronConfig.dayType" class="select-field">
                  <option value="*">每天</option>
                  <option value="specific">指定日期</option>
                  <option value="interval">间隔</option>
                </select>
                <input
                  v-if="cronConfig.dayType !== '*'"
                  v-model="cronConfig.dayValue"
                  type="number"
                  min="1"
                  max="31"
                  class="input-field"
                  :placeholder="cronConfig.dayType === 'specific' ? '日期' : '间隔'"
                >
              </div>
            </div>

            <!-- 月份设置 -->
            <div v-if="showMonths">
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.months') }} (1-12)
              </label>
              <div class="grid grid-cols-2 gap-2">
                <select v-model="cronConfig.monthType" class="select-field">
                  <option value="*">每月</option>
                  <option value="specific">指定月份</option>
                </select>
                <select
                  v-if="cronConfig.monthType === 'specific'"
                  v-model="cronConfig.monthValue"
                  class="select-field"
                >
                  <option v-for="(month, index) in months" :key="index" :value="index + 1">
                    {{ month }}
                  </option>
                </select>
              </div>
            </div>

            <!-- 星期设置 -->
            <div v-if="showWeekdays">
              <label class="block text-sm font-medium text-secondary mb-2">
                {{ t('tools.cron_generator.weekdays') }} (0-6)
              </label>
              <div class="grid grid-cols-2 gap-2">
                <select v-model="cronConfig.weekdayType" class="select-field">
                  <option value="*">每天</option>
                  <option value="specific">指定星期</option>
                </select>
                <select
                  v-if="cronConfig.weekdayType === 'specific'"
                  v-model="cronConfig.weekdayValue"
                  class="select-field"
                >
                  <option v-for="(day, index) in weekdays" :key="index" :value="index">
                    {{ day }}
                  </option>
                </select>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 结果区域 -->
      <div class="space-y-4">
        <!-- Cron表达式 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.expression') }}</h3>
          
          <div class="bg-block rounded-lg p-4 mb-4">
            <div class="font-mono text-lg text-primary text-center">
              {{ cronExpression || '* * * * *' }}
            </div>
          </div>
          
          <!-- 表达式说明 -->
          <div class="text-sm text-secondary space-y-1">
            <div class="grid grid-cols-5 gap-2 text-center font-medium border-b border-primary border-opacity-20 pb-2">
              <div>分钟</div>
              <div>小时</div>
              <div>日期</div>
              <div>月份</div>
              <div>星期</div>
            </div>
            <div class="grid grid-cols-5 gap-2 text-center font-mono">
              <div>{{ cronParts.minute }}</div>
              <div>{{ cronParts.hour }}</div>
              <div>{{ cronParts.day }}</div>
              <div>{{ cronParts.month }}</div>
              <div>{{ cronParts.weekday }}</div>
            </div>
          </div>
        </div>

        <!-- 执行时间描述 -->
        <div v-if="cronDescription" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.description') }}</h3>
          <div class="text-secondary">
            {{ cronDescription }}
          </div>
        </div>

        <!-- 下次执行时间 -->
        <div v-if="nextExecutions.length > 0" class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.next_executions') }}</h3>
          <div class="space-y-2">
            <div
              v-for="(execution, index) in nextExecutions"
              :key="index"
              class="flex justify-between items-center p-2 bg-block rounded"
            >
              <span class="text-secondary">第 {{ index + 1 }} 次:</span>
              <span class="text-primary font-medium">{{ execution }}</span>
            </div>
          </div>
        </div>

        <!-- 常用表达式参考 -->
        <div class="card p-4">
          <h3 class="text-lg font-semibold text-primary mb-3">{{ t('tools.cron_generator.reference') }}</h3>
          <div class="text-sm space-y-2">
            <div class="space-y-1">
              <div class="font-medium text-secondary">特殊字符:</div>
              <div class="text-tertiary">
                <div>* - 任意值</div>
                <div>? - 不指定值</div>
                <div>- - 范围 (如: 1-5)</div>
                <div>, - 列表 (如: 1,3,5)</div>
                <div>/ - 间隔 (如: 0/5)</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { useLanguage } from '@/composables/useLanguage'

const { t } = useLanguage()

// 响应式状态
const frequencyType = ref('daily')
const copied = ref(false)

// Cron配置
const cronConfig = ref({
  minuteType: 'specific',
  minuteValue: 0,
  hourType: 'specific',
  hourValue: 0,
  dayType: '*',
  dayValue: 1,
  monthType: '*',
  monthValue: 1,
  weekdayType: '*',
  weekdayValue: 0
})

// 预设任务
const presets = [
  {
    name: '每分钟执行',
    description: '每分钟执行一次',
    expression: '* * * * *',
    config: { minuteType: '*', hourType: '*', dayType: '*', monthType: '*', weekdayType: '*' }
  },
  {
    name: '每小时执行',
    description: '每小时的第0分钟执行',
    expression: '0 * * * *',
    config: { minuteType: 'specific', minuteValue: 0, hourType: '*', dayType: '*', monthType: '*', weekdayType: '*' }
  },
  {
    name: '每天执行',
    description: '每天凌晨执行',
    expression: '0 0 * * *',
    config: { minuteType: 'specific', minuteValue: 0, hourType: 'specific', hourValue: 0, dayType: '*', monthType: '*', weekdayType: '*' }
  },
  {
    name: '每周执行',
    description: '每周日凌晨执行',
    expression: '0 0 * * 0',
    config: { minuteType: 'specific', minuteValue: 0, hourType: 'specific', hourValue: 0, dayType: '*', monthType: '*', weekdayType: 'specific', weekdayValue: 0 }
  },
  {
    name: '每月执行',
    description: '每月1日凌晨执行',
    expression: '0 0 1 * *',
    config: { minuteType: 'specific', minuteValue: 0, hourType: 'specific', hourValue: 0, dayType: 'specific', dayValue: 1, monthType: '*', weekdayType: '*' }
  },
  {
    name: '工作日执行',
    description: '工作日上午9点执行',
    expression: '0 9 * * 1-5',
    config: { minuteType: 'specific', minuteValue: 0, hourType: 'specific', hourValue: 9, dayType: '*', monthType: '*', weekdayType: 'specific', weekdayValue: '1-5' }
  }
]

// 月份和星期名称
const months = ['一月', '二月', '三月', '四月', '五月', '六月', '七月', '八月', '九月', '十月', '十一月', '十二月']
const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']

// 显示控制
const showMinutes = computed(() => {
  return ['custom', 'hourly', 'daily', 'weekly', 'monthly', 'yearly'].includes(frequencyType.value)
})

const showHours = computed(() => {
  return ['custom', 'daily', 'weekly', 'monthly', 'yearly'].includes(frequencyType.value)
})

const showDays = computed(() => {
  return ['custom', 'monthly', 'yearly'].includes(frequencyType.value)
})

const showMonths = computed(() => {
  return ['custom', 'yearly'].includes(frequencyType.value)
})

const showWeekdays = computed(() => {
  return ['custom', 'weekly'].includes(frequencyType.value)
})

// Cron表达式各部分
const cronParts = computed(() => {
  const minute = getCronPart('minute')
  const hour = getCronPart('hour')
  const day = getCronPart('day')
  const month = getCronPart('month')
  const weekday = getCronPart('weekday')
  
  return { minute, hour, day, month, weekday }
})

// 完整Cron表达式
const cronExpression = computed(() => {
  const { minute, hour, day, month, weekday } = cronParts.value
  return `${minute} ${hour} ${day} ${month} ${weekday}`
})

// Cron描述
const cronDescription = computed(() => {
  return generateDescription()
})

// 下次执行时间
const nextExecutions = ref<string[]>([])

// 获取Cron部分
const getCronPart = (type: string): string => {
  const config = cronConfig.value
  
  switch (type) {
    case 'minute':
      if (config.minuteType === '*') return '*'
      if (config.minuteType === 'specific') return config.minuteValue.toString()
      if (config.minuteType === 'interval') return `*/${config.minuteValue}`
      break
    case 'hour':
      if (config.hourType === '*') return '*'
      if (config.hourType === 'specific') return config.hourValue.toString()
      if (config.hourType === 'interval') return `*/${config.hourValue}`
      break
    case 'day':
      if (config.dayType === '*') return '*'
      if (config.dayType === 'specific') return config.dayValue.toString()
      if (config.dayType === 'interval') return `*/${config.dayValue}`
      break
    case 'month':
      if (config.monthType === '*') return '*'
      if (config.monthType === 'specific') return config.monthValue.toString()
      break
    case 'weekday':
      if (config.weekdayType === '*') return '*'
      if (config.weekdayType === 'specific') return config.weekdayValue.toString()
      break
  }
  return '*'
}

// 生成描述
const generateDescription = (): string => {
  switch (frequencyType.value) {
    case 'minutes':
      return '每分钟执行'
    case 'hourly':
      return `每小时的第${cronConfig.value.minuteValue}分钟执行`
    case 'daily':
      return `每天${String(cronConfig.value.hourValue).padStart(2, '0')}:${String(cronConfig.value.minuteValue).padStart(2, '0')}执行`
    case 'weekly':
      return `每${weekdays[cronConfig.value.weekdayValue]}${String(cronConfig.value.hourValue).padStart(2, '0')}:${String(cronConfig.value.minuteValue).padStart(2, '0')}执行`
    case 'monthly':
      return `每月${cronConfig.value.dayValue}日${String(cronConfig.value.hourValue).padStart(2, '0')}:${String(cronConfig.value.minuteValue).padStart(2, '0')}执行`
    case 'yearly':
      return `每年${months[cronConfig.value.monthValue - 1]}${cronConfig.value.dayValue}日${String(cronConfig.value.hourValue).padStart(2, '0')}:${String(cronConfig.value.minuteValue).padStart(2, '0')}执行`
    default:
      return '自定义表达式'
  }
}

// 计算下次执行时间
const calculateNextExecutions = () => {
  const executions: string[] = []
  const now = new Date()
  
  // 简化的计算逻辑，实际应用中可以使用 cron-parser 库
  for (let i = 0; i < 5; i++) {
    const nextTime = new Date(now)
    
    switch (frequencyType.value) {
      case 'minutes':
        nextTime.setMinutes(now.getMinutes() + i + 1)
        break
      case 'hourly':
        nextTime.setHours(now.getHours() + i + 1)
        nextTime.setMinutes(cronConfig.value.minuteValue)
        break
      case 'daily':
        nextTime.setDate(now.getDate() + i + 1)
        nextTime.setHours(cronConfig.value.hourValue)
        nextTime.setMinutes(cronConfig.value.minuteValue)
        break
      case 'weekly':
        nextTime.setDate(now.getDate() + (i + 1) * 7)
        nextTime.setHours(cronConfig.value.hourValue)
        nextTime.setMinutes(cronConfig.value.minuteValue)
        break
      case 'monthly':
        nextTime.setMonth(now.getMonth() + i + 1)
        nextTime.setDate(cronConfig.value.dayValue)
        nextTime.setHours(cronConfig.value.hourValue)
        nextTime.setMinutes(cronConfig.value.minuteValue)
        break
    }
    
    executions.push(nextTime.toLocaleString('zh-CN'))
  }
  
  nextExecutions.value = executions
}

// 应用预设
const applyPreset = (preset: any) => {
  // 解析预设配置
  const parts = preset.expression.split(' ')
  
  // 重置配置
  resetSettings()
  
  // 应用预设值
  if (parts[0] !== '*') {
    cronConfig.value.minuteType = 'specific'
    cronConfig.value.minuteValue = parseInt(parts[0])
  }
  
  if (parts[1] !== '*') {
    cronConfig.value.hourType = 'specific'
    cronConfig.value.hourValue = parseInt(parts[1])
  }
  
  if (parts[2] !== '*') {
    cronConfig.value.dayType = 'specific'
    cronConfig.value.dayValue = parseInt(parts[2])
  }
  
  if (parts[3] !== '*') {
    cronConfig.value.monthType = 'specific'
    cronConfig.value.monthValue = parseInt(parts[3])
  }
  
  if (parts[4] !== '*') {
    cronConfig.value.weekdayType = 'specific'
    cronConfig.value.weekdayValue = parts[4].includes('-') ? parts[4] : parseInt(parts[4])
  }
  
  generateCron()
}

// 处理频率类型变化
const handleFrequencyChange = () => {
  // 根据频率类型设置默认值
  switch (frequencyType.value) {
    case 'minutes':
      cronConfig.value.minuteType = '*'
      cronConfig.value.hourType = '*'
      cronConfig.value.dayType = '*'
      cronConfig.value.monthType = '*'
      cronConfig.value.weekdayType = '*'
      break
    case 'hourly':
      cronConfig.value.minuteType = 'specific'
      cronConfig.value.minuteValue = 0
      cronConfig.value.hourType = '*'
      cronConfig.value.dayType = '*'
      cronConfig.value.monthType = '*'
      cronConfig.value.weekdayType = '*'
      break
    case 'daily':
      cronConfig.value.minuteType = 'specific'
      cronConfig.value.minuteValue = 0
      cronConfig.value.hourType = 'specific'
      cronConfig.value.hourValue = 0
      cronConfig.value.dayType = '*'
      cronConfig.value.monthType = '*'
      cronConfig.value.weekdayType = '*'
      break
    case 'weekly':
      cronConfig.value.minuteType = 'specific'
      cronConfig.value.minuteValue = 0
      cronConfig.value.hourType = 'specific'
      cronConfig.value.hourValue = 0
      cronConfig.value.dayType = '*'
      cronConfig.value.monthType = '*'
      cronConfig.value.weekdayType = 'specific'
      cronConfig.value.weekdayValue = 0
      break
    case 'monthly':
      cronConfig.value.minuteType = 'specific'
      cronConfig.value.minuteValue = 0
      cronConfig.value.hourType = 'specific'
      cronConfig.value.hourValue = 0
      cronConfig.value.dayType = 'specific'
      cronConfig.value.dayValue = 1
      cronConfig.value.monthType = '*'
      cronConfig.value.weekdayType = '*'
      break
    case 'yearly':
      cronConfig.value.minuteType = 'specific'
      cronConfig.value.minuteValue = 0
      cronConfig.value.hourType = 'specific'
      cronConfig.value.hourValue = 0
      cronConfig.value.dayType = 'specific'
      cronConfig.value.dayValue = 1
      cronConfig.value.monthType = 'specific'
      cronConfig.value.monthValue = 1
      cronConfig.value.weekdayType = '*'
      break
  }
  
  generateCron()
}

// 生成Cron表达式
const generateCron = () => {
  calculateNextExecutions()
}

// 复制表达式
const copyCronExpression = async () => {
  if (!cronExpression.value) return
  
  try {
    await navigator.clipboard.writeText(cronExpression.value)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2000)
  } catch (error) {
    console.error('复制失败:', error)
  }
}

// 重置设置
const resetSettings = () => {
  frequencyType.value = 'daily'
  cronConfig.value = {
    minuteType: 'specific',
    minuteValue: 0,
    hourType: 'specific',
    hourValue: 0,
    dayType: '*',
    dayValue: 1,
    monthType: '*',
    monthValue: 1,
    weekdayType: '*',
    weekdayValue: 0
  }
  nextExecutions.value = []
}

// 监听配置变化
watch([cronConfig, frequencyType], () => {
  generateCron()
}, { deep: true })

// 初始化
generateCron()
</script> 