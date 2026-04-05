# 4-1 Vue Router4入门

## 安装 Vue Router
```bash
npm install vue-router
```

## 基本配置

### router/index.js
```javascript
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import About from '../views/About.vue'
import User from '../views/User.vue'

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/about',
    name: 'About',
    component: About
  },
  {
    path: '/user/:id',
    name: 'User',
    component: User,
    props: true
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

### main.js
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

## 路由视图

### App.vue
```vue
<script setup>
</script>

<template>
  <nav>
    <router-link to="/">首页</router-link>
    <router-link to="/about">关于</router-link>
    <router-link :to="{ name: 'User', params: { id: 1 }}">用户</router-link>
  </nav>
  
  <router-view />
</template>

<style>
router-link {
  margin: 0 10px;
  text-decoration: none;
  color: #333;
}
router-link.active {
  color: #42b983;
}
</style>
```

## 路由参数

### 动态路由
```javascript
// 路由定义
{ path: '/user/:id', component: User }

// User.vue
<script setup>
defineProps(['id'])

import { useRoute } from 'vue-router'
const route = useRoute()
console.log(route.params.id)
</script>
```

## 编程式导航

```javascript
import { useRouter } from 'vue-router'

const router = useRouter()

// 跳转
router.push('/home')
router.push({ name: 'User', params: { id: 1 } })
router.push({ path: '/user', query: { name: '张三' } })

// 历史管理
router.back()
router.forward()
router.go(-1)
```

## 嵌套路由

### 路由配置
```javascript
{
  path: '/user/:id',
  component: User,
  children: [
    { path: '', redirect: 'profile' },
    { path: 'profile', component: UserProfile },
    { path: 'posts', component: UserPosts }
  ]
}
```

### User.vue
```vue
<template>
  <div class="user">
    <h2>用户 {{ $route.params.id }}</h2>
    <nav>
      <router-link :to="{ name: 'UserProfile' }">个人资料</router-link>
      <router-link :to="{ name: 'UserPosts' }">帖子</router-link>
    </nav>
    <router-view />
  </div>
</template>
```

## 导航守卫

```javascript
const router = createRouter({
  routes,
  history: createWebHistory()
})

// 全局前置守卫
router.beforeEach((to, from) => {
  const isAuthenticated = localStorage.getItem('token')
  
  if (to.meta.requiresAuth && !isAuthenticated) {
    return { name: 'Login' }
  }
  return true
})

// 全局后置守卫
router.afterEach((to, from) => {
  document.title = to.meta.title || '默认标题'
})
```

## 课后练习
1. 创建包含首页、关于、联系三个页面的路由
2. 实现带参数的详情页路由
3. 创建嵌套路由实现用户个人中心
4. 使用导航守卫实现登录验证
