<template>

    <view>
        <view>
            <swiper indicator-dots indicator-color="blue" indicator-active-color="#ffffff" autoplay circular>
                <swiper-item>11111</swiper-item>
                <swiper-item>22222</swiper-item>
                <swiper-item>33333</swiper-item>
                <swiper-item>44444</swiper-item>

            </swiper>
        </view>


        <view>
            <image src="../../static/logo.png" mode="scaleToFill" class="pic1" />
            <image src="../../static/logo.png" mode="scaleToFill" class="pic1" />
            <image src="../../static/logo.png" mode="scaleToFill" class="pic1" />
        </view>

    </view>
</template>


<script>

export default {
    data() {
        return {

        }
    }
}

</script>

<style lang="scss">
swiper {
    width: 100vw;
    height: 200;
    border: 1px solid green;

    swiper-item {
        width: 100%;
        height: 100%;
        background: pink;

    }

    swiper-item:nth-child(2n) {
        background: orange;

    }
}

.pic1{
    width: 150px;
    height: 150px;
}
</style>
