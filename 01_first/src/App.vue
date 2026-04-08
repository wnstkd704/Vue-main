<template>
  <div>
    <h2>Vue.js 기초</h2>

    <p>{{ message }}</p>

    <Directive2/>

  </div>
</template>

<script>
  //import Directive1 from './components/Directive1.vue';
  import Directive2 from './components/Directive2.vue';
  
  export default {
    name: 'App',
    components: {
      Directive2: Directive
      // 프로퍼티랑 변수명이 같을떄 생략 가능
      // Directive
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