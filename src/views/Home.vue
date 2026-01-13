<script setup lang="ts">
import TodoList from '@/components/TodoList.vue'

defineOptions({ name: 'HomeView' })
</script>

<template>
  <div>
    <h1>Todo Component below</h1>
    <TodoList />
  </div>
</template>
