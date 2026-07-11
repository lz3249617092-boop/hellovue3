<script lang="ts" setup>
//这里的ref是基本类型的响应式数据
import { ref } from 'vue'

defineOptions({
  name: 'Person',
})

const name = ref('lz')
const age = ref(18)
const tel = '123'

function changeName() {
  name.value = 'ls'
}

function changeAge() {
  age.value += 1
}

function showTel() {
  alert(tel)
}
</script>

<template>
  <div class="person">
    <h1>{{name}}</h1>
    <p>年龄：{{age}}</p>
    <button @click="changeName">修改姓名</button>
     <button @click="changeAge">修改年龄</button>
    <button @click="showTel">查看联系方式</button>
  </div>
</template>

<style scoped>
 .person {
  color: red;
  background-color: skyblue;
  padding: 20px;
 }
 button {
  margin: 5px;
 }
</style>
