<template>
  <div>
    <h2>Vue.js 기초</h2>

    <p>{{ message }}</p>

    <Directive/>
    <Options/>
  </div>
</template>

<script>
  // 주석을 해제하여 컴포넌트를 정상적으로 불러옵니다.
  //import Directive from './components/Directive1.vue';
  import Options from './components/Options.vue';

  export default {
    name: 'App',
    components: {
      //Directive, // Directive: Directive 와 동일 (ES6 단축 속성명)
      Options    // Options: Options 와 동일
    },
    data() {
      return {
        message: 'Hello World!!'
      }
    }
  }
</script>

<style scoped>
/* 현재 컴포넌트에만 적용될 스타일을 여기에 작성합니다 */
</style>