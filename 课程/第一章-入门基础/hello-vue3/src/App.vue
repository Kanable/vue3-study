<script setup>
import { ref } from 'vue'

const message = ref('我的第一111111111111111')
const inputValue = ref('')

const reset = () => {
  inputValue.value = ''
}
</script>

<template>
  <div class="container">
    <h1 class="title">{{ message }}</h1>
    <p class="preview">输入内容: {{ inputValue || '暂无' }}</p>
    <div class="input-group">
      <input
        v-model="inputValue"
        type="text"
        placeholder="请输入内容"
        class="input-field"
      />
      <button class="btn-reset" @click="reset">重置</button>
    </div>
  </div>
</template>

<style scoped>

.title {
  width: 100%;
  word-wrap: break-word;
  overflow-wrap: break-word;
}
.container {
  max-width: 400px;
  margin: 50px auto;
  padding: 30px;
  text-align: center;
  font-family: Arial, sans-serif;
}
h1 {
  color: #42b983;
  margin: 0 0 20px 0;
  overflow-wrap: break-word;
  line-height: 1.3;
  font-size: 28px;
}
.preview {
  color: #666;
  font-size: 18px;
  margin: 20px 0;
}
.input-group {
  display: flex;
  gap: 10px;
  justify-content: center;
}
input {
  padding: 10px 16px;
  border: 2px solid #42b983;
  border-radius: 6px;
  font-size: 16px;
  outline: none;
  width: 200px;
}
input:focus {
  border-color: #2c8f66;
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2);
}
button {
  padding: 10px 20px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.2s;
}
button:hover {
  background: #2c8f66;
}
</style>
