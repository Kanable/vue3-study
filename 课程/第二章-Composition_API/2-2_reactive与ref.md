# 2-2 reactive与ref

## ref 用于基本类型

`ref` 将基本类型数据包装成响应式对象。

### 基本用法
```javascript
import { ref } from 'vue'

const count = ref(0)
console.log(count.value) // 0

count.value++
console.log(count.value) // 1
```

### 在模板中使用
在模板中不需要 `.value`，Vue 会自动解包：
```vue
<template>
  <p>{{ count }}</p>  <!-- 自动解包，不需要 count.value -->
  <button @click="count++">增加</button>
</template>
```

### 为什么要用 .value？
JavaScript 的基本类型不是对象，无法直接添加响应式追踪。
`ref` 将值包装在一个对象中，通过 `.value` 访问。

## reactive 用于对象类型

`reactive` 将整个对象转换为响应式对象。

### 基本用法
```javascript
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  name: 'Vue3',
  user: {
    age: 25
  }
})

console.log(state.count) // 0
state.count++
console.log(state.count) // 1
state.user.age = 30      // 深层响应
```

### reactive 的限制
- 只适用于对象类型（对象、数组）
- 不能替代基本类型的 ref

## ref vs reactive

| 特性 | ref | reactive |
|------|-----|----------|
| 支持类型 | 任意类型 | 仅对象/数组 |
| 访问方式 | `.value` | 直接访问 |
| 模板解包 | 自动 | 不适用 |
| 解构丢失响应 | 会 | 会 |

## 避免响应式丢失

解构 reactive 对象会丢失响应式：

```javascript
const state = reactive({ count: 0, name: 'Vue' })

// ❌ 丢失响应式
let { count, name } = state

// ✅ 使用 toRefs 保持响应式
import { toRefs } from 'vue'
let { count, name } = toRefs(state)
```

## 完整的例子

```vue
<script setup>
import { ref, reactive, toRefs } from 'vue'

// ref: 基本类型
const count = ref(0)
const message = ref('Hello')

// reactive: 对象类型
const state = reactive({
  title: 'Vue3 学习',
  items: ['JavaScript', 'TypeScript']
})

// 解构时使用 toRefs
const { title, items } = toRefs(state)

const increment = () => {
  count.value++
}

const addItem = () => {
  items.value.push('New Item')
}
</script>

<template>
  <h1>{{ title }}</h1>
  <p>计数: {{ count }}</p>
  <button @click="increment">增加</button>
  <p>消息: {{ message }}</p>
  <ul>
    <li v-for="item in items" :key="item">{{ item }}</li>
  </ul>
  <button @click="addItem">添加项目</button>
</template>
```

## 课后练习
1. 使用 ref 创建字符串、数字、布尔类型的响应式变量
2. 使用 reactive 创建包含多个属性的用户对象
3. 创建一个待办事项列表，使用 reactive 存储
4. 尝试解构 reactive 对象，观察 toRefs 的作用
