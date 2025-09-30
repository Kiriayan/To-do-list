<template>
  <section>
    <form @submit.prevent="addTodo" class="form">
      <input v-model="newTask" placeholder="Escribe una tarea..." />
      <button type="submit">Agregar</button>
    </form>

    <ul v-if="todos.length" class="list">
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @toggle="toggleTodo"
        @remove="removeTodo"
      />
    </ul>

    <p v-else>No hay tareas. ¡Agrega una arriba!</p>
  </section>
</template>

<script>
import { ref } from 'vue'
import TodoItem from './TodoItem.vue'

export default {
  name: 'TodoList',
  components: { TodoItem },
  setup() {
    const newTask = ref('')
    const todos = ref([
      { id: 1, text: 'Sacar la basura', done: false },
      { id: 2, text: 'Hacer las compras', done: true }
    ])

    const addTodo = () => {
      if (!newTask.value.trim()) return
      todos.value.push({
        id: Date.now(),
        text: newTask.value,
        done: false
      })
      newTask.value = ''
    }

    const toggleTodo = (id) => {
      const t = todos.value.find(item => item.id === id)
      if (t) t.done = !t.done
    }

    const removeTodo = (id) => {
      todos.value = todos.value.filter(item => item.id !== id)
    }

    return { newTask, todos, addTodo, toggleTodo, removeTodo }
  }
}
</script>

<style scoped>
.form {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}
input {
  flex: 1;
  padding: 8px;
}
button {
  padding: 8px 12px;
  background: #42b883;
  border: none;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background: #339970;
}
.list {
  list-style: none;
  padding: 0;
}
</style>
