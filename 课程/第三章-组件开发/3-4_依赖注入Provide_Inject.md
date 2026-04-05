# 3-4 依赖注入Provide/Inject

## 为什么需要 Provide/Inject

当组件层级较深时，用 props 一层层传递数据会很繁琐。Provide/Inject 允许祖先组件向所有后代组件传递数据。

```
App
 └── Parent
      └── Child
           └── GrandChild  ← 需要爷组件的数据
```

## 基本用法

### 祖先组件
```vue
<script setup>
import { provide, ref } from 'vue'

const message = ref('Hello from App')
const count = ref(0)

// 提供给后代组件
provide('message', message)
provide('count', count)
provide('greeting', '你好')
</script>

<template>
  <Parent />
</template>
```

### 后代组件
```vue
<script setup>
import { inject } from 'vue'

// 注入祖先提供的数据
const message = inject('message')
const count = inject('count')
const greeting = inject('greeting', 'Default') // 提供默认值

console.log(message.value) // Hello from App
</script>
```

## 响应式注入

注入的数据保持响应式：

```vue
<!-- 祖先组件 -->
<script setup>
import { provide, ref } from 'vue'

const count = ref(0)
provide('count', count)

const increment = () => count.value++
provide('increment', increment)
</script>

<!-- 后代组件 -->
<script setup>
import { inject } from 'vue'

const count = inject('count')
const increment = inject('increment')

// 这里的 count 是响应式的，祖先改变会同步更新
</script>

<template>
  <p>计数: {{ count }}</p>
  <button @click="increment">增加</button>
</template>
```

## 使用 Symbol 作为注入键

当应用复杂时，使用 Symbol 避免命名冲突：

### symbols.js
```javascript
import {InjectionKey} from 'vue'

export const UserSymbol = Symbol('user')
export const ThemeSymbol = Symbol('theme')
```

### 祖先组件
```vue
<script setup>
import { provide } from 'vue'
import { UserSymbol, ThemeSymbol } from './symbols'

const user = { name: '张三', age: 25 }
const theme = 'dark'

provide(UserSymbol, user)
provide(ThemeSymbol, theme)
</script>
```

### 后代组件
```vue
<script setup>
import { inject } from 'vue'
import { UserSymbol, ThemeSymbol } from './symbols'

const user = inject(UserSymbol)
const theme = inject(ThemeSymbol)
</script>
```

## 完整示例：主题系统

### ThemeProvider.vue
```vue
<script setup>
import { provide, ref, computed } from 'vue'

const isDark = ref(false)

const theme = computed(() => ({
  isDark: isDark.value,
  colors: isDark.value 
    ? { bg: '#1a1a1a', text: '#fff', primary: '#42b983' }
    : { bg: '#fff', text: '#333', primary: '#42b983' }
}))

const toggleTheme = () => {
  isDark.value = !isDark.value
}

provide('theme', theme)
provide('toggleTheme', toggleTheme)
</script>

<template>
  <div class="provider" :class="{ dark: isDark }">
    <slot />
  </div>
</template>
```

### Button.vue
```vue
<script setup>
import { inject } from 'vue'

const theme = inject('theme')
</script>

<template>
  <button class="theme-button" :style="{ background: theme.colors.primary }">
    <slot />
  </button>
</template>

<style scoped>
.theme-button {
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
```

### Text.vue
```vue
<script setup>
import { inject } from 'vue'

const theme = inject('theme')
</script>

<template>
  <p :style="{ color: theme.colors.text, background: theme.colors.bg }">
    <slot />
  </p>
</template>
```

### App.vue
```vue
<script setup>
import ThemeProvider from './ThemeProvider.vue'
import Button from './Button.vue'
import Text from './Text.vue'
import { inject } from 'vue'

const theme = inject('theme')
const toggleTheme = inject('toggleTheme')
</script>

<template>
  <ThemeProvider>
    <Button @click="toggleTheme">切换主题</Button>
    <Text>这是一段文本</Text>
  </ThemeProvider>
</template>
```

## 课后练习
1. 创建三层嵌套组件，使用 Provide/Inject 传递用户信息
2. 实现一个语言切换系统，提供中英文切换功能
3. 创建一个 Toast 通知系统，通过 inject 显示通知
4. 实现一个购物车系统，在根组件提供商品列表和方法
