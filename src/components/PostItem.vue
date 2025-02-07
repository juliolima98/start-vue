<script setup>
    /** Imports **/
    // import { ref } from 'vue';

    /** Properties **/

    /** Definitions **/
    const emit = defineEmits([])

    const props = defineProps(['title','id'])
    /** Methods **/

    /** Computed Properties **/

</script>

<template>
    <li>
        {{ id }} - {{ title }} <button>+</button>
    </li>
</template>

<style scoped>
    li {
        color: pink;
        list-style: none;
    }
</style>