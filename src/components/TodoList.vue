<script setup lang="ts">
import { ref } from 'vue'
type Todo = {
  id: number
  text: string
  completed: boolean
}
const todos = ref<Todo[]>([])

const taskInputText = ref('')

const handleAddTask = () => {
  todos.value.push({ id: Date.now(), text: taskInputText.value, completed: false })
  taskInputText.value = ''
}

const handleCompleteTask = (taskId: number) => {
  const task = todos.value.find((t) => t.id === taskId)
  if (!task) return
  task.completed = !task.completed
}

const handleDeleteTask = (taskId: number) => {
  todos.value = todos.value.filter((task) => task.id !== taskId)
}
</script>

<template>
  <div id="todo-app">
    <input id="todo-input" v-model="taskInputText" type="text" placeholder="Enter a task" />
    <button id="add-btn" @click="handleAddTask">Add task</button>
  </div>

  <ul id="todo-list" v-if="todos.length > 0">
    <li
      class="todo-item"
      :class="task.completed ? 'completed' : ''"
      v-for="task in todos"
      :key="task.id"
      @click="handleCompleteTask(task.id)"
    >
      {{ task.text }}
      <button class="delete-btn" @click="handleDeleteTask(task.id)">Delete</button>
    </li>
  </ul>
</template>

<style lang="css" scoped>
body {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
}

#todo-app {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}

#todo-input {
  width: 70%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

#add-btn {
  padding: 10px 20px;
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-left: 10px;
}

#add-btn:hover {
  background: #45a049;
}

#todo-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

.todo-item {
  background: white;
  padding: 15px;
  margin: 10px 0;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background 0.2s;
}

.todo-item:hover {
  background: #f9f9f9;
}

.todo-item.completed {
  text-decoration: line-through;
  opacity: 0.6;
  background: #e8e8e8;
}

.delete-btn {
  background: #f44336;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
}

.delete-btn:hover {
  background: #da190b;
}
</style>
