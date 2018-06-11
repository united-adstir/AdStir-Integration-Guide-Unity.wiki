Incentivized Video ad Integration

## Supported OS version
- Android 4.1 and later
- iOS 6.1 and later

## How to get Unity Plug-In

1. Login to Adstir dashboard and select 「Get SDK/Code」 of the target ad spot.  
1. Download 「adstir SDK (Unity Plug-in)」 from 「Download adstir SDK 」.

## How to import Unity Plug-In

1. Open the project file that you wish to integrate with
1. Double click on `Adstir-VideoAdSDKBundled.unityPackage` that you’ve got earlier and import  into the project.

## How to import Google Play services

Import by using PlayServicesResolver 

1. `File` ‑> `Platform` from `BuildSettings` ‑> Select `Android` and click `Switch Platform`. 
1. `Assets` ‑> `Google Play Services` ‑> click `Resolve Client Jars`.

## Implementation sample :

Included the sample here , the explanation will assuming  that `PlayButton.cs` is use together with button of uGUI. First of all , need to set a Playback Button. 

1. Set up `PlayButton` to start playing the video.
1. Drag and drop the `PlayButton.cs` placed in Assets on to the button created in the in the 「Hierarchy」 tab.
1. Select the button and click the +button in the 「On Click()」 column   of「Inspector」.
1. Select the 「○」button from the target of the event added and select the PlayButton from 「Scene」tab.
1. Select 「PlayButton」‑> 「Show ()」 from the drop down menu of 「No Function」,.

After this, the setting of playback button is completed.
Then, open the `PlayButton.cs` and setting up the `Media ID` also `Ad spot No`. The video ads will not be show if each of the registered OS is not setting up correctly.

\* `AdstirVideoAds.Init`is a method that will execute only once . Please initialize all the ad  
spot no. that are using in the application if you are going to use multiple `Ad Spot No`.

## Test Play of Video Ad

Please test the Ad delivery upon receive the notification of completed the distribution setting from representative. If there’s no problem with the integration, the video ad will load automatically and there’ll be a button activate once the video ad loaded completely. Please press the button to confirm the video ad is successfully shown.