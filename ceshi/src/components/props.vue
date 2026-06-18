<template>
  <div class="blog-post">
    <span>子组件</span>
    <h4>{{ title }}</h4>
    <button @click="$emit('enlarge-text')">Enlarge text</button>
  </div>
</template>


<script setup lang="ts">
import { watchEffect } from 'vue'

const {title} = defineProps<{
  title: string
}>()

watchEffect(() => {
  // 在 3.5 之前只运行一次
  // 在 3.5+ 中在 "foo" prop 变化时重新执行
  console.log("watch:",title)
})

const user = useComposable(() => title)

defineEmits(['enlarge-text'])
</script>