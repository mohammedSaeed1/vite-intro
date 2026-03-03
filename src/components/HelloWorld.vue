<template>
  <div>
  
    <h1 v-on:click="increaseCount">Increase One : {{ count }} </h1>

  </div>
</template>

<script scope>
import { ref } from 'vue';

       
       const count = ref(0);
       function increaseCount(){
        count++;
       }


</script>

<style scoped>

</style>