<template>
	<!-- 请勿改动组件代码 -->
	<view v-if="openId">
		<plugin-banner :action="nextAction" :adCode="adCode" :mediaCode="mediaCode" :openId="openId" :width="width"
			@change="handleBannerChange" @bannerCallBack="bannerCallBack">
			<ad-custom v-if="unitId" :unit-id="unitId" :data-id="id" @error="bannerError" />
		</plugin-banner>
	</view>
</template>

<script>
	const plugin = requirePlugin("zsPlugin");
	let interstitialAd = null;
	

	/** 请勿改动组件代码，如有疑问联系我方开发人员 */
	export default {
		name: "ZsBannerWrapper",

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
				default: null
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
				id: null
			};
		},

		methods: {
			bannerCallBack(e) {
				let item = e.detail.item;

				if (item.jumpType == 2) {
					const url = encodeURIComponent(item.h5Url);
					uni.navigateTo({
						url: `../plugin_webview/plugin_webview?url=${url}`
					});

				} else if (item.jumpType == 3) {
					uni.openEmbeddedMiniProgram({
						appId: item.appId,
						path: item.appPath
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
						url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`
					});
				}
			},

			bannerError() {
				this.nextAction = "gdtError";
			},

			handleBannerChange(e) {
				const item = e.detail;

				// 获取 unitId
				if (item.status == "UNITId") {
					this.unitId = item.unitId;
				}

				// === 创建插屏广告 ===
				if (item.status == "CREATE") {
					if (wx.createInterstitialAd) {
						interstitialAd = wx.createInterstitialAd({
							adUnitId: item.unitId
						});

						interstitialAd.onLoad(() => {
							this.nextAction = "onLoad";
						});

						interstitialAd
							.show()
							.catch(() => {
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

				// === 插屏广告点击跳转处理 ===
				if (item.status == "INSERTCLICK") {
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

			// === 跳转方法 ===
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
	/* 可扩展样式 */
</style>