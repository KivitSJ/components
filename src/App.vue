<script setup>
import { ref } from 'vue'
import Child from './Child.vue'

const sharedMsg = ref('')
</script>

<template>
  <Child v-model="sharedMsg"></Child>

  <p>bericht: {{ sharedMsg }}</p>
</template>

<style scoped></style>
