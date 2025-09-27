<template>
    <view>
        <view>姓名：张三</view>
        <view>{{ 2 + 2 }}</view>
          <view></view>
        <view>{{ a+5 }}</view>
    </view>
</template>


<script setup >


import { ref } from 'vue' // 引入 ref

const a = 6 // 使用 ref 创建响应式数据


</script>