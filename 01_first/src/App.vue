<template>
  <div>
    <h2>Vue.js 기초</h2>

    <p>{{ message }}</p>

    <Directive/>

  </div>
</template>

<script>
  import Directive from './components/Directive1.vue';
  
  export default {
    name: 'App',
    components: {
      //Directive: Directive
      // 프로퍼티랑 변수명이 같을떄 생략 가능
      Directive
    },
    data() {

      return {
        message: 'Hello World!!'
      }
    }
  }
</script>

<style scoped>

</style>