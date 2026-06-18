<template>
  <span>父组件</span>
  <div :style="{ fontSize: postFontSize + 'em' }">
    <props
      v-for="app in myInput"
      :key="app.id"
      :title="app.name"
      @enlarge-text="postFontSize += 0.1"
    />
  </div>
</template>


<script setup lang="ts"> 
import { ref } from 'vue'
import props from './props.vue'
 
const myInput = ref([
  {id: 1, name: 'Jane'},
  {id: 2, name: 'John'},
  {id: 3, name: 'Jim'},
])

 
const aa = defineProps({
  title: String,
  likes: Number
})

console.log("sqss",aa.likes)
 

const postFontSize = ref(1)
</script>
