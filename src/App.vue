<script setup>
import {ref, computed} from 'vue'

function update_sky_color(){
  let input_number = input_string.value;

  if (input_number > 0 && input_number < 8) {
    return "black"
  } 
  else if (input_number > 18 && input_number < 21) {
    return "orange"
  } 
  else {
    return "blue"
  }
}

let input_string = ref('0')
let time = ref(0)
let sky_color = computed(update_sky_color)

</script>

<template>
  <input v-model="input_string" type='number'>enter time in military time(0-24)</input>
  <p>input_box_text: {{ input_string }}</p>
  <p>time: {{ time }}</p>
  <p>sky color: {{ sky_color }}</p>

  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
</template>

<style scoped></style>
