<template>
  <main class="container">
    <h1>✅ Lista de tareas</h1>
    <TodoList />
  </main>
</template>

<script>
import TodoList from './components/TodoList.vue'

export default {
  name: 'App',
  components: { TodoList }
}
</script>

<style>
body {
  font-family: Arial, Helvetica, sans-serif;
  margin: 20px;
  background: #f9f9f9;
}
.container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
h1 {
  color: #333;
  text-align: center;
}
</style>
