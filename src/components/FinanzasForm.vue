<template>
    <form @submit.prevent="guardarTransaccion">
      <div class="campo">
        <label for="descripcion">Descripción:</label>
        <input 
          type="text" 
          id="descripcion" 
          v-model="transaccion.descripcion"
          required
        >
      </div>
  
      <div class="campo">
        <label for="cantidad">Cantidad:</label>
        <input 
          type="number" 
          id="cantidad" 
          v-model.number="transaccion.cantidad"
          min="0"
          step="0.01"
          required
        >
      </div>
  
      <div class="campo">
        <label>Tipo:</label>
        <select v-model="transaccion.tipo" required>
          <option value="ingreso">Ingreso</option>
          <option value="gasto">Gasto</option>
        </select>
      </div>
  
      <button type="submit">{{ modoEdicion ? 'Guardar Cambios' : 'Agregar Transacción' }}</button>
    </form>
  </template>
  
  <script setup>
  import { ref, defineEmits, defineProps } from 'vue';
  
  const emits = defineEmits(['agregar-transaccion', 'editar-transaccion'])
  
  const transaccion = ref({
    descripcion: '',
    cantidad: 0,
    tipo: 'ingreso'
  })
  
  const guardarTransaccion = () => {
    emits('agregar-transaccion', {...transaccion.value})
    transaccion.value = {
      descripcion: '',
      cantidad: 0,
      tipo: 'ingreso'
    }
  }
</script>
  
  <style scoped>
  form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    padding: 20px;
    background-color: #f5f5f5;
    border-radius: 8px;
  }
  
  .campo {
    display: flex;
    flex-direction: column;
    gap: 5px;
    color: black;
  }
  
  label {
    font-weight: bold;
  }
  
  input, select {
    padding: 8px;
    border: 1px solid #ddd;
    border-radius: 4px;
  }
  
  button {
    padding: 10px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
  
  button:hover {
    background-color: #45a049;
  }
  </style>