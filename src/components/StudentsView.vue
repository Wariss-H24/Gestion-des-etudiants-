<script setup>
import { computed } from 'vue';
import studentsList from './StudentList.vue';
import studentsSearch from './StudentSearch.vue';
import addStudents from './addStudents.vue';
import { ref,reactive, onMounted } from 'vue';
const verifyForm= ref(false)
//  const newUser = reactive({name:"", userName:"", email:""})
const students = ref([])
const body = ref('body')
const head = ref('head')
const title = ref('title')
 
const search= ref('')
 
const studentsFilter = computed(() => {
    if(!search.value) return students.value
    return students.value.filter(el => el.name.toLowerCase().includes(search.value.toLowerCase()) || el.email.toLowerCase().includes(search.value.toLowerCase()) || el.username.toLowerCase().includes(search.value.toLowerCase()))
})
function updateSearch(sear){
    search.value = sear
}
 
function displayForm(){
    verifyForm.value = true
}
 
 
onMounted(() => {
    const url = "https://jsonplaceholder.typicode.com/users?_limit=20";
 
    fetch(url)
        .then((response) => response.json())
        .then((data) => {
            students.value = data
        })
})

function addUser(e){
  students.value.unshift(e)
  verifyForm.value = false
    
}
 
</script>
 
<template>
    <div :class="body">
    <div :class="head">
        <h1 :class="title">GESTION DES ETUDIANTS</h1>
    </div>
    <studentsSearch @search="updateSearch" @show-form="displayForm"/>
    <addStudents v-if="verifyForm" @send-form="addUser"/>
    <studentsList :tab="studentsFilter" />
 
    </div>
</template>
<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');

body{
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: #f6f6f6e9;
    /* border: 1px solid; */
   
}
.body{
    /* border: 1px solid;
    padding: 2rem;
    background-color:#FAEDCD ;
    box-shadow: 0px 0px 5px rgba(0,0,0,0.3);
    border-radius: 18px;
    margin: 0 auto;
    max-width: 100%; */
    font-family: 'Poppins', sans-serif;
    font-size: 14px;
   
}
.head{
    text-align: center;
    /* margin-bottom: 1.5rem ;
    font-weight: bold;
    border: 1px solid; */
   
}
.head .title{
    font-size: 3em;
    color: #fbdf10c8;
}



 
</style>   