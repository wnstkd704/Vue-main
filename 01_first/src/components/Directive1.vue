<template>
    <div>
        <!-- <h3>{{ title }}</h3> -->
        <!-- <h3 v-text="title"></h3> -->
        <h3 v-html="title"></h3>
        <img width="300px" v-bind:src="imgPath">

        <form>
            <label for="userName">이름 : </label>
            <input type="text" name="userName" id="userName" v-model="name">

            <br><br>

            <label for="userAge">나이 : </label>
            <input type="text" name="userAge" id="userAge">
        </form>
    </div>
</template>

<script>
    export default {
        name: 'Directive1',
        data() {
            return {
                title: '<i>1. 기본 디렉티브</i>',
                imgPath: 'https://static.wikia.nocookie.net/pokemon/images/b/b3/%EA%BE%B8%EC%99%81%EC%8A%A4_%EA%B3%B5%EC%8B%9D_%EC%9D%BC%EB%9F%AC%EC%8A%A4%ED%8A%B8.png/revision/latest?cb=20230113172511&path-prefix=ko',
                name: '홍길동'
            }
        }
    }
</script>

<style scoped>

</style>