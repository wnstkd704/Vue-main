<template>
    <div>
        <h3>4. 옵션 객체</h3>

        <h4>1) 개산된 속성</h4>

        <label for="number">숫자 : </label>
        <input tpye="number" id="number" v-model="number">

        <p>
            입력한 수의 제곱: <span v-text="sqrt"></span>
            <br>
            입력한 수의 제곱: <span v-text="sqrt"></span>
        </p>
    </div>
</template>

<script>
    export default {
        name: 'Options',
        data() {
            return {
                number: 0
            }
        },
        computed: {
            sqrt() {
                return this.number * this.number; 
            }
        },
    }
</script>

<style scoped>

</style>