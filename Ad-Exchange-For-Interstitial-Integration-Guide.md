## Supported OS　version
- Requires Android 4.1 and higher 
- Requires iOS 6.0 and higher

## How to get Unity Plugin

1. Log in to the dashboard and select `Get SDK/Code` for the target ad space.   
1. Download `adstir SDK (Unity Plugin)` from `Download adstir SDK`.

## Import Unity Plugin

Open the project that you want to include, and double-click the Adstir-VideoAdSDKBundled.unityPackage and import it into the project.

## Import GoogleMobileAdsUnityPlugin

1. Download [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases).
1. Open the project that you want to included and double click the plugin that you download.
1. Since PlayServicesResolver is already package with adstir's UnityPlugin, uncheck the PlayServicesResolver folder on the Import Unity Package screen. 
   * also uncheck GoogleMobileAds.Editor.GoogleMobileAdsDependencies.xml
1. Import all remaining files into the project. 

## Ad Implementation
For implementation details click [here](https://developers.google.com/admob/unity/interstitial).

### Ad Call Example
```cs
using GoogleMobileAds.Api;

InterstitialAd interstitial;

void requestInterstitial() {
  // sales representative will inform the adUnitId.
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
