<template>

	<!-- <view class="box" hover-class="boxHover">view布局标签</view> -->

	<view>
			<scroll-view scroll-x class="scrollview">
		<view class="box">scroll子元素</view>
		<view class="box">scroll子元素</view>
		<view class="box">scroll子元素</view>
		<view class="box">scroll子元素</view>
		<view class="box">scroll子元素</view>
		<view class="box">scroll子元素</view>
	</scroll-view>

	<view>
		<navigator
			url="/pages/demo1/demo1"
			hover-class="navigator-hover"
		>
				跳转到demo1
		</navigator>
	
	
	</view>

		<view>
		<navigator
			url="/pages/demo2/demo2"
			hover-class="navigator-hover"
		>
				跳转到demo2
		</navigator>
	
	
	</view>
	</view>


</template>

<script lang="ts" setup>

</script>

<style lang="scss">


.boxHover{
	background: orange;
}

.scrollview{

	width: 80%;
	height: 220px;
	border: 1px solid red;
	white-space:nowrap;
	.box{
		width: 100px;
		height: 100px;
		background: green;
		display: inline-block;
	}
}


</style>
