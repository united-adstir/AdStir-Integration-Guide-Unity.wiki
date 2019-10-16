## 対応OS
- Android 4.4 以降必須
- iOS 8.0以降必須

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携ネットワーク]]をご覧ください。

## Unityプラグインの入手

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。  
1. 「SDKダウンロード」より「adstir SDK (Unityプラグイン)」をダウンロードしてください。

## Unityプラグインのインポート

組み込みたいプロジェクトを開いた状態で、入手した`Adstir-VideoAdSDKBundled.unityPackage`をダブルクリックし、プロジェクトにインポートします。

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
