<!-- - crear una lista de tareas
- debe mostrar el titulo de la app
- Abajo un input para agregar la tarea 
- Abajo del input mostrar el listado de tareas con un checkbox cada tarea, usar  ul/li para la lista
- Si se marca el checkbox, mostrar la tarea como tachada -->
<template>
    <div>
        <h1>Todo List</h1> <br>

        <input type="text" v-model="item">
        <button @click="addTask">Add</button>

        <ul>
            <li class="lista" v-for="(todo, index) in todos" :key="index">
                <span :class="{finished:todo.finished}">{{ todo.task }}</span><input type="checkbox" v-model="todo.finished">
            </li>
        </ul>
    </div>

</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';
    import { reactive } from 'vue';

    let item = '';
    const todos = ref([]);

    const addTask = () => {
        if(item != ''){
            todos.value.push({
                finished: false,
                task: item
            })
            item = '';
        }
    }
</script>

<style scoped>
    ul{
        padding: 0;
    }
    .lista{
        width: 350px;
        list-style: none;
        padding-left: 8px;
        border: 1px solid green;
        margin-bottom: 3px;
    }

    .finished{
        text-decoration: line-through;
        color: red;
    }
</style>