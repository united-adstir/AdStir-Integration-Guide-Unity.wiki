## 対応OS
- Android 4.1 以降必須
- iOS 8.0以降必須

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携ネットワーク]]をご覧ください。

## Unityプラグインの入手

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。  
1. 「SDKダウンロード」より「adstir SDK (Unityプラグイン)」をダウンロードしてください。

## Unityプラグインのインポート

組み込みたいプロジェクトを開いた状態で、入手した`Adstir-VideoAdSDKBundled.unityPackage`をダブルクリックし、プロジェクトにインポートします。

## GoogleMobileAdsUnityPluginのインポート

1. [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases/tag/3.17.0)をダウンロードします（最新版には不具合がありますので、リンク先のバージョンをご利用ください）。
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
実装方法の詳細については[こちら](https://developers.google.com/admob/unity/rewarded-video)を参照してください。

### 広告呼び出し例
```cs
...
using GoogleMobileAds.Api;
...
public class GoogleMobileAdsDemoScript : MonoBehaviour
{
    private RewardBasedVideoAd rewardBasedVideo;
    …

    public void Start()
    {
        // Get singleton reward based video ad reference.
        this.rewardBasedVideo = RewardBasedVideoAd.Instance;

        // Called when an ad request has successfully loaded.
        rewardBasedVideo.OnAdLoaded += HandleRewardBasedVideoLoaded;
        // Called when an ad request failed to load.
        rewardBasedVideo.OnAdFailedToLoad += HandleRewardBasedVideoFailedToLoad;
        // Called when an ad is shown.
        rewardBasedVideo.OnAdOpening += HandleRewardBasedVideoOpened;
        // Called when the ad starts to play.
        rewardBasedVideo.OnAdStarted += HandleRewardBasedVideoStarted;
        // Called when the user should be rewarded for watching a video.
        rewardBasedVideo.OnAdRewarded += HandleRewardBasedVideoRewarded;
        // Called when the ad is closed.
        rewardBasedVideo.OnAdClosed += HandleRewardBasedVideoClosed;
        // Called when the ad click caused the user to leave the application.
        rewardBasedVideo.OnAdLeavingApplication += HandleRewardBasedVideoLeftApplication;

        this.RequestRewardBasedVideo();
    }

    private void RequestRewardBasedVideo()
    {
        // adUnitIdは営業担当者からお知らせいたします。
        #if UNITY_ANDROID
            string adUnitId = "INSERT_ANDROID_REWARDED_VIDEO_AD_UNIT_ID_HERE";
        #elif UNITY_IPHONE
            string adUnitId = "INSERT_IOS_REWARDED_VIDEO_AD_UNIT_ID_HERE";
        #else
            string adUnitId = "unexpected_platform";
        #endif

        // Create an empty ad request.
        AdRequest request = new AdRequest.Builder().Build();
        // Load the rewarded video ad with the request.
        this.rewardBasedVideo.LoadAd(request, adUnitId);
    }

    public void HandleRewardBasedVideoLoaded(object sender, EventArgs args)
    {
        MonoBehaviour.print("HandleRewardBasedVideoLoaded event received");
    }

    public void HandleRewardBasedVideoFailedToLoad(object sender, AdFailedToLoadEventArgs args)
    {
        MonoBehaviour.print(
            "HandleRewardBasedVideoFailedToLoad event received with message: "
                             + args.Message);
    }

    public void HandleRewardBasedVideoOpened(object sender, EventArgs args)
    {
        MonoBehaviour.print("HandleRewardBasedVideoOpened event received");
    }

    public void HandleRewardBasedVideoStarted(object sender, EventArgs args)
    {
        MonoBehaviour.print("HandleRewardBasedVideoStarted event received");
    }

    public void HandleRewardBasedVideoClosed(object sender, EventArgs args)
    {
        MonoBehaviour.print("HandleRewardBasedVideoClosed event received");
    }

    public void HandleRewardBasedVideoRewarded(object sender, Reward args)
    {
        string type = args.Type;
        double amount = args.Amount;
        MonoBehaviour.print(
            "HandleRewardBasedVideoRewarded event received for "
                        + amount.ToString() + " " + type);
    }

    public void HandleRewardBasedVideoLeftApplication(object sender, EventArgs args)
    {
        MonoBehaviour.print("HandleRewardBasedVideoLeftApplication event received");
    }
}
```
