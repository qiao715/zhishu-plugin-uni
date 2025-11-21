<template>
	<view v-if="openId">
		<plugin-insertscreen id="insertScreen" :adCode="adCode" :mediaCode="mediaCode" :openId="openId"
			:action="nextAction" @change="handleChange" @load="insertScreenLoad"
			@insertScreenCallBack="insertScreenCallBack" />
	</view>
</template>

<script>
	const plugin = requirePlugin("zsPlugin");
	let interstitialAd = null;

	export default {
		name: "InsertScreenAd",

		props: {
			adCode: String,
			mediaCode: String,
			openId: String,
		},

		data() {
			return {
				nextAction: null,
				unitId: null,
			};
		},

		methods: {
			/** 插屏广告回调 */
			insertScreenCallBack(e) {
				let {
					item,
					params
				} = e.detail;
				const insertScreen = this.$refs.insertScreen;

				if (item.isShowModal) {
					uni.showModal({
						title: item.alertText || "提示",
						content: item.alertContent || "",
						showCancel: item.alertCancel || false,
						confirmText: item.alertConfirmButtonContent || "确认",
						success: (res) => {
							if (res.confirm) {
								plugin.clickGlobaldataRecord(params);
								insertScreen?.alertCallBack();
								this.jumpTo(item, params);
							}
						},
						fail: () => {
							plugin.exposureFail(params, 3);
						},
					});
				} else {
					this.jumpTo(item, params);
				}
			},

			/** 跳转逻辑 */
			jumpTo(item, params) {
				switch (item.jumpType) {
					case 1:
						uni.navigateTo({
							url: `/plugin_webview/plugin_webview?url=${encodeURIComponent(item.h5Url)}`,
						});
						break;

					case 2:
						uni.openEmbeddedMiniProgram({
							appId: item.appId,
							path: item.appPath,
							fail: () => plugin.exposureFail(params, 2),
						});
						break;

					case 3:
						const obj = plugin.getUrlInfo(item);
						uni.navigateToMiniProgram({
							appId: obj.appId,
							path: obj.pages,
							extraData: obj.miniProData,
							fail: () => plugin.exposureFail(params, 1),
						});
						break;

					case 9:
						uni.navigateTo({
							url: `plugin-private://${item.pluginAppId}/pages/adPage/adPage?jumpPagePicture=${item.jumpPagePicture}`,
						});
						break;
				}
			},

			/** 插播广告触发 */
			handleChange(e) {
				const item = e.detail;

				if (item.status === "CREATE") {
					this.createWXInterstitial(item.unitId);
				}
			},

			/** 创建微信原生插屏广告 */
			createWXInterstitial(unitId) {
				if (!wx.createInterstitialAd) {
					this.nextAction = "noCreateInterstitialAd";
					return;
				}

				interstitialAd = wx.createInterstitialAd({
					adUnitId: unitId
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
			},

			closeInsertScreen() {
				this.nextAction = "onClose";
				if (interstitialAd) {
					interstitialAd.destroy();
					interstitialAd = null;
				}
			},
			insertScreenLoad(e) {
				this.triggerEvent('load', e.detail);
			}
		},

		beforeUnmount() {
			if (interstitialAd) {
				interstitialAd.destroy();
				interstitialAd = null;
			}
		},
	};
</script>