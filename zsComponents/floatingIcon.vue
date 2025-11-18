<template>
	<view v-if="openId">
		<plugin-floatingicon :action="nextAction" :adCode="adCode" :mediaCode="mediaCode" :openId="openId"
			:topDis="topDis" :leftDis="leftDis" :zindexNum="zindexNum" @change="handleChange"
			@iconCallBack="iconCallBack">
			<view v-if="unitId">
				<ad-custom :unit-id="unitId" @load="adLoad" @error="adError" @close="adClose" />
			</view>
		</plugin-floatingicon>
	</view>
</template>
<script>
	const plugin = requirePlugin("zsPlugin");

	export default {
		props: {
			adCode: String,
			mediaCode: String,
			openId: String,
			topDis: {
				type: String,
				default: "75"
			},
			leftDis: {
				type: String,
				default: "75"
			},
			zindexNum: {
				type: Number,
				default: 1000
			}
		},

		data() {
			return {
				nextAction: null,
				unitId: null
			};
		},

		methods: {
			iconCallBack(e) {
				const item = e.detail.item;

				if (item.jumpType == 2) {
					let url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `/pages/plugin_webview/plugin_webview?url=${url}`,
					});

				} else if (item.jumpType == 3) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath,
					});

				} else if (item.jumpType == 6) {
					const obj = plugin.getUrlInfo(item);
					uni.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData
					});

				} else if (item.jumpType == 9) {
					uni.navigateTo({
						url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`,
					});
				}
			},

			handleChange(e) {
				const item = e.detail;
				console.log('---------', item.unitId);
				if (item.status === "UNITId") {
					this.unitId = item.unitId;
				}
			},

			adError(err) {

				console.log('---------', err);
				this.nextAction = "gdtError";
			},

			adLoad() {
				console.log("悬浮广告加载成功");
			},

			adClose() {
				console.log("悬浮广告关闭");
			}
		}
	};
</script>


<style>
</style>