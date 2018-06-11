## Supported OS version

* Android 2.3.3 or higher
* iOS 6.0 or higher

## How to get Unity Plug-In

1. Login to Adstir dashboard and select 「Get SDK/Code」 of the target ad spot . 
1. Download 「adstir SDK (Unity Plug-in)」 from 「Download adstir SDK 」.

## How to import Unity Plug-In

1. Open the project file that you wish to integrate with.
1. Double click on Adstir.unityPackage you’ve got earlier and import it into the project.

## How to import Google Play services

Import by using PlayServicesResolver .

1. File ‑> Platform from BuildSettings ‑>Select Android and click Switch Platform.
1. Assets ‑> Google Play Services ‑> click Resolve Client Jars.

## Setting of Ad

### Implementation sample :

1. Select `Main Camera`, etc from `Hierarchy`,  `Inspector`->`Add Component`->`click Script`.
1. Select `Adstir Plugin` and adding in.
1. Un comment the OnEnable and OnDisable of `Plugins/AdstirPlugin.cs`
1. Replace the `MEDIA-ID` and `SPOT-ID` with the `Media ID` and `Ad spot ID` get from Adstir dashboard.

```cs
public void OnEnable()
{
    this.ShowAd("MEDIA-ID",SPOT-ID,0,0,320,50);
}
	
public void OnDisable()
{
    this.HideAd();
}
```

## Ad Ppsition

The ad position can be custom by using any of the following methods.

1. Custom with Coordinator X, Y 
```cs
ShowAd(string media, int spot, int x, int y, int w, int h)
```

2. Custom with Layout Enumeration type
```cs
ShowAd(string media, int spot, int w, int h, Layout layout)
```

Please use any of the following for Layout Enumeration type :

||VERTICAL|HORIZONTAL|
|:--|:--|:--|
|Top|Top|Center|
|TopLeft|Top|Left|
|TopRight|Top|Right|
|Center|Center|Center|
|CenterLeft|Center|Left|
|CenterRight|Center|Right|
|Bottom|Bottom|Center|
|BottomLeft|Bottom|Left|
|BottomRight|Bottom|Right|

### Supported Banner Sizes

- Banner Ad
  - 320x50
  - 320x100
  - 300x250

### For Unity 5.6

Banner ad is not supported in certain version of Unity 5.6.