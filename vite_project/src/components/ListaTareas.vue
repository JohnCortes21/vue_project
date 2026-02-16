<template>
    <div class="lista-tareas">
        <h2>Lista de Tareas</h2>
       <input type="text" v-model="nuevaTarea" @keyup.enter="agregarTarea" placeholder="Agregar nueva tarea">
        <button @click="agregarTarea">Agregar</button>
        <ul>
            <li v-for="(tarea, index) in tareas" :key="index">
                {{ tarea }}
                <button @click="eliminarTarea(index)">Eliminar</button>
            </li>
        </ul>
    </div>
</template>
<script setup>
import { ref } from 'vue'

const nuevaTarea = ref('')
const tareas = ref([])

function agregarTarea() {
  if (nuevaTarea.value.trim() !== '') {
    tareas.value.push(nuevaTarea.value)
    nuevaTarea.value = ''
  }
}

function eliminarTarea(index) {
  tareas.value.splice(index, 1)
}
</script>
<style scoped></style>