<template>
 <h1>Home</h1>
 <div>
  <input type="text" v-model="search" placeholder="Search">
  <ul v-for="name in matchName" :key="name">
    {{ name }}
  </ul>
  <button @click="handleClick">stopWach</button>
 </div>
</template>

<script>
import {computed,ref, watch, watchEffect} from 'vue'

export default {
setup(){
  const search = ref('')
  const names = ref(['sixmund','asumta','john','agnes','clara','cyprian','felister','emanuel','moses'])

  const matchName = computed(() =>{
    return names.value.filter((name) => name.includes(search.value))
  })

  const stopWach = watch(search,()=>{
    console.log('watch function is ran')
  })

  const stopWatchEffect = watchEffect(() => {
    console.log('watchEffect function is ran', search.value)
  })

  const handleClick = () => {
    stopWach()
    stopWatchEffect()
  }
  return {names,search,matchName,handleClick}
}
}
</script>

