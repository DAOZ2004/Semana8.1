<script setup>

    import {ref} from 'vue';

    import decepticons from '../assets/decepticons.png';
    import autobots from '../assets/autobots.png';
    const BVB = "https://upload.wikimedia.org/wikipedia/commons/1/19/Logo_black_veil_brides_flipped.png"
    const Decep = decepticons
    const Enlace = "https://tfwiki.net/mediawiki/images2/thumb/8/8d/Symbol_decept_reg.png/250px-Symbol_decept_reg.png"
    const Auto = autobots

    const imagenActual = ref(Decep)

    const CambiarImagen=()=>{
        imagenActual.value = Auto
    }

</script>


<template>
   <img v-bind:src="BVB" alt="" srcset="">

   <div>

    <img :src="imagenActual" alt="">
    <br>
    <a :href="Enlace">Enlace</a>

   </div>
   <button @click="CambiarImagen">Cambiar la imagen</button>

</template>


<style scoped>

</style>
