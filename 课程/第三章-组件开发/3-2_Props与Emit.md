# 3-2 Props与Emit

## Props - 父传子数据

Props 用于父组件向子组件传递数据。

### 定义 Props
```vue
<script setup>
// 方式1: 数组形式（简单类型检查）
defineProps(['title', 'content'])

// 方式2: 对象形式（完整配置）
defineProps({
  title: {
    type: String,
    required: true,
    default: '默认标题'
  },
  count: {
    type: Number,
    default: 0
  },
  items: {
    type: Array,
    default: () => []
  }
})
</script>
```

### 使用 Props
```vue
<!-- 父组件 -->
<script setup>
import MyComponent from './MyComponent.vue'
</script>

<template>
  <MyComponent 
    title="Hello" 
    :count="10"
    :items="['a', 'b', 'c']"
  />
</template>
```

## Emit - 子传父事件

Emit 用于子组件向父组件发送事件。

### 定义 Emit
```vue
<script setup>
const emit = defineEmits(['click', 'update'])

// 触发事件
const handleClick = () => {
  emit('click', '点击了按钮')
}

const handleUpdate = (value) => {
  emit('update', value)
}
</script>

<template>
  <button @click="handleClick">点击</button>
  <input @input="handleUpdate($event.target.value)" />
</template>
```

### 监听事件
```vue
<!-- 父组件 -->
<script setup>
import MyComponent from './MyComponent.vue'

const handleClick = (msg) => {
  console.log('子组件说:', msg)
}

const handleUpdate = (value) => {
  console.log('更新值:', value)
}
</script>

<template>
  <MyComponent 
    @click="handleClick"
    @update="handleUpdate"
  />
</template>
```

## v-model 与组件

组件上使用 v-model：
```vue
<!-- 父组件 -->
<script setup>
import MyComponent from './MyComponent.vue'
import { ref } from 'vue'

const message = ref('Hello')
</script>

<template>
  <!-- 相当于 :modelValue="message" @update:modelValue="message = $event" -->
  <MyComponent v-model="message" />
</template>
```

子组件：
```vue
<script setup>
defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])

const update = (value) => {
  emit('update:modelValue', value)
}
</script>

<template>
  <input :value="modelValue" @input="update($event.target.value)" />
</template>
```

## 完整示例：计数器组件

### Counter.vue (子组件)
```vue
<script setup>
defineProps({
  initialCount: {
    type: Number,
    default: 0
  }
})

const emit = defineEmits(['change'])

const count = defineProps(['initialCount'])
let currentCount = count.initialCount

const increment = () => {
  currentCount++
  emit('change', currentCount)
}

const decrement = () => {
  currentCount--
  emit('change', currentCount)
}
</script>

<template>
  <div class="counter">
    <button @click="decrement">-</button>
    <span>{{ currentCount }}</span>
    <button @click="increment">+</button>
  </div>
</template>

<style scoped>
.counter {
  display: flex;
  align-items: center;
  gap: 10px;
}
button {
  width: 30px;
  height: 30px;
}
</style>
```

### App.vue (父组件)
```vue
<script setup>
import Counter from './Counter.vue'
import { ref } from 'vue'

const total = ref(0)

const handleChange = (newCount) => {
  total.value = newCount
  console.log('计数器值:', newCount)
}
</script>

<template>
  <h2>当前值: {{ total }}</h2>
  <Counter :initial-count="0" @change="handleChange" />
  <Counter :initial-count="10" @change="handleChange" />
</template>
```

## 课后练习
1. 创建一个 Alert 组件，通过 props 接收类型（success/error/warning）和消息内容
2. 创建一个 Modal 组件，支持通过 emit 关闭
3. 创建一个 Input 组件，支持 v-model 双向绑定
4. 实现一个 Tabs 组件，父组件通过 props 传递标签页数据
