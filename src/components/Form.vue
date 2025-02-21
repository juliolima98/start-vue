<script setup>
    /** Imports **/
    import { ref } from 'vue';
    import Button from './Button.vue';

    /** Properties **/
    const item = ref('')

    /** Definitions **/
    const emit = defineEmits(['create-todo'])

    const props = defineProps(['label'])

    /** Methods **/
    const createTodo = () => {
        if(item.value !== "") {
            emit('create-todo',item.value)
            item.value = ""
            return
        }
    }

    /** Computed Properties **/

</script>

<template>
    <div>
        <form action="">
            <div>
                <label for="">{{ label }}</label>
            </div>
            <input
            type="text"
            v-model="item"
            @keypress.enter.prevent="createTodo"
            >
            <Button>
                Submit +
            </Button>
        </form>
    </div>
</template>

<style scoped>
</style>