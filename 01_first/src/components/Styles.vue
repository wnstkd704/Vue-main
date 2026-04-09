<template>
    <div>
        <h3>6. 스타일 적용</h3>

        <h4>1) 인라인 스타일</h4>
        <!--<div v-bind:style="{backgroundColor: 'orange', width: '200px', height: '200px'}"></div>-->
        <div v-bind:style="divStyle"
            @mouseover="overEvent"
            @mouseout="outEvent"></div>
    
    </div>
</template>

<script>
    export default {
        name: 'styles',
        data () {
            return {
                divStyle: {
                    backgroundColor: 'orange',
                    width: '200px',
                    height: '200px'
                }
            }
        },
        methods: {
            overEvent() {
                this.divStyle.backgroundColor = 'blue';
            },
            outEvent() {
                this.divStyle.backgroundColor = 'green';
            }
        }
        
    }
</script>

<style scoped>

</style>