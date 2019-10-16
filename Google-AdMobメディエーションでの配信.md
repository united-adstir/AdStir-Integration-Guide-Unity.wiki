## 対応OS
- Android 4.1 以降必須 ([対応提携ネットワーク](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%AF%BE%E5%BF%9C%E6%8F%90%E6%90%BANW))
- iOS 8.0以降必須

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携ネットワーク]]をご覧ください。

## Unityプラグインの入手

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。  
1. 「SDKダウンロード」より「adstir SDK (Unityプラグイン)」をダウンロードしてください。

## Unityプラグインのインポート

組み込みたいプロジェクトを開いた状態で、入手したUnityプラグインをダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases/tag/3.17.0)をダウンロードします。
1. 組み込みたいプロジェクトを開いた状態で、ダウンロードしたプラグインをダブルクリックします。
1. PlayServicesResolverは、adstirのUnityPluginにすでに同梱されているため、Import Unity Pakageの画面で、PlayServicesResolverフォルダのチェックマークを外します。
1. 残りの全てのファイルをプロジェクトにインポートします。
1. Assets/Plugins/Android/GoogleMoobileAdsPlugin/AndroidManifest.xml を下記のように変更します。
  * [ADMOB APPLICATION ID]を自分のappidに変更。
1. Assets/GoogleMobileAds/Editor/PlistProsessor.cs を下記のように変更します。
  * appIdを自分のものに変更。

## AdMob 管理画面での配信設定
### Android
[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/AdMob%E5%BA%83%E5%91%8A%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3#admob%E8%A8%AD%E5%AE%9A)を参考に設定してください。

### iOS
[こちら](https://github.com/united-adstir/AdStir-Integration-Guide-iOS/wiki/AdMob%E5%BA%83%E5%91%8A%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3#admob%E8%A8%AD%E5%AE%9A)を参考に設定してください。

## 広告の掲載

[AdMobのスタートガイド](https://developers.google.com/admob/unity/start?hl=ja)に従って、導入してください。


