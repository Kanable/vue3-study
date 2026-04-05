# 2-1 setup函数

## setup 是 Composition API 的入口

setup 是 Vue3 新增的组件选项，在组件实例创建之前执行。

### 基本语法
```javascript
export default {
  setup() {
    // 在这里定义响应式数据、方法、计算属性等
    const message = 'Hello Vue3'
    
    const sayHello = () => {
      console.log(message)
    }
    
    // 必须返回要在模板中使用的变量和方法
    return {
      message,
      sayHello
    }
  }
}
```

## setup 中的 this

在 setup 中，`this` 指向 `undefined`（不是组件实例）

```javascript
export default {
  setup() {
    console.log(this) // undefined
  }
}
```

## 使用 `<script setup>`

推荐使用 `<script setup>` 语法糖，代码更简洁：

```vue
<script setup>
// 直接写变量和方法，不需要 return
const message = 'Hello Vue3'
const sayHello = () => {
  console.log(message)
}

// 导入
import { ref } from 'vue'
const count = ref(0)
</script>

<template>
  <div>{{ message }}</div>
  <button @click="sayHello">点击</button>
  <p>计数: {{ count }}</p>
</template>
```

## setup 的执行时机

setup 在以下生命周期之前执行：

| 生命周期 | setup 执行顺序 |
|---------|---------------|
| beforeCreate | ❌ setup 先执行 |
| created | ✅ setup 先执行 |
| beforeMount | ✅ setup 先执行 |
| mounted | ✅ setup 先执行 |

## 在 setup 中使用生命周期钩子

```javascript
import { onMounted, onUpdated, onUnmounted } from 'vue'

setup() {
  onMounted(() => {
    console.log('组件挂载完成')
  })
  
  onUpdated(() => {
    console.log('组件更新')
  })
  
  onUnmounted(() => {
    console.log('组件卸载')
  })
}
```

## 课后练习
1. 创建一个组件，使用 setup 函数返回多个变量
2. 使用 `<script setup>` 重写上述组件
3. 在 setup 中添加生命周期钩子并观察执行顺序
