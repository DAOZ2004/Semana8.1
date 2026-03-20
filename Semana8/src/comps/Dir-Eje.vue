<script setup>
   import {ref} from 'vue';

   let txt = ref('')

   let arreglo = ref([
    'Manzanas',
    'Peras',
    'Uvas'
   ]);

   const visible = ref(true)

   let parrafo = ref('<h1>Este parrafo se inserta por el v-html</h1>')

   let vColor = {
     mounted:(el,binding) =>{
        el.style.color=binding.value
     }
   }

   let vFocus = {
    mounted: (el) =>el.focus()
   }

   function mensaje(txt){
    alert(txt);
   }

</script>


<template>

    <input v-model="txt" type="text" placeholder="Escribe aqui">
    <p> {{ txt }}</p>


   <h1>Listado de super</h1>
   <ul>

     <li v-for="(Element,index) in arreglo" :key="index" >
        {{ index +1 }}.{{ Element }}
     </li>

   </ul>

   <div>
    <button @click="visible =!visible">{{ visible ? 'Ocultar':'Mostrar' }}Mensaje</button>
    <p v-if="visible">Aqui estoy</p>
    <p v-else>No estoy</p>
    <p v-show="visible">Aqui estoy</p>
    
   </div>

  <div>
    <p v-html="parrafo"></p>
  </div>

  <p v-color="'maroon'">Directiva personalizada</p>

  <input v-focus type="text" placeholder="Foco automatico"> 

  <button @click="mensaje('Yogoshimacritein')">Presiona aqui</button>

</template>




<style scoped>

</style>