<template>
    <!-- <h1>{{ name }} {{ lastname }}</h1>-->
    <h1>{{ fullname }}</h1>

    <div>Iva: {{ computedTax }}</div>
<!-- v-bind: -->
    <!-- <div :class="bg" style="color:white"> -->
    <div :class="background">
        <b>{{ counter }}</b>
    </div>

    <!-- <div class="text-white" :class="{ bg:isActive }"> -->
    <div :class="obj">
        {{ counter }}
    </div>
<!-- v-on:click -->
    <button @click="counter++">+</button>
    <button @click="counter--">-</button>
    <br>
    <input type="text" v-model="name">

    <br>
    <br>
    <!-- <p>{{ parrafo }}</p> -->
    <input type="text" v-model="price">
    <br><br>
    <button @click="change">Change</button>

    <br><br>
    <div style="color: red; font-weight: 700;">
        <span v-if="counter < 5">
            Menor a 5
        </span>

        <span v-else-if="counter > 5 && counter < 11">
            Mayor a 5 pero menor a 11
        </span>

        <span v-else>
            Es otro numero
        </span>
    </div>
</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';
    import { reactive } from 'vue';

    const counter = ref(0);
    const name = ref("Carlos")
    const lastname = "Juarez"
    const isActive = ref(true)

    const background = ref('bg')

    const obj = reactive({
        bg: false,
        'text-white': false
    })

    // const bg = ref('bg')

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

    const bg = computed(() => {
        if(counter.value < 10)
            return 'bg'
        else
            return 'bg2'
    })

    const change = () => {
        obj.bg = !obj.bg
        // isActive.value = !isActive.value
        background.value = 'bg2'
        // console.log(isActive.value)
    }
</script>

<style scoped>
</style>