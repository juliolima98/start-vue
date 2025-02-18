<script setup>
    /** Imports **/

    /** Properties **/

    /** Definitions **/
    const emit = defineEmits([])

    const props = defineProps(['items'])
    /** Methods **/

    /** Computed Properties **/

</script>

<template>
    <div style="margin-top: 25px;">
        <ul>
            <li v-for="(item, index) in items">
                {{ item }}
            </li>
        </ul>
    </div>
</template>

<style scoped>
</style>