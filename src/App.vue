<template>
    <div class="container">
      <!-- Título de la aplicación -->
      <h1>Control Financiero</h1>
  
      <!-- Componente para agregar nuevas transacciones -->
      <FinanzasForm 
        @agregar-transaccion="agregarTransaccion"
        @editar-transaccion="editarTransaccion"
      />
  
      <!-- Lista de transacciones -->
      <ListaTransacciones 
        :transacciones="transacciones"
        @eliminar-transaccion="eliminarTransaccion"
      />
  
      <!-- Totales y balance -->
      <div class="totales">
        <p>Total Ingresos: +$ {{ totalIngresos }}</p>
        <p>Total Gastos: -$ {{ totalGastos }}</p>
        <p>Balance: {{ balance >= 0 ? '+' : '' }}$ {{ balance }}</p>
      </div>
    </div>
</template>
<script setup>
  import { ref, computed, onMounted, watch } from 'vue';
  import FinanzasForm from './components/FinanzasForm.vue';
  import ListaTransacciones from './components/ListaTransacciones.vue';
  
  // Estado principal de las transacciones
  const transacciones = ref([]);
  
  // Cargar datos desde localStorage al montar el componente
  onMounted(() => {
    const datosGuardados = localStorage.getItem('transacciones')
    if (datosGuardados) {
      transacciones.value = JSON.parse(datosGuardados)
    }
  })
  
  // Guardar cambios en localStorage cuando las transacciones cambien
  watch(transacciones, () => {
    localStorage.setItem('transacciones', JSON.stringify(transacciones.value))
  }, { deep: true })
  
  // Funciones para manejar transacciones
  const agregarTransaccion = (nuevaTransaccion) => {
    transacciones.value.push(nuevaTransaccion)
  }
  
  const eliminarTransaccion = (index) => {
    transacciones.value.splice(index, 1)
  }
  
  const editarTransaccion = (index, transaccionEditada) => {
    transacciones.value[index] = transaccionEditada
  }
  
  // Propiedades computadas para cálculos
  const totalIngresos = computed(() => {
    return transacciones.value
      .filter(t => t.tipo === 'ingreso')
      .reduce((sum, t) => sum + parseFloat(t.cantidad), 0)
      .toFixed(2)
  })
  
  const totalGastos = computed(() => {
    return transacciones.value
      .filter(t => t.tipo === 'gasto')
      .reduce((sum, t) => sum + parseFloat(t.cantidad), 0)
      .toFixed(2)
  })
  
  const balance = computed(() => {
    return (parseFloat(totalIngresos.value) - parseFloat(totalGastos.value)).toFixed(2)
  })
</script>
<style scoped>
  .container {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
  }
  
  .totales {
    margin-top: 20px;
    padding: 15px;
    background-color: #f5f5f5;
    border-radius: 8px;
    text-align: center;
  }
  
  .totales p {
    margin: 5px 0;
    font-weight: bold;
    color: black;
  }
</style>