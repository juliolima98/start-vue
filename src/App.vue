<template>
    <Form @create-todo="createTodo" label="Agregar tarea"/>
    <TodoList :items="items"/>
</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';
    import { reactive } from 'vue';
    import Form from './components/Form.vue';
    import TodoList from './components/TodoList.vue';

    const items = ref([])

    const createTodo = (todo) => {
        items.value.push(todo)
    }
</script>

<style scoped>
</style>