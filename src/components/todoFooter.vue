<script setup>
import { computed } from 'vue'

// 接收当前显示的任务列表和当前筛选条件
const props = defineProps({
  todos: {
    type: Array,
    required: true,
  },
  filter: {
    type: String,
    required: true,
  },
})

// 声明切换筛选条件和清空任务两个事件
const emit = defineEmits(['change-filter', 'clear'])

// 统计当前显示列表中还未完成的任务数量
const remainingCount = computed(() => props.todos.filter((todo) => !todo.completed).length)
</script>

<template>
  <footer>
    <p>共有{{ todos.length }}项,还剩{{ remainingCount }}项</p>
    <div class="actions">
      <!-- 父组件收到筛选条件后会重新计算 visibleTodos -->
      <button type="button" :class="{ active: filter === 'all' }" @click="emit('change-filter', 'all')">
        全部
      </button>
      <button
        type="button"
        :class="{ active: filter === 'completed' }"
        @click="emit('change-filter', 'completed')"
      >
        已完成
      </button>
      <button
        type="button"
        :class="{ active: filter === 'pending' }"
        @click="emit('change-filter', 'pending')"
      >
        待完成
      </button>
      <button type="button" class="clear" @click="emit('clear')">清空任务</button>
    </div>
  </footer>
</template>

<style scoped>
footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  border: 2px solid #1f2937;
  border-radius: 10px;
}

p {
  margin: 0;
  color: #4b5563;
  font-size: 14px;
  white-space: nowrap;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

button {
  padding: 7px 11px;
  color: #374151;
  background: #e5e7eb;
  border: 2px solid transparent;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}

button:hover,
button.active {
  border-color: #1f2937;
}

button.clear {
  color: #b91c1c;
  background: #fee2e2;
}
</style>
