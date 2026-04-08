<template>
    <div>
        <!-- <h3>{{ title }}</h3> -->
        <!-- <h3 v-text="title"></h3> -->
        <h3 v-html="title"></h3>
        <!-- <img width="300px" v-bind:src="imgPath"> -->
        <img width="300px" :src="imgPath">

        <form onsubmit="return false;">
            <label for="userName">이름 : </label>
            <!-- <input type="text" name="userName" id="userName" :value="name"> -->
            <!-- <input type="text" name="userName" id="userName" v-model="name"> -->
            <!-- <input type="text" name="userName" id="userName" v-model.lazy="name"> -->
            <!-- <input type="text" name="userName" id="userName" v-model.trim="name"> -->
            <input type="text" name="userName" id="userName" v-model.lazy.trim="name">

            <br>

            <label for="userAge">나이 : </label>
            <!-- <input type="number" name="userAge" id="userAge" v-model.lazy.trim="age"> -->
            <input type="text" name="userAge" id="userAge" v-model.lazy.trim.number="age">

            <br>

            <label><input type="radio" name="gender" value="M" v-model="gender">남자</label>
            <label><input type="radio" name="gender" value="F" v-model="gender">여자</label>

            <br>

            <label><input type="checkbox" name="hobby" value="음악" v-model="hobbies">음악</label>
            <label><input type="checkbox" name="hobby" value="운동" v-model="hobbies">운동</label>
            <label><input type="checkbox" name="hobby" value="독서" v-model="hobbies">독서</label>
            <label><input type="checkbox" name="hobby" value="영화" v-model="hobbies">영화</label>

            <br>

            <label>
                <!-- <input type="checkbox" name="agree" v-model="agree"> 위 내용에 동의합니다. -->
                <input type="checkbox" name="agree" v-model="agree" true-value="Y" false-value="N"> 위 내용에 동의합니다.
            </label>

            <br>

            <select name="country" v-model="country">
                <option value="">국가를 선택해 주세요.</option>
                <option value="한국">한국</option>
                <option value="미국">미국</option>
                <option value="중국">중국</option>
                <option value="일본">일본</option>
                <option value="프랑스">프랑스</option>
            </select>
        </form>
    </div>
</template>

<script>
    export default {
        name: 'Directive1',
        data() {
            return {
                title: '<i>1. 기본 디렉티브</i>',
                imgPath: 'https://search.pstatic.net/common/?src=http%3A%2F%2Fblogfiles.naver.net%2FMjAyMzExMjBfMTk1%2FMDAxNzAwNDEwNzE3Mjk0.8pxK2T4Eetdy-WxE1ClkqMzXe8mDxdvZeiwsu9Tsh1kg.otVeVP0PzV6erLp6vtirM0xF9vCExOZwopVsD1BEzbMg.JPEG.johnny_hs%2FIMG_0354.JPG&type=sc960_832',
                name: '홍길동',
                age: 34,
                gender: 'F',
                hobbies: ['음악'],
                // agree: false,
                agree: 'N',
                country: ''
            }
        }
    }
</script>

<style scoped>

</style>