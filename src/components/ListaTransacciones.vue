<template>
  <div class="lista-transacciones">
    <h2>Mis Transacciones</h2>
    <ul>
      <li v-for="(transaccion, index) in transacciones" :key="index">
        <span :class="transaccion.tipo === 'ingreso' ? 'verde' : 'rojo'">
          {{ transaccion.descripcion }}
          <span>{{ transaccion.tipo === 'ingreso' ? '+' : '-' }}${{ transaccion.cantidad }}</span>
        </span>
        
        <div class="acciones">
          <button @click="editar(index)">Editar</button>
          <button @click="eliminar(index)">Eliminar</button>
        </div>
      </li>
    </ul>
  </div>
</template>
  
  <script setup>
  import { defineProps, defineEmits } from 'vue';
  import FinanzasForm from './FinanzasForm.vue';
  
  const props = defineProps(['transacciones'])
  const emit = defineEmits(['eliminar-transaccion'])
  
  const editar = (index) => {
    const formulario = FinanzasForm
    formulario.iniciarEdicion(props[index])
  }
  
  const eliminar = (index) => {
    emit('eliminar-transaccion', index)
  }
  </script>
  
  <style scoped>
  .lista-transacciones {
    margin-top: 20px;
  }
  
  ul {
    list-style: none;
    padding: 0;
  }
  
  li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px;
    background-color: #fff;
    border-bottom: 1px solid #ddd;
  }
  
  .verde { 
    color: green; 
  }

  .rojo { 
    color: red; 
  }
  
  .acciones {
    display: flex;
    gap: 10px;
  }
  
  button {
    padding: 5px 10px;
    cursor: pointer;
  }
  
  button:first-child {
    background-color: #2196F3;
    color: white;
    border: none;
    border-radius: 4px;
  }
  
  button:last-child {
    background-color: #f44336;
    color: white;
    border: none;
    border-radius: 4px;
  }
</style>