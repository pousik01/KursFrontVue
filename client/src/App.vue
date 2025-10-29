<template>
  <div class="ww">
    <ul>
      <li v-for="author in authors" :key="author.id">
        name: {{author.name}} id:{{ author.id }}
      </li>
    </ul>
  </div>
  
</template>

<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
const authors = ref({})
onMounted(async()=>{
  const response = await axios.get('http://127.0.0.1:8000/gg/author/')
  authors.value = response.data
  console.log(response.data)
})
const articles = ref({})
onMounted(async()=>{
  const response = await axios.get('http://127.0.0.1:8000/gg/article/')
  response.value = response.data
  console.log(response.data)
})
const Tags = ref({})
onMounted(async()=>{
  const response = await axios.get('http://127.0.0.1:8000/gg/article/')
  response.value = response.data
  console.log(response.data)
})
const Categories = ref({})
onMounted(async()=>{
  const response = await axios.get('http://127.0.0.1:8000/gg/article/')
  response.value = response.data
  console.log(response.data)
})

</script>