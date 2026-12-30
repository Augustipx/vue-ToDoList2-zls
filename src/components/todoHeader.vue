<script setup>
import { ref } from 'vue'

// 声明向父组件发送 add 事件
const emit = defineEmits(['add'])

// 保存输入框中的新任务内容
const newTodo = ref('')

// 提交任务：空内容不添加，添加成功后清空输入框
function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return

  emit('add', text)
  newTodo.value = ''
}
</script>

<template>
  <header>
    <h1>待办事项</h1>
    <!-- 使用表单提交，点击按钮或按回车都可以添加任务 -->
    <form class="add-form" @submit.prevent="addTodo">
      <input v-model="newTodo" type="text" placeholder="请输入新任务" aria-label="新任务" />
      <button type="submit">添加任务</button>
    </form>
  </header>
</template>

<style scoped>
h1 {
  margin: 0 0 22px;
  font-size: 36px;
  text-align: center;
  letter-spacing: 2px;
}

.add-form {
  display: flex;
  width: min(100%, 620px);
  margin: 0 auto;
  overflow: hidden;
  border: 2px solid #1f2937;
  border-radius: 10px;
}

input {
  flex: 1;
  min-width: 0;
  padding: 12px 15px;
  border: 0;
  outline: 0;
}

input:focus {
  background: #f8fafc;
}

button {
  padding: 0 24px;
  color: #fff;
  background: #1f2937;
  border: 0;
  cursor: pointer;
}

button:hover {
  background: #374151;
}
</style>
