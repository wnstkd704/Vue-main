<template>
    <li>
        <label>
            <input type="checkbox" :checked="checked"> {{ no }} - {{ name }}
        </label>
    </li>
</template>

<script>
    export default {
        name: 'CheckboxItem',
        //props: ['no', 'name', 'checked'], // props 옵션으로 전달받을 속성을 정의한다.
        
        // 속성을 유효성 검증
        props: {
            no: String,
            name: {
                validator (value) {
                    // name이 문자열이면서 2글자 이상인지 체크
                    return typeof(value) != 'String' ? false : value.length >= 2 ?true : false;
                }
            },
            checked: {
                type: Boolean,
                required: false,
                defalut: false
            }
        },
        created () {
            // props에 등록된 속성을 변경하려고 하면 에러가 발생한다.
            // this.checked = false;
        },
    
    }
</script>

<style lang="scss" scoped>

</style>