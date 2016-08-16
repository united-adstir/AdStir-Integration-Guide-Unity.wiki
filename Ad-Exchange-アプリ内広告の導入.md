## 対応OS
- Android 2.3.3 以降必須
- iOS 6.0以降必須  (Amazonモバイル広告は、iOS 7.0以降のみ対応)

## 制限事項

- Unity Cloud Buildでは、Frameworkの追加、ビルド設定の変更ができないため、下記の方法では組み込みが出来ません。  
独自に[https://docs.unity3d.com/ScriptReference/iOS.Xcode.PBXProject.html](Xcode API)を利用してスクリプトを作成いただくか、近日中に提供予定のUnityパッケージをご利用下さい。

## GoogleMobileAdsUnityPluginのインポート
1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases)をダウンロードします。
2. ダウンロードしたプラグインをUnityで開きます。
3. Import Unity Pakageの画面でGoogleMobileAdsの全てのファイルをインポートします。

## プロジェクトへのSDKの追加
## Android
`Assets/Plugins/Android`フォルダに`adstirwebview.jar`を追加します。

### Amazonモバイル広告を利用される場合
`Assets/Plugins/Android`フォルダに`androidwebviewmediation-webview-amazon.jar`, `amazon-ads-5.7.1.1.jar`を追加します。

## iOS
`Assets/Plugins/iOS`フォルダに`GoogleMobileAds.framework`, `AdstirAds.framework`, `libAdMobMediationAdapter-AdstirAds.a`を追加します。

### Amazonモバイル広告を利用される場合
`Assets/Plugins/iOS`フォルダに`AmazonAds.framework`, `libAdstirAdsMediationAdapter-Amazon.a`を追加します。

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/games#unity_plugin_api)を参照してください。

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

## Xcodeでの設定
PlatformをiOSにしてBuildする場合、Xcodeでの設定が追加で必要になります。

## 依存Framework/Libraryの追加

名前|ステータス
----|----
WebKit.framework|Optional

## ビルド設定の変更

1. プロジェクトファイル設定画面を開きます
1. 動画広告を組み込むビルドターゲットを選択します
1. `Build Target“タブを選択します
1. 画面右側の検索窓に`Other Linker Flags`と入力し、検索します
1. `Other Linker Flags`欄に、`-ObjC`と設定します  
AdStirのSDKを呼び出すためにはこの設定が必須となり、設定がされていない場合は、案件切れ扱いとなってしまいます
1. 組み込む対象の全てのビルドターゲットに、同じ設定を行います  
もしくは、この設定はプロジェクト単位で設定することも可能です

### Amazonモバイル広告を利用される場合
**Amazonモバイル広告は、Bitcodeに対応しておりませんので、ご注意下さい。**

