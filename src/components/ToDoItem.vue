<template>
  <li :class="{ done: todo.done }">
    <input type="checkbox" :checked="todo.done" @change="$emit('toggle', todo.id)" />
    <span>{{ todo.text }}</span>
    <button @click="$emit('remove', todo.id)">Eliminar</button>
  </li>
</template>

<script>
export default {
  name: 'TodoItem',
  props: {
    todo: { type: Object, required: true }
  }
}
</script>

<style scoped>
li {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 0;
  border-bottom: 1px solid #eee;
}
li.done span {
  text-decoration: line-through;
  color: #888;
}
button {
  margin-left: auto;
  background: #e74c3c;
  border: none;
  color: white;
  padding: 4px 8px;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background: #c0392b;
}
</style>
