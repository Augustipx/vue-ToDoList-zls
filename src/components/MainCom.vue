<script setup>
// 接收父组件传入的当前显示任务列表
defineProps({
  todos: {
    type: Array,
    required: true,
  },
})

// 声明切换完成状态和删除任务两个事件
defineEmits(['toggle', 'delete'])
</script>

<template>
  <section class="todo-list">
    <!-- 列表为空时显示提示 -->
    <p v-if="todos.length === 0" class="empty">暂无待办事项</p>

    <ul v-else>
      <li v-for="(todo, index) in todos" :key="todo.id">
        <label>
          <!-- 勾选状态由 todo.completed 决定，变化时把任务 id 发送给父组件 -->
          <input type="checkbox" :checked="todo.completed" @change="$emit('toggle', todo.id)" />
          <span :class="{ completed: todo.completed }">{{ index + 1 }}. {{ todo.text }}</span>
        </label>
        <button
          type="button"
          class="delete"
          :aria-label="`删除${todo.text}`"
          @click="$emit('delete', todo.id)"
        >
          ×
        </button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.todo-list {
  min-height: 150px;
  margin: 20px 0;
  border-top: 1px solid #d1d5db;
}

ul {
  padding: 0;
  margin: 0;
  list-style: none;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 58px;
  border-bottom: 1px solid #d1d5db;
}

label {
  display: flex;
  flex: 1;
  align-items: center;
  gap: 10px;
  padding: 14px 0;
  cursor: pointer;
}

input[type='checkbox'] {
  width: 17px;
  height: 17px;
  accent-color: #1f2937;
  cursor: pointer;
}

.completed {
  color: #9ca3af;
  text-decoration: line-through;
}

.delete {
  width: 34px;
  height: 34px;
  color: #374151;
  background: #e5e7eb;
  border: 0;
  border-radius: 8px;
  cursor: pointer;
  font-size: 20px;
  line-height: 1;
}

.delete:hover {
  color: #fff;
  background: #dc2626;
}

.empty {
  padding: 48px 0;
  margin: 0;
  color: #9ca3af;
  text-align: center;
}
</style>
