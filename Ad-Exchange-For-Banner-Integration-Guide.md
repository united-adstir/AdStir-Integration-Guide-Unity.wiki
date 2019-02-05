## Supported OS　version
- Requires Android 2.3.3 and higher
- Requires iOS 6.0 and higher

## How to get Unity Plugin

1. Log in to the dashboard and select `Get SDK/Code` for the target ad space.  
1. Download `adstir SDK (Unity Plugin)` from `Download adstir SDK`.

## Import Unity Plugin

Open the project that you want to include, and double-click the Adstir.unityPackage and import it into the project.


## Import GoogleMobileAdsUnityPlugin

1. Download [GoogleMobileAdsUnityPlugin](https://github.com/googleads/googleads-mobile-unity/releases).
1. Open the project that you want to included and double click the plugin that you download.
1. Since PlayServicesResolver is already package with adstir's UnityPlugin, uncheck the PlayServicesResolver folder on the Import Unity Package screen. 
   * also uncheck GoogleMobileAds.Editor.GoogleMobileAdsDependencies.xml
1. Import all remaining files into the project. 

## Import Google Play services

We will use the PlayServicesResolver to do the import.

1. From File -> BuildSettings select Platform->Android and click Switch Platform
1. Click Assets -> Google Play Services -> Resolve Client Jars

## Ad Implementation
For implementation details click [here](https://developers.google.com/admob/unity/banner).

### Implementation Example
1. Select Main Camera etc from Hierarchy and click Inspector -> Add Component -> New Script.
1. Enter Banner for Name.
1. Click Create and Add.
1. Change the added script to the following script.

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
	 * Will display 320x50 ad here
	 * Details about size will be notified from sales representatives.
	 */
	private void RequestBanner()
	{
		#if UNITY_ANDROID
		string adUnitId = "INSERT_ANDROID_BANNER_AD_UNIT_ID_HERE";
		#elif UNITY_IPHONE
		string adUnitId = "INSERT_IOS_BANNER_AD_UNIT_ID_HERE";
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

### Supported Ad Sizes
- For Banner
  - 320x50
  - 320x100
  - 300x250
