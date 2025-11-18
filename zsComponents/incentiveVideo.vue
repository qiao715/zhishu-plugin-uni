<template>
	<view v-if="openId">
		<plugin-incentivevideo :action="nextAction" :adCode="adCode" :mediaCode="mediaCode" :openId="openId"
			@change="handleChange" @videoCallBack="videoCallBack" @isChenkFinish="isChenkFinish" />
	</view>
</template>


<script>
	const plugin = requirePlugin("zsPlugin");


	let rewardedVideoAd = null;

	export default {
		props: {
			adCode: String,
			mediaCode: String,
			openId: String
		},

		data() {
			return {
				nextAction: null,
			};
		},

		methods: {
			videoCallBack(e) {
				const item = e.detail.item;
				if ([4, 5, 6].includes(item.jumpType)) {
					uni.setStorageSync("advertVisitStorageSync", item);
				}

				if (item.jumpType == 1 || item.jumpType == 5) {
					const url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `/pages/plugin_webview/plugin_webview?url=${url}`,
					});
				} else if (item.jumpType == 2 || item.jumpType == 6) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath,
					});
				} else if (item.jumpType == 3 || item.jumpType == 4) {
					let obj = plugin.getUrlInfo(item);
					uni.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData,
					});
				} else if (item.jumpType == 9) {
					uni.navigateTo({
						url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`,
					});
				}
			},

			isChenkFinish(e) {
				const item = e.detail.item;

				uni.showModal({
					title: item.isFinish ? "完成" : "未完成",
					content: item.advertAdType == 1 ? "广点通激励视频" : "自有激励视频",
					showCancel: false
				});
			},

			handleChange(e) {
				const item = e.detail;
				if (item.status === "CREATE") {
					if (uni.createRewardedVideoAd) {
						rewardedVideoAd = uni.createRewardedVideoAd({
							adUnitId: item.unitId,
							multiton: true,
						});

						rewardedVideoAd.load(() => {
							this.nextAction = "onLoad";
						});

						rewardedVideoAd.onLoad(() => {
							this.nextAction = "onLoad";
						});

						rewardedVideoAd.onError(() => {
							this.nextAction = "onError";
						});

						rewardedVideoAd.onClose((res) => {
							if (res && res.isEnded) {
								this.nextAction = "completed";
							} else {
								this.nextAction = "unfinished";
							}
						});
					}
				}
				if (item.status === "LOAD") {
					rewardedVideoAd
						.show()
						.catch(() => {
							rewardedVideoAd
								.load()
								.then(() => rewardedVideoAd.show())
								.catch(() => {
									this.nextAction = "showError";
								});
						});
				}
			},
		}
	};
</script>


<style>
</style>