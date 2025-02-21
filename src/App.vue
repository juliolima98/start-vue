<template>
    <h1>Exercise 1</h1>

    <div>
        Name: <input type="text" v-model="product.name">        
    </div>

    <div>
        Brands:
        <select v-model="product.brand">
            <option>Huawei</option>
            <option>Apple</option>
            <option>Redmi</option>
            <option>Alcatel</option>
            <option>Nokia</option>
        </select>
    </div>

    <div>
        Price: <input type="text" v-model="product.price">
    </div>

    <div>
        Discount: <input type="checkbox" v-model="product.hasDiscount">        
    </div>

    <div>
        <button @click="submitData">Add Product</button>
    </div>

    <div v-if="product.hasDiscount">
        Percent of discount: <input type="number" v-model="product.discountPercent" min="0" max="100"> %
    </div>

    <div>
        <p><strong>Final Price:</strong> {{ finalPrice }} </p>
    </div>


    <div>
        <h2>List of Products</h2>
        <table border="1">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Brand</th>
                    <th>Price</th>
                    <th>Discount</th>
                    <th>Final price</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(product, index) in products" :key="index">
                    <td>{{ product.name }}</td>
                    <td>{{ product.brand }}</td>
                    <td>{{ product.price }}</td>
                    <td>{{ product.hasDiscount ? product.discountPercent + '%' : 'No' }}</td>
                    <td>{{ product.finalPrice }}</td>                
                </tr>
            </tbody>
        </table>
    </div>
</template>

<script setup>
import { reactive } from 'vue';
import { computed } from 'vue';
import { watch } from 'vue';


// Objeto reactivo que almacena los datos del formulario
const product = reactive({
    name: '',
    brand: '',
    price: '',
    hasDiscount: false,
    discountPercent: 0
});

// Lista reactiva de productos
const products = reactive([]);


// Función para agregar un producto a la lista
const submitData = () => {
    if (!product.name || !product.brand || !product.price) {
        alert("Todos los campos son obligatorios.");
        return;
    }

    // Agregar una copia de product a products
    products.push({ 
        ...product, 
        finalPrice: finalPrice.value // Se almacena el precio final calculado

    });

    // Limpiar el objeto product después de agregar
    product.name = '';
    product.brand = '';
    product.price = '';
    product.discount = false;
};

// Propiedad computada para calcular el precio final con descuento
const finalPrice = computed(() => {
    if (product.hasDiscount && product.discountPercent > 0) {
        return product.price - (product.price * product.discountPercent / 100);
    }
    return product.price;
});

// Watcher para validar que solo se ingresen números positivos en price
watch(() => product.price, (newPrice, oldPrice) => {
    // Convertir a número y eliminar caracteres no numéricos
    let numPrice = Number(newPrice);

    if (isNaN(numPrice) || numPrice < 0) {
        product.price = oldPrice; // Restaurar el valor anterior si es inválido
    }
});

// Watcher para asegurarse de que el porcentaje de descuento sea válido (0-100)
watch(() => product.discountPercent, (newDiscount) => {
    if (newDiscount < 0) {
        product.discountPercent = 0;
    } else if (newDiscount > 100) {
        product.discountPercent = 100;
    }
});
</script>



<style scoped>
div {
    margin-bottom: 10px;
}

input, select, button {
    margin-left: 10px;
}
</style>