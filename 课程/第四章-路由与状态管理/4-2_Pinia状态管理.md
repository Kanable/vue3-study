# 4-2 Pinia状态管理

## Pinia 简介
Pinia 是 Vue3 官方推荐的状态管理库，比 Vuex 更轻量且支持 Composition API。

## 安装 Pinia
```bash
npm install pinia
```

## 基本配置

### main.js
```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())
app.mount('#app')
```

## 创建 Store

### stores/counter.js
```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  // 状态
  const count = ref(0)
  const name = ref('Pinia')
  
  // 计算属性
  const doubleCount = computed(() => count.value * 2)
  
  // 方法
  const increment = () => {
    count.value++
  }
  
  const decrement = () => {
    count.value--
  }
  
  const reset = () => {
    count.value = 0
  }
  
  return { 
    count, 
    name,
    doubleCount,
    increment, 
    decrement,
    reset 
  }
})
```

## 使用 Store

### 在组件中使用
```vue
<script setup>
import { useCounterStore } from '../stores/counter'

const counterStore = useCounterStore()
</script>

<template>
  <div>
    <p>计数: {{ counterStore.count }}</p>
    <p>双倍: {{ counterStore.doubleCount }}</p>
    <button @click="counterStore.increment">增加</button>
    <button @click="counterStore.decrement">减少</button>
    <button @click="counterStore.reset">重置</button>
  </div>
</template>
```

## Store 的三种写法

### 1. Setup 风格（推荐）
```javascript
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
})
```

### 2. Options 风格
```javascript
export const useCounterStore = defineStore('counter', {
  state: () => ({
    count: 0
  }),
  getters: {
    double: (state) => state.count * 2
  },
  actions: {
    increment() {
      this.count++
    }
  }
})
```

### 3. 组合式函数风格
```javascript
// stores/useCounterStore.js
export const useCounterStore = () => {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
}
```

## 多 Store 实例

### stores/user.js
```javascript
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useUserStore = defineStore('user', () => {
  const username = ref('')
  const isLoggedIn = ref(false)
  
  const login = (name) => {
    username.value = name
    isLoggedIn.value = true
  }
  
  const logout = () => {
    username.value = ''
    isLoggedIn.value = false
  }
  
  return { username, isLoggedIn, login, logout }
})
```

### 在组件中使用多个 Store
```vue
<script setup>
import { useCounterStore } from '../stores/counter'
import { useUserStore } from '../stores/user'

const counterStore = useCounterStore()
const userStore = useUserStore()
</script>

<template>
  <div>
    <p v-if="userStore.isLoggedIn">
      欢迎, {{ userStore.username }}
      <button @click="userStore.logout">退出</button>
    </p>
    <p v-else>
      <button @click="userStore.login('张三')">登录</button>
    </p>
    <p>计数: {{ counterStore.count }}</p>
  </div>
</template>
```

## 持久化

### 安装 pinia-plugin-persistedstate
```bash
npm install pinia-plugin-persistedstate
```

### 使用持久化
```javascript
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)

export default pinia
```

```javascript
export const useUserStore = defineStore('user', () => {
  const username = ref('')
  
  return { username }
}, {
  persist: true // 开启持久化
})
```

## 课后练习
1. 创建一个购物车 Store，实现添加、删除、清空商品
2. 创建一个待办事项 Store，支持添加、完成、删除任务
3. 实现用户登录状态的 Store，支持登录/退出
4. 为 Store 添加持久化功能
