<template>
    <Header>
        <h1>Titulo</h1>
        <h6>Subitulo</h6>
        <hr style="height: 0.5em; background-color: red;">
    </Header>
    <Form @create-todo="createTodo" label="Agregar tarea"/>
    <TodoList :items="myItems"/>
</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';
    import { reactive } from 'vue';
    import Form from './components/Form.vue';
    import TodoList from './components/TodoList.vue';
    import Header from './components/Header.vue';

    const items = ref([])

    const createTodo = (todo) => {
        items.value.push(todo)
        localStorage.setItem('items',JSON.stringify(items.value))
    }

    const myItems = computed(() => {
        if(items.value.length <= 0) {
            items.value = JSON.parse(localStorage.getItem('items'))
        }

        return items.value
    })
</script>

<style scoped>
</style>