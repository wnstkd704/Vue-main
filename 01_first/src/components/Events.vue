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
            }
        }
    }
</script>

<style scoped>

</style>