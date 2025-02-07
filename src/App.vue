<template>
    <Title
    class="background"
    :class="{'show-error':error,
    display:!error}"
    text="Mi primer titulo"
    />
    <Counter />
    <br><br>
    <ul>
        <PostItem
        v-for="(post,index) in posts"
        :key="indx"
        :id="post.id"
        :title="post.title"
        />
    </ul>
    <br><br>
    <ul>
        <li>item 1</li>
        <li>item 2</li>
    </ul>
</template>

<script setup>
    import { ref } from 'vue'
    // import { computed } from 'vue';
    // import { reactive } from 'vue';
    import Title from '@/components/Title.vue'
    import Counter from './components/Counter.vue';
    import PostItem from './components/PostItem.vue';

    const error = ref(true)

    const posts = ref([
        { id: 1, title: 'My journey with Vue' },
        { id: 2, title: 'Blogging with Vue' },
        { id: 3, title: 'Why Vue is so fun' }
    ])
</script>

<style scoped>
    .background {
        background-color: blue; color:white
    }

    .show-error {
        display: block;
        background-color: red; color: white;
    }

    .display {
        display: none;
    }
</style>