<template>
	<view v-if="openId">
		<plugin-fullscreen :action="nextAction" :adCode="adCode" :mediaCode="mediaCode" :openId="openId"
			@change="handleChange" @load="openFull" @fullScreenCallBack="fullScreenCallBack">
			<ad-custom v-if="unitId" ad-intervals="30" style="height: 100vh;" :unit-id="unitId" @load="adLoad"
				@error="adError" @close="adClose" />
		</plugin-fullscreen>
	</view>
</template>

<script>
	const plugin = requirePlugin("zsPlugin");

	export default {
		props: {
			adCode: String,
			mediaCode: String,
			openId: String
		},

		data() {
			return {
				nextAction: null,
				unitId: null
			};
		},

		methods: {
			// 全屏广告回调
			fullScreenCallBack(e) {
				const item = e.detail.item;

				if (item.jumpType == 2) {
					const url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `/pages/plugin_webview/plugin_webview?url=${url}`
					});
				} else if (item.jumpType == 3) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath
					});
				} else if (item.jumpType == 6) {
					let obj = plugin.getUrlInfo(item);
					uni.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData
					});
				}
			},

			handleChange(e) {
				console.log('handleChange-？？？');
				const item = e.detail;
				if (item.status === "UNITId") {
					this.unitId = item.unitId;
				}
			},

			adError() {
				console.log('？？？');
				this.nextAction = "gdtError";
			},

			openFull() {
				console.log("全屏广告打开");
			},

			adLoad() {
				console.log("ad load")
			},
			adClose() {
				console.log("ad close")
			}
		}
	};
</script>


<style>
</style>