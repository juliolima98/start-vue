<template>
    <h1 v-if="show">Comprobacion condicional en vue</h1>
    <h1 v-else>No es comprobacion condicional</h1>
    <br><br>

    <template v-if="!show">
        <span>
            test
        </span>

        <h3>subtitulo</h3>

        <p>Este es un parrafo</p>
    </template>

    <br>

    <p v-show="show">
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Atque laboriosam molestias aspernatur doloremque ex natus nesciunt in? Amet libero vitae quo quam repellat illum deserunt dolor, architecto beatae repudiandae odio.
    </p>

    <br>

    <button @click="change">Cambiar</button>

    <br><br>

    <ul>
        <li v-for="item in items">
            {{ item.name }}
        </li>
    </ul>


    <br><br>

    <table class="table">
        <thead>
            <tr>
                <th>Name</th>
                <th>Lastname</th>
                <th>Age</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="({name,lastname},key) in items" :key="key">
                <td>{{ key }}</td>
                <td>{{ name }}</td>
                <td>{{ lastname }}</td>
                <!-- <td>{{ item.age }}</td> -->
            </tr>
        </tbody>
    </table>

    <br><br>

    <ul>
        <li v-for="(value, key) in myObject">
            {{ key }}: {{ value }}
        </li>
    </ul>

    <br><br>

    <button @click="greet">Greet</button>
</template>

<script setup>
    import { ref } from 'vue'
    import { computed } from 'vue';
    import { reactive } from 'vue';

    const show = ref(false)

    const change = () => {
        show.value = !show.value
    }

    const items = ref([
                        { name: 'Foo', lastname: 'haskdjhf', age: 25 },
                        { name: 'Bar', lastname: 'haskdjhf', age: 25 },
                        { name: 'FooBar', lastname: 'haskdjhf', age: 25 },
                        { name: 'BarFoo', lastname: 'haskdjhf', age: 25 },
                        { name: 'Foo2', lastname: 'haskdjhf', age: 25 },
                        { name: 'Bar2', lastname: 'haskdjhf', age: 25 },
                        { name: 'Bar3', lastname: 'haskdjhf', age: 25 },
                    ])


    const itemsToUpperCase = computed(() => {
        return items.value.filter((item) => {
            return [item.name.toUpperCase(),item.lastname]
        })

    })

    const myObject = reactive({
        title: 'How to do lists in Vue',
        author: 'Jane Doe',
        publishedAt: '2016-04-10',
        edition: 3
    })

    const name = ref('Vue.js')

    function greet(event) {
        alert(`Hello ${name.value}!`)
        // `event` is the native DOM event
        if (event) {
            alert(event.target.tagName)
        }
    }
</script>

<style scoped>
.table tr, td {
    border: 1px white solid;
}
</style>