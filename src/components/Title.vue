<script setup>
    /** Imports **/

    /** Properties **/

    /** Definitions **/
    const emit = defineEmits([])

    const props = defineProps(['text','color'])
    /** Methods **/

    /** Computed Properties **/

    console.log(props.text)
</script>

<template>
    <div class="background">
        <h1>{{ text }}</h1>
    </div>
</template>

<style scoped>
    .background {
        /* color:green;
        background-color: pink; */
    }
</style>