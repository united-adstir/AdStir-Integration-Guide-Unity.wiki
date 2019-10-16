## 対応OS
- Android 4.4以降必須
- iOS 8.0以降必須

## Unityプラグインの入手

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。  
1. 「SDKダウンロード」より「adstir SDK (Unityプラグイン)」をダウンロードしてください。

## Unityプラグインのインポート

組み込みたいプロジェクトを開いた状態で、入手した`Adstir.unityPackage`をダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases/tag/3.17.0)をダウンロードします。
1. 組み込みたいプロジェクトを開いた状態で、ダウンロードしたプラグインをダブルクリックします。
1. PlayServicesResolverは、adstirのUnityPluginにすでに同梱されているため、Import Unity Pakageの画面で、PlayServicesResolverフォルダのチェックマークを外します。
1. 残りの全てのファイルをプロジェクトにインポートします。
1. Assets/Plugins/Android/GoogleMoobileAdsPlugin/AndroidManifest.xml を下記のように変更します。
   * com.google.android.gms.ads.APPLICATION_IDのmeta-dataを削除し、下記を追加します。

     ```xml
     <meta-data android:name="com.google.android.gms.ads.AD_MANAGER_APP" android:value="true"/>
     ```
1. Assets/GoogleMobileAds/Editor/PlistProsessor.cs を下記のように変更します。
   * plist.root.SetStringをコメントアウトして、下記を追加

      ```
        plist.root.SetBoolean("GADIsAdManagerApp", true);
      ```
	  
## Google Play servicesのインポート

PlayServicesResolverを使用して、インポートを行います。

1. File -> BuildSettingsからPlatform->Androidを選択してSwitch Platformをクリックしてください。
1. Assets -> Google Play Services -> Resolve Client Jarsをクリックしてください。

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/admob/unity/banner)を参照してください。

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
