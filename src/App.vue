<script setup>
import { computed, ref } from 'vue'
import TodoFooter from './components/todoFooter.vue'
import TodoHeader from './components/todoHeader.vue'
import TodoMain from './components/todoMain.vue'

// 保存全部待办事项：id 用于定位任务，completed 表示是否已完成
const todos = ref([
  { id: 1, text: '打球', completed: false },
  { id: 2, text: '唱歌', completed: true },
  { id: 3, text: '写代码', completed: false },
])

// 当前筛选条件：all 表示全部，completed 表示已完成，pending 表示待完成
const filter = ref('all')

// 根据筛选条件生成要显示的任务，原始 todos 数据不会被覆盖
const visibleTodos = computed(() => {
  if (filter.value === 'completed') {
    return todos.value.filter((todo) => todo.completed)
  }

  if (filter.value === 'pending') {
    return todos.value.filter((todo) => !todo.completed)
  }

  return todos.value
})

// 新增任务：生成新的 id，新任务默认处于待完成状态
function addTodo(text) {
  const maxId = todos.value.reduce((max, todo) => Math.max(max, todo.id), 0)
  todos.value.push({ id: maxId + 1, text, completed: false })
}

// 根据 id 找到对应任务，并切换它的完成状态
function toggleTodo(id) {
  const todo = todos.value.find((item) => item.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}

// 过滤掉指定 id 的任务，实现删除
function deleteTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

// 接收底部组件传来的筛选条件
function changeFilter(value) {
  filter.value = value
}

// 清空任务，并把筛选条件恢复为“全部”
function clearTodos() {
  todos.value = []
  filter.value = 'all'
}
</script>

<template>
  <main class="todo-app">
    <!-- 子组件负责展示，具体操作通过事件交给父组件处理 -->
    <TodoHeader @add="addTodo" />
    <TodoMain :todos="visibleTodos" @toggle="toggleTodo" @delete="deleteTodo" />
    <TodoFooter
      :todos="visibleTodos"
      :filter="filter"
      @change-filter="changeFilter"
      @clear="clearTodos"
    />
  </main>
</template>

<style scoped>
.todo-app {
  width: min(760px, calc(100% - 32px));
  margin: 48px auto;
  padding: 30px;
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 12px 35px rgb(31 41 55 / 12%);
}

@media (max-width: 560px) {
  .todo-app {
    margin: 20px auto;
    padding: 20px 16px;
  }
}
</style>
