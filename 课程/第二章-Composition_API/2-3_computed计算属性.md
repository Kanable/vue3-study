# 2-3 computed计算属性

## computed 基础

计算属性是基于响应式数据进行计算并缓存的属性。

### 基本语法
```javascript
import { ref, computed } from 'vue'

const count = ref(0)

// 只读计算属性
const doubleCount = computed(() => {
  return count.value * 2
})

console.log(doubleCount.value) // 0
count.value++
console.log(doubleCount.value) // 2
```

### getter 与 setter

计算属性默认是只读的，但可以添加 setter：

```javascript
const count = ref(0)

const doubleCount = computed({
  get: () => count.value * 2,
  set: (val) => {
    count.value = val / 2
  }
})

doubleCount.value = 100
console.log(count.value) // 50
```

## computed vs methods

| 特性 | computed | methods |
|------|----------|---------|
| 缓存 | ✅ 有缓存 | ❌ 无缓存 |
| 调用 | 访问时执行 | 调用时执行 |
| 性能 | 数据不变时返回缓存 | 每次调用都执行 |

```javascript
// methods: 每次调用都执行
const getDate = () => new Date().toLocaleString()

// computed: 有缓存，只在依赖变化时重新计算
const now = computed(() => new Date().toLocaleString())
```

## 实际应用示例

### 示例1：过滤列表
```vue
<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const items = ref([
  { id: 1, name: 'Apple', category: 'fruit' },
  { id: 2, name: 'Carrot', category: 'vegetable' },
  { id: 3, name: 'Banana', category: 'fruit' },
  { id: 4, name: 'Broccoli', category: 'vegetable' }
])

const filteredItems = computed(() => {
  if (!searchQuery.value) return items.value
  return items.value.filter(item => 
    item.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

const fruitItems = computed(() => 
  items.value.filter(item => item.category === 'fruit')
)
</script>

<template>
  <input v-model="searchQuery" placeholder="搜索..." />
  
  <h3>搜索结果:</h3>
  <ul>
    <li v-for="item in filteredItems" :key="item.id">
      {{ item.name }} - {{ item.category }}
    </li>
  </ul>
  
  <h3>水果:</h3>
  <ul>
    <li v-for="item in fruitItems" :key="item.id">
      {{ item.name }}
    </li>
  </ul>
</template>
```

### 示例2：购物车总价
```vue
<script setup>
import { ref, computed } from 'vue'

const cart = ref([
  { name: 'iPhone', price: 6999, quantity: 1 },
  { name: 'AirPods', price: 1999, quantity: 2 },
  { name: 'Case', price: 99, quantity: 3 }
])

const totalPrice = computed(() => 
  cart.value.reduce((sum, item) => 
    sum + item.price * item.quantity, 0
  )
)

const discountPrice = computed(() => {
  const total = totalPrice.value
  return total > 10000 ? total * 0.8 : total
})

const itemCount = computed(() => 
  cart.value.reduce((sum, item) => sum + item.quantity, 0)
)
</script>

<template>
  <div>
    <h2>购物车</h2>
    <p>商品数量: {{ itemCount }}</p>
    <p>总价: ¥{{ totalPrice }}</p>
    <p>折后价: ¥{{ discountPrice }}</p>
  </div>
</template>
```

## 课后练习
1. 创建计算属性返回字符串的反转结果
2. 实现一个待办事项列表，分别计算已完成和未完成的数量
3. 创建一个计算器，使用计算属性处理加减乘除运算
4. 实现一个学生列表，过滤出成绩大于 60 分的学生
