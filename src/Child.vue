<template>
  <div>
    <p>{{ message }}</p>
    <input type="text" v-model="message" placeholder="Toch maar iets typen" />
    <button @click="updateEvent">Update!</button>
  </div>
</template>

<script setup>
const emit = defineEmits(['update'])
defineProps({
  message: String,
})
const updateEvent = () => {
  emit('update', message)
}
let message = 'hello'
</script>
