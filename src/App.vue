<script setup>
import { ref } from 'vue'
import Child from './Child.vue'

const message = ref('')
const handleMessage = (newMessage) => {
  message.value = newMessage
}
</script>

<template>
  <Child :message="message" @update="handleMessage"></Child>
</template>

<style scoped></style>
