<template>
	<view class="content">
		<!-- Banner -->
		<zsBanner adCode='AD202511060001' mediaCode="M202410100001" width="750" :openId="openid" />
		<!-- 视频广告 -->
		<zsVideo adCode="AD202411180001" mediaCode="M202410100001" width="750" :openId="openid" />
		<!-- 插屏广告 -->
		<zs-insertscreen v-if="insertScreenFlag" ref="insertScreen" adCode="AD202511060002" mediaCode="M202410100001"
			:openId="openid" />
		<!-- 列表广告 -->
		<plugin-Listad adCode="AD202506300001" mediaCode="M202410100001" :openId="openid"
			@listCallBack="listCallBack" />

		<!-- 全屏广告 -->
		<zs-Fullscreen v-if="fullscreen" adCode="AD202504100001" mediaCode="M202410100001" :openId="openid" />
		<!-- 激励视频 -->
		<zs-IncentiveVideo v-if="incentiveVideo" adCode="AD202504100001" mediaCode="M202410100001" :openId="openid" />
		<!-- 悬浮广告 -->
		<zs-FloatingIcon adCode="AD202410100004" mediaCode="M202410100001" :openId="openid" />
		<!--  -->
		<button style="margin-top: 10rpx;" @click="insertScreenFlag=true" type="primary">开启插屏广告</button>
		<button style="margin-top: 10rpx;" @click="fullscreen=true" type="primary">开启全屏广告</button>
		<button style="margin-top: 10rpx;" @click="incentiveVideo=true" type="primary">开启激励视频</button>

	</view>

</template>

<script>
	import zsBanner from "../../zsComponents/banner.vue"
	import zsVideo from "../../zsComponents/video.vue"
	import zsInsertScreen from "../../zsComponents/insertScreen.vue"
	import zsFullscreen from "../../zsComponents/fullScreen.vue"
	import zsIncentiveVideo from "../../zsComponents/incentiveVideo.vue"
	import zsFloatingIcon from "../../zsComponents/floatingIcon.vue"
	const plugin = requirePlugin("zsPlugin");

	export default {

		components: {
			zsBanner,
			zsVideo,
			zsInsertScreen,
			zsFullscreen,
			zsIncentiveVideo,
			zsFloatingIcon
		},
		data() {
			return {
				openid: "1234",
				insertScreenFlag: false,
				fullscreen: false,
				incentiveVideo: false
			}
		},
		onLoad() {

		},
		onShow() {},
		methods: {
			listCallBack(e) {
				let item = e.detail.item
				if (item.jumpType == 2) {
					let url = encodeURIComponent(item.h5Url)
					wx.navigateTo({ //需创建一个webview页面，供h5页面跳转，页面名称可自定义，但需与此处跳转匹配。
						url: '../plugin_webview/plugin_webview?url=' + url,
					})
				} else if (item.jumpType == 3) {
					wx.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath
					})
				} else if (item.jumpType == 6) {
					let obj = plugin.getUrlInfo(item)
					wx.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData
					})
				}
			}
		}
	}
</script>

<style>
	.page {}
</style>