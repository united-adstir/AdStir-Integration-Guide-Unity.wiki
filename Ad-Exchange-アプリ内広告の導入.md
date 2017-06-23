## 対応OS
- Android 2.3.3 以降必須
- iOS 6.0以降必須  (Amazonモバイル広告は、iOS 7.0以降のみ対応)

## Unityプラグインのインポート

Unityプラグインは、営業担当者にUnityを利用している旨をお申し付けいただき、入手してください。

組み込みたいプロジェクトを開いた状態で、入手した`AdstirForDFP.unityPackage`（AmazonMobileAdを利用される場合は`AdstirForDFP-AmazonPlugin.unityPackage`）をダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases)をダウンロードします。
1. ダウンロードしたプラグインをUnityで開きます。
1. Import Unity Pakageの画面でGoogleMobileAdsの全てのファイルをインポートします。

## Google Play servicesのインポート

PlayServicesResolverを使用して、インポートを行います。

1. File -> BuildSettingsからPlatform->Androidを選択してSwitch Platformをクリックしてください。
1. Assets -> Google Play Services -> Resolve Client Jarsをクリックしてください。

## AndroidManifestの記載
### Plugins/Android/AndroidManifest.xmlがない場合
`Adstir-AndroidManifest-Full.xml`を`AndroidManifest.xml`にリネームしてください。

### Plugins/Android/AndroidManifest.xmlがある場合
`Adstir-AndroidManifest-Merge.xml`を`AndroidManifest.xml`にマージしてください。

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/games?hl=ja#unity_plugin_api)を参照してください。

### 実装例
1. `Hierarchy`から`Main Camera`等を選択し`Inspector->Add Component->New Script`をクリックします。
1. `Name`に`Banner`と入力します。
1. `Create and Add`をクリックします。
1. 追加したスクリプトを以下のスクリプトに変更してください。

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
		string adUnitId = "/34264398/united_adstir_sample_android_87407";
		#elif UNITY_IPHONE
		string adUnitId = "/34264398/united_adstir_sample_ios_87406";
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
