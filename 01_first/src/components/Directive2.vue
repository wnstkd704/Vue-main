<template>
    <div>
        <h3>2. 조건 디렉티브</h3>

        <h4>1) v-show, v-if</h4>

        <label for="price">가격 : </label>
        <input tpye="text" id="price" v-model.number="price">

        <br>

        <span v-if="price < 0" style="color: red; font-size: 0.75em;">가격은 음수로 입력할 수 없습니다.</span>
    
        <h4>2) v-if, v-else-if, v-else</h4>

        <lebel for="score">점수 : </lebel>
        <input tpye="number" id="score" v-model="score">

        <p v-if="score > 0">
            점수에 해당하는 등급은
            <span v-if="score >= 90">A</span>
            <span v-else-if="score >= 80">B</span>
            <span v-else-if="score >= 70">C</span>
            <span v-else-if="score >= 60">D</span>
            <span v-else>F</span>입니다.
        </p>
    </div>
</template>

<script>
    export default {
        name: 'Directive2',
        data() {
            return {
                price: 0
            }
        }
    }
</script>

<style scoped>

</style>