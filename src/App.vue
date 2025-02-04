<template>
    <h1>{{ watchers }}</h1>

    <input type="checkbox" v-model="option">

    <div style="margin-top: 15px;">
        {{ msg }}
    </div>
</template>

<script setup>
    import { ref, watch } from 'vue'
    // import { computed } from 'vue';
    // import { reactive } from 'vue';

    const option = ref(false)
    const msg = ref()

    watch(option, () => {
        if(option.value) {
            msg.value = "El valor es verdadero"
        }
        else {
            msg.value = ""
        }
    })
</script>

<style scoped>
</style>