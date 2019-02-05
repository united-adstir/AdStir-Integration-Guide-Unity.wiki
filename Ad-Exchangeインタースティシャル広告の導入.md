## 対応OS
- Android 4.4 以降必須
- iOS 8.0以降必須

## Unityプラグインの入手

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。  
1. 「SDKダウンロード」より「adstir SDK (Unityプラグイン)」をダウンロードしてください。

## Unityプラグインのインポート

組み込みたいプロジェクトを開いた状態で、入手した`Adstir-VideoAdSDKBundled.unityPackage`をダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases)をダウンロードします。
1. 組み込みたいプロジェクトを開いた状態で、ダウンロードしたプラグインをダブルクリックします。
1. PlayServicesResolverは、adstirのUnityPluginにすでに同梱されているため、Import Unity Pakageの画面で、PlayServicesResolverフォルダのチェックマークを外します。
   * GoogleMobileAds.Editor.GoogleMobileAdsDependencies.xmlも外します。
1. 残りの全てのファイルをプロジェクトにインポートします。

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/admob/unity/interstitial)を参照してください。

### 広告呼び出し例
```cs
using GoogleMobileAds.Api;

InterstitialAd interstitial;

void requestInterstitial() {
  // adUnitIdは営業担当者からお知らせいたします。
　　　　#if UNITY_ANDROID
　　　　　　　　string adUnitId = "INSERT_ANDROID_INTERSTITIAL_AD_UNIT_ID_HERE";
　　　　#elif UNITY_IPHONE
　　　　　　　　string adUnitId = "INSERT_IOS_INTERSTITIAL_AD_UNIT_ID_HERE";
　　　　#else
　　　　　　　　string adUnitId = "unexpected_platform";
　　　　#endif

　　　　interstitial = new InterstitialAd(adUnitId);
　　　　AdRequest request = new AdRequest.Builder().Build();
　　　　interstitial.OnAdLoaded += HandledOnAdLoaded;
　　　　interstitial.LoadAd(request);
}

public void HandledOnAdLoaded(object sender, System.EventArgs args) {
　　　　interstitial.Show ();
}
```
