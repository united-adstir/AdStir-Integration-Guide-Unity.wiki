This page explains how to integrate Interstitial ads in Unity.

## Supported OS version
- Android 4.1 or higher
- iOS 6.1 or higher

## How to get Unity Plug-In

1. Login to Adstir dashboard and select 「Get SDK/Code」 of the target ad spot .
1. Download 「Video SDK (Unity Plugin)」 from 「Download adstir SDK 」.

## How to import Unity Plug-In

1. Open the project file that you wish to integrate with.
1. Double click on Adstir.unityPackage you’ve got earlier and import it into the project.

## How to import Google Play services

Import by using PlayServicesResolver.

1. File ‑> Platform from BuildSettings ‑>Select Android and click Switch Platform.
1. Assets ‑> Google Play Services ‑> click Resolve Client Jars.

## Setting of Ad

### Implementation sample :

Here, we will explain on the premise that the included sample, `PlayButtonInterstitial.cs`, is used together with the uGUI button. First, set the playback button.

1. Set up button (`PlayButton`) to start playing the video.
1. Drag and drop the `PlayButtonInterstitial.cs` placed in Assets on to the button created in the in the 「Hierarchy」 tab.
1. Select the button and click the +button in the "On Click()" column   of "Inspector".
1. Select the "○" button from the target of the event added and select the PlayButton from "Scene" tab.
1. From the "No Function" drop-down menu, select "PlayButton -> Show ()".

This completes the setting of the playback button. Next, open `PlayButtonInterstitial.cs` and set the media ID and ad space id. Video ads will not be displayed unless it is set correctly for each OS that registered here.


## Ad Delivery Test

After receiving a notification from the salesperson that delivery settings are completed,could check if the ads are properly displayed. If there is no problem with the implementation, the video will be loaded automatically, and when the loading is completed the button becomes active. Please push the button and confirm that the ads is displayed.