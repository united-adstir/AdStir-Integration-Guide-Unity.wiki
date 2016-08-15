## 対応OS

## GoogleMobileAdsUnityPluginのインポート
1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases)をダウンロードします。
2. ダウンロードしたプラグインをUnityで開きます。
3. Import Unity Pakageの画面でGoogleMobileAdsの全てのファイルをインポートします。

## プロジェクトへのSDKの追加
### Android
`Assets/Plugins/Android`フォルダに`adstirwebview.jar`を追加します。
#### Amazonモバイル広告を利用される場合
`Assets/Plugins/Android`フォルダに`androidwebviewmediation-webview-amazon.jar`, `amazon-ads-5.7.1.1.jar`を追加します。

### iOS
GoogleMobileAdsSDKのダウンロード
https://firebase.google.com/docs/admob/ios/download?hl=ja#downloadios

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/games#unity_plugin_api)を参照してください。

### 実装例
以下のスクリプトを`Main Camera`等に

```cs
using UnityEngine;
using System.Collections;

using GoogleMobileAds.Api;

public class Banner : MonoBehaviour {

	// Use this for initialization
	void Start () {
		RequestBanner ();
	}

	// Update is called once per frame
	void Update () {
	
	}

	/*
	 * ここでは、320x50サイズのバナー広告を表示します。
	 * サイズについての詳細は、営業担当者からお知らせ致します。
	 */
	private void RequestBanner()
	{
		#if UNITY_ANDROID
		string adUnitId = "/34264398/united_adstir_sample_android_87407/banner";
		#elif UNITY_IPHONE
		string adUnitId = "/34264398/united_adstir_sample_ios_87406/banner";
		#else
		string adUnitId = "unexpected_platform";
		#endif

		// Create a 320x50 banner at the top of the screen.
		BannerView bannerView = new BannerView(adUnitId, AdSize.Banner, AdPosition.Top);
		// Create an empty ad request.
		AdRequest request = new AdRequest.Builder().Build();
		// Load the banner with the request.
		bannerView.LoadAd(request);
	}
}
```

### 対応している広告サイズ

- バナー広告
  - 320x50
  - 320x100
  - 300x250

## プロジェクトのビルド
### Android

### iOS

