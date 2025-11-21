<template>
	<view class="content">
		<zs-banner :adCode="'AD202511060001'" :mediaCode="'M202502190001'" :openId="'123456'" :width="750">
		</zs-banner>
		<zs-video :adCode="'AD202411180001'" :mediaCode="'M202502190001'" :openId="'123456'">
		</zs-video>
		<zs-full-screen :adCode="'AD202504100001'" :mediaCode="'M202502190001'" :openId="'123456'">
		</zs-full-screen>
		<zs-floating-icon :adCode="'AD202410100004'" :mediaCode="'M202502190001'" :openId="'123456'">
		</zs-floating-icon>

		<plugin-Listad :adCode="'AD202506300001'" :mediaCode="'M202502190001'" @listCallBack="listCallBack"
			:openId="'123456'">
		</plugin-Listad>
		<!-- 		<zs-incentive-video ref="incentiveVideo" :adCode="'AD202410100005'" :mediaCode="'M202502190001'"
			:openId="'123456'">
		</zs-incentive-video> -->
		<button style="margin-top: 10rpx;" @click="insertScreenFlag=true" type="primary">开启插屏广告</button>
		<button style="margin-top: 10rpx;" @click="fullscreen=true" type="primary">开启全屏广告</button>
		<button style="margin-top: 10rpx;" @click="incentiveVideo=true" type="primary">开启激励视频</button>

	</view>

</template>

<script>
	// import zsBanner from "../../zsComponents/banner.vue"
	// import zsVideo from "../../zsComponents/video.vue"
	// import zsInsertScreen from "../../zsComponents/insertScreen.vue"
	// import zsFullscreen from "../../zsComponents/fullScreen.vue"
	// import zsIncentiveVideo from "../../zsComponents/incentiveVideo.vue"
	// import zsFloatingIcon from "../../zsComponents/floatingIcon.vue"
	import zsBanner from "@/zsComponents/banner.vue";
	import zsVideo from "@/zsComponents/video.vue";
	import zsFullScreen from "@/zsComponents/fullScreen.vue";
	import zsFloatingIcon from "@/zsComponents/floatingIcon.vue";
	import zsIncentiveVideo from "@/zsComponents/incentiveVideo.vue";

	const plugin = requirePlugin("zsPlugin");

	export default {

		components: {
			// zsBanner,
			// zsVideo,
			// zsInsertScreen,
			// zsFullscreen,
			// zsIncentiveVideo,
			// zsFloatingIcon
			zsBanner,
			zsVideo,
			zsFullScreen,
			zsFloatingIcon,
			zsIncentiveVideo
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