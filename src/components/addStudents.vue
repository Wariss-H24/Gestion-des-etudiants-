<script setup>
import {ref, defineEmits} from 'vue'
const name = ref("")
const username = ref("")
const email = ref("")

const emit = defineEmits(['sendForm'])

function submiForm(){
    emit('sendForm', {name:name.value, username: username.value, email: email.value })
}

</script>

<template>
    <form action="" @submit.prevent="submiForm">

        <input v-model="name" type="text" name="" id="" placeholder="Enter Name" required>
        <input  v-model="username" type="text" name="" id="" placeholder="Enter UserName" required>
        <input v-model="email" type="email" name="" id="" placeholder="Enter Email" required>
        <input type="submit" value="SUBMIT">
    </form>
</template>

<style>
</style>