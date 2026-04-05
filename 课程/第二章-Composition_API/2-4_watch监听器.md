# 2-4 watch监听器

## watch 基础

watch 用于监听响应式数据的变化并执行相应操作。

### 基本语法
```javascript
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newValue, oldValue) => {
  console.log(`count 从 ${oldValue} 变为 ${newValue}`)
})

count.value++ // 输出: count 从 0 变为 1
```

## watch 的参数

```javascript
watch(source, callback, options)
```

| 参数 | 说明 |
|------|------|
| source | 要监听的数据（ref, reactive, getter 函数） |
| callback | 回调函数 (newValue, oldValue) |
| options | 配置选项 |

## 监听 reactive 对象

```javascript
import { reactive, watch } from 'vue'

const state = reactive({ count: 0, name: 'Vue' })

watch(state, (newValue, oldValue) => {
  console.log('state 变化了')
}, { deep: true }) // 需要 deep: true 深度监听
```

## watchEffect

`watchEffect` 会立即执行回调，并在依赖变化时自动重新运行：

```javascript
import { ref, watchEffect } from 'vue'

const count = ref(0)
const message = ref('')

watchEffect(() => {
  console.log(`count 是 ${count.value}`)
  message.value = `当前计数: ${count.value}`
})

count.value++ // 自动触发
```

### watch vs watchEffect

| 特性 | watch | watchEffect |
|------|-------|-------------|
| 惰性执行 | ✅ 默认惰性 | ❌ 立即执行 |
| 手动指定依赖 | ✅ | ❌ 自动追踪 |
| 访问旧值 | ✅ | ❌ |
| 深度监听 | 需设置 deep | 自动深度监听 |

## 监听多个数据源

```javascript
import { ref, watch } from 'vue'

const firstName = ref('')
const lastName = ref('')

// 监听多个数据源
watch([firstName, lastName], ([newFirst, newLast], [oldFirst, oldLast]) => {
  console.log(`${oldFirst} ${oldLast} -> ${newFirst} ${newLast}`)
})
```

## 完整示例：搜索防抖

```vue
<script setup>
import { ref, watch } from 'vue'

const searchQuery = ref('')
const searchResults = ref([])
const isLoading = ref(false)

// 模拟搜索API
const performSearch = async (query) => {
  if (!query) {
    searchResults.value = []
    return
  }
  
  isLoading.value = true
  // 模拟API调用
  await new Promise(resolve => setTimeout(resolve, 500))
  searchResults.value = [`${query} 的结果1`, `${query} 的结果2`]
  isLoading.value = false
}

// 防抖处理
let timeout = null
watch(searchQuery, (newQuery) => {
  clearTimeout(timeout)
  timeout = setTimeout(() => {
    performSearch(newQuery)
  }, 300)
})
</script>

<template>
  <div>
    <input v-model="searchQuery" placeholder="搜索..." />
    <p v-if="isLoading">加载中...</p>
    <ul v-else>
      <li v-for="result in searchResults" :key="result">{{ result }}</li>
    </ul>
  </div>
</template>
```

## 课后练习
1. 创建一个计时器，使用 watch 监听秒数变化
2. 实现一个表单，当用户停止输入1秒后才保存数据
3. 使用 watchEffect 监听多个响应式变量
4. 创建一个计算器，同时监听两个数字输入，实时显示运算结果
