<template>
    <!-- <h1>{{ name }} {{ lastname }}</h1>-->
    <h1>{{ fullname }}</h1>

    <div>Iva: {{ computedTax }}</div>

    <section>
        <b>{{ counter }}</b>
    </section>

    <div>
        {{ counter + 5 }}
    </div>

    <button @click="counter++">+</button>
    <button @click="counter--">-</button>
<br>
    <input type="text" v-model="name">

    <br>
    <br>
    <!-- <p>{{ parrafo }}</p> -->
    <input type="text" v-model="price">
</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';

    const counter = ref(0);
    const name = ref("Carlos")
    const lastname = "Juarez"

    const price = ref(0)
    const tax = 5

    const show = () => {
        console.log("estoy imprimiendo")
    }

    const fullname = computed(() => {
        return name.value +' '+  lastname
    })

    const computedTax = computed(() => {
        return price.value*(tax/100)
    })
</script>

<style scoped>
</style>