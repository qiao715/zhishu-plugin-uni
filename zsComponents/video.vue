<template>
	<!-- 请勿改动组件代码 -->
	<view v-if="openId">
		<plugin-video :adCode="adCode" :mediaCode="mediaCode" :openId="openId" :width="width" :action="nextAction"
			@change="handleChange" @videoCallBack="videoCallBack">
			<ad-custom v-if="unitId" :unit-id="unitId" @load="adLoad" @error="adError" @close="adClose" />
		</plugin-video>
	</view>
</template>

<script>
	const plugin = requirePlugin("zsPlugin");
	let interstitialAd = null;

	/** 请勿改动组件代码，如有疑问联系我方开发人员 */
	export default {
		name: "ZsVideoWrapper",
		props: {
			adCode: {
				type: String,
				default: null
			},
			mediaCode: {
				type: String,
				default: null
			},
			openId: {
				type: String,
				default: 888
			},
			width: {
				type: String,
				default: null
			}
		},

		data() {
			return {
				nextAction: null,
				unitId: null,
			};
		},

		methods: {
			videoCallBack(e) {
				const item = e.detail.item;

				// 记录
				if ([4, 5, 6].includes(item.jumpType)) {
					uni.setStorageSync("advertVisitStorageSync", item);
				}

				// === 跳转规则 ===
				if (item.jumpType == 1 || item.jumpType == 5) {
					const url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `../plugin_webview/plugin_webview?url=${url}`
					});

				} else if (item.jumpType == 2 || item.jumpType == 6) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath
					});

				} else if (item.jumpType == 3 || item.jumpType == 4) {
					const obj = plugin.getUrlInfo(item);
					uni.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData
					});

				} else if (item.jumpType == 9) {
					uni.navigateTo({
						url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`
					});
				}
			},

			handleChange(e) {
				const item = e.detail;
				if (item.status === "UNITId") {
					this.unitId = item.unitId;
				}
				if (item.status === "CREATE") {
					if (wx.createInterstitialAd) {
						interstitialAd = wx.createInterstitialAd({
							adUnitId: item.unitId
						});

						interstitialAd.onLoad(() => {
							this.nextAction = "onLoad";
						});

						interstitialAd.show().catch(() => {
							this.nextAction = "onShow";
						});

						interstitialAd.onError(() => {
							this.nextAction = "onError";
						});

						interstitialAd.onClose(() => {
							this.nextAction = "onClose";
						});
					} else {
						this.nextAction = "noCreateInterstitialAd";
					}
				}

				if (item.status === "INSERTCLICK") {
					let {
						item,
						params
					} = e.detail;

					if (item.isShowModal) {
						uni.showModal({
							title: item.alertText || "支付完成",
							content: item.alertContent || "",
							showCancel: item.alertCancel || false,
							confirmText: item.alertConfirmButtonContent || "确认",
							success: (res) => {
								if (res.confirm) {
									plugin.clickGlobaldataRecord(params);
									this.jumpTo(item, params);
								}
							},
							fail() {
								plugin.exposureFail(params, 3);
							}
						});
					} else {
						this.jumpTo(item, params);
					}
				}
			},
			adError() {
				this.nextAction = "gdtError";
			},

			adLoad() {
				this.nextAction = "gdtLoad";
			},

			adClose() {
				this.nextAction = "gdtClose";
			},

			jumpTo(item, params) {
				if (item.jumpType == 1) {
					const url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `../plugin_webview/plugin_webview?url=${url}`
					});

				} else if (item.jumpType == 2) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath,
						fail() {
							plugin.exposureFail(params, 2);
						}
					});

				} else if (item.jumpType == 3) {
					const obj = plugin.getUrlInfo(item);
					uni.navigateToMiniProgram({
						appId: obj.appId,
						path: obj.pages,
						extraData: obj.miniProData,
						fail() {
							plugin.exposureFail(params, 1);
						}
					});

				} else if (item.jumpType == 9) {
					uni.navigateTo({
						url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`
					});
				}
			}
		}
	};
</script>

<style scoped>
</style>