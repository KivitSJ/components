<template>
  <div>
    <input type="text" v-model="message" placeholder="Toch maar iets typen" />
  </div>
</template>

<script setup>
const message = defineModel()
</script>
