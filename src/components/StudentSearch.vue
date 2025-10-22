<script setup>
import {  ref } from 'vue';
const showForm = ref(false);
const searchInput = ref('')

const btn = ref('btn')
const div = ref('div')
 
const emit = defineEmits(['search', 'show-form'])
 
function searching(){
    emit ('search' ,searchInput.value)
}

function getForm(){
    emit('show-form', showForm.value )
}

 
 
 
</script>
 
<template>
  <div :id="div">
      <input type="search" v-model="searchInput" @input="searching" placeholder="Recherchez un étudiant" >
      <button :class="btn" @click="getForm"> <span class="material-icons">add</span></button>
  </div>
   
   
</template>
<style>
#div{
    position: relative;
}
.btn{
    position:absolute;
    right: 60px;
    top: 0px;
}
input{
    padding: 0.4rem;
    display: flex;
    justify-self: center;
    width: 70%;
    margin: 30px;

}

.material-icons{
    color: green;
}
 
</style> 