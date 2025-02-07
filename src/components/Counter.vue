<script setup>
    /** Imports **/
    import { ref } from 'vue'

    /** Properties **/
    const counter = ref(0)

    /** Methods **/
    const add = () => {
        counter.value++
    }
</script>

<template>
    <div>
        <span class="count">{{ counter }}</span>
        <br>
        <button @click="add">+</button>
    </div>
</template>

<style scoped>
    .count {
        color: red;
        font-size: 1.5em;
    }
</style>