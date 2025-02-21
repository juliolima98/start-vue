<script setup>
    /** Imports **/

    /** Properties **/

    /** Definitions **/
    const emit = defineEmits([])

    const props = defineProps([])
    /** Methods **/

    /** Computed Properties **/

</script>

<template>
    <header class="header">
        <slot></slot>
    </header>
</template>

<style scoped>
    .header {
        background-color: green;
        margin-bottom: 20px;
    }
</style>