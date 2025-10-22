<script setup>
import { ref } from 'vue'
const props = defineProps({
    tab:Array
})
 
const li= ref('listyle')
const ul = ref('ul')
const span = ref('span')
 
 
 
 
 
// const list = ref('list')
// console.log(list);
 
 
 
</script>
 
<template>
  <ul :class="ul">
   
    <li v-for="student in tab" :class="li">
      <p :class="span"> <strong>Name:</strong> {{ student.name }}</p>
      <p :class="span"><strong>Email:</strong> {{ student.email }}</p>
      <p :class="span"><strong>Username:</strong> {{ student.username }}</p>
    </li>
  </ul>
</template>
<style>
.ul{
    display: flex;
    flex-direction: column;
    gap: 10px;
    background-color: #d5d4d4d9;
    padding: 1rem;
    border-radius: 10px;
    height: 500px;
    overflow: auto;
    width: 95%;
}
.listyle{
    display: flex;
    justify-content: space-between;
    background-color: #ffed6748;
    padding: 0.4rem 1rem;
    margin: 10px;
    list-style-type: none;
    border-radius: 10px;
    box-shadow: 0px 0px 10px 5px rgba(69, 69, 69, 0.428);
    transition: 0.7s;
}
.listyle:hover{
    transform: scale(1.02);
}
.span{
    /* margin-right: 5rem; */
    /* font-weight: 600; */ 
}
</style>
