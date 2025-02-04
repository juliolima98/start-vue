<template>
    <!-- <h1>{{ name }} {{ lastname }}</h1>-->
    <h1 style="margin-bottom: 10px;">{{ title }}</h1>

    <div>
        Name: {{ name }}
        <br>
        Text:
        <br>
        <p style="white-space: pre-line;">{{ text }}</p>
        <br>
        <textarea v-model="text"></textarea>
    </div>

    <input type="text" v-model="name">

    <br>
    Estado: <span>{{ state }}</span> <br>
    <select v-model="state">
        <option v-for="(estado, key) in estados"
        :value="estado"
        :key="key"
        >
            {{ estado }}
        </option>
    </select>

    <br><br>

    number: {{ number }} <br>
    <input type="text" v-model.number="number">
</template>

<script setup>
    import { ref } from 'vue'
    // import { computed } from 'vue';
    // import { reactive } from 'vue';

    const title = ref('Input Bindings')
    const name = ref('')
    const text = ref('')
    const state = ref('Inactivo')
    const number = ref(0)

    const estados = ref(['Activo','Inactivo','lo que sea'])

</script>

<style scoped>
</style>