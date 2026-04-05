# 3-3 插槽Slots

## 插槽基础

插槽用于父组件向子组件传递 HTML 内容。

### 基本用法
```vue
<!-- 子组件 MyComponent.vue -->
<template>
  <div class="container">
    <slot>默认内容</slot>
  </div>
</template>

<!-- 父组件 -->
<MyComponent>
  <p>这是传递给子组件的内容</p>
</MyComponent>
```

## 具名插槽

一个组件可以有多个插槽，用 name 区分。

### 子组件
```vue
<template>
  <div class="layout">
    <header>
      <slot name="header">默认头部</slot>
    </header>
    <main>
      <slot name="content">默认内容</slot>
    </main>
    <footer>
      <slot name="footer">默认底部</slot>
    </footer>
  </div>
</template>
```

### 父组件
```vue
<MyComponent>
  <template #header>
    <h1>网站标题</h1>
  </template>
  <template #content>
    <p>页面主要内容</p>
  </template>
  <template #footer>
    <p>版权信息</p>
  </template>
</MyComponent>
```

## 作用域插槽

子组件可以通过插槽向父组件传递数据。

### 子组件 UserList.vue
```vue
<script setup>
defineProps({
  users: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <div>
    <slot 
      v-for="user in users" 
      :key="user.id"
      :user="user"
    >
      {{ user.name }}
    </slot>
  </div>
</template>
```

### 父组件
```vue
<script setup>
import UserList from './UserList.vue'

const users = [
  { id: 1, name: '张三', age: 25 },
  { id: 2, name: '李四', age: 30 },
  { id: 3, name: '王五', age: 28 }
]
</script>

<template>
  <UserList :users="users">
    <template #default="{ user }">
      <div class="user-card">
        <p>姓名: {{ user.name }}</p>
        <p>年龄: {{ user.age }}</p>
      </div>
    </template>
  </UserList>
</template>
```

## 动态插槽名

```vue
<script setup>
import { ref } from 'vue'

const currentSlot = ref('header')
</script>

<template>
  <MyComponent>
    <template #[currentSlot]>
      <p>动态插槽内容</p>
    </template>
  </MyComponent>
</template>
```

## 完整示例：Card 组件

### Card.vue
```vue
<script setup>
defineProps({
  title: String,
  image: String
})
</script>

<template>
  <div class="card">
    <div class="card-header">
      <slot name="header">
        <h3>{{ title }}</h3>
      </slot>
    </div>
    <div class="card-image">
      <slot name="image">
        <img :src="image" alt="card image" />
      </slot>
    </div>
    <div class="card-body">
      <slot name="default">
        <p>默认内容</p>
      </slot>
    </div>
    <div class="card-footer">
      <slot name="actions">
        <button>默认按钮</button>
      </slot>
    </div>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
  max-width: 300px;
}
.card-image img {
  width: 100%;
  height: auto;
}
</style>
```

### App.vue
```vue
<script setup>
import Card from './Card.vue'
</script>

<template>
  <Card title="Vue3 Card">
    <template #image>
      <img src="https://vuejs.org/logo.svg" alt="Vue" />
    </template>
    <template #default>
      <p>这是一个精美的卡片组件示例</p>
    </template>
    <template #actions>
      <button>了解更多</button>
      <button>收藏</button>
    </template>
  </Card>
</template>
```

## 课后练习
1. 创建一个 Layout 组件，包含 header、sidebar、main、footer 四个插槽
2. 创建一个 List 组件，使用作用域插槽传递每一项的数据
3. 创建一个 ConfirmDialog 组件，使用具名插槽定义标题、内容和按钮
4. 实现一个 FormContainer 组件，向内部表单组件传递验证规则
