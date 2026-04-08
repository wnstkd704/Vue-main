<template>
    <div>
        <h3>5. 이벤트 처리</h3>

        <h4>1) 이벤트 처리 방법</h4>

        <label for="price">금액 : </label>
        <input type="text" id="price" v-model.number="price">

        <br><br>

        <!-- 
        인라인 방식 
        <button v-on:click="balance += parseInt(price)">입금</button>
        <button v-on:click="balance -= parseInt(price)">출금</button>
        -->

        <!-- 이벤트 핸들러 방식 -->
        <button @click="deposit">입금</button>
        <button @click="withdraw">출금</button>

        <p>
            잔액은 <span v-text="balance"></span>만원 입니다.
        </p>

        <h4>2) 기본 이벤트</h4>

        <!--
        <a @contextmenu="(event) => event.preventDefault()" href="https://www.naver.com">네이버로</a>
        -->
        <a @contextmenu.prevent @click="confirmNaver" href="https://www.naver.com">네이버로</a>
    
        <h4>3) 이벤트 전파</h4>
        
        <div id="outer" @click="outerClick">
            <div id="inner" @click.stop="innerClick"></div>
        </div>
    
    
    
    
        <br><br><br><br><br><br><br><br><br><br><br><br><br><br>
    
    </div>
</template>

<script>
    export default {
        name: 'Events',
        data() {
            return {
                price: 0,
                balance: 0
            }
        },
        methods: {
            deposit() {
                const price = parseInt(this.price);

                if (isNaN(price)) {
                    alert('값을 올바르게 입력해 주세요.');
                } else if (price <= 0) {
                    alert('0보다 큰 값을 입금해 주세요.');
                } else {
                    this.balance += price;
                }
            },
            withdraw() {
                const price = parseInt(this.price);

                if (isNaN(price)) {
                    alert('값을 올바르게 입력해 주세요.');
                } else if (price <= 0) {
                    alert('0보다 큰 값을 입금해 주세요.');
                } else if (price > this.balance) {
                    alert('잔액보다 많은 금액은 출금할 수 없습니다.');
                } else {
                    this.balance -= price;
                }
            },
            confirmNaver(event) {
                if (!confirm('정말로 이동하시겠습니까?')) {
                    event.preventDefalt();
                }
            },
            outerClick(event) {
                alert('outerClick() 호출');
                console.log(event.target);
                // 1: 이벤트 포착 단계
                // 2: 이벤트 발생 단뎨
                // 3: 버블링 단계
                console.log(event.eventPhase);
            },
            innerClick(event) {
                alert('innerClick() 호출');
                console.log(event.target);
                // 상위 요소로 이벤트 전차를 막는메소드이다.
                //event.stopPropagation();
            }
        }
    }
</script>

<style scoped>
    #outer {
        width: 200px;
        height: 200px;
        border: 1px solid;
        padding: 10px;
    }

    #inner {
        width: 100px;
        height: 100px;
        border: 1px solid;
        padding: 10px;
        background-color: yellow;

    }

</style>