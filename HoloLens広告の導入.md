# 対応端末
Microsoft HoloLens

# 対応OS
Windows10

# 対応Unity
Unity5.6

## プロジェクトへのunitypackageのインポート
1. 配布されたunitypackageを導入するプロジェクトが開いた状態でダブルクリックします。
2. ダイアログが開かれるので、[Import]ボタンを押してください。

## 広告の設置
#### SceneにGameObjectを配置する
1. SceneからMain CameraとDirectional Lightを削除する。
2. 下記のGameObjectを配置する  
   MRDesignLab/HUX/Prefabs/Interface/HoloLens  
   HoloToolKit/Input/Prefabs/InputManager  
   HoloToolKit/SpatialMapping/Prefabs/SpatialMapping  
   AdStirNativePlugin/Prefabs/AdstirMRAdFrame  
3. Scene上で右クリック->UI->EventSystem からEventSystemを配置してください

#### 広告の有効化

AdStirNativePlugin/UnityScript.AdstirMRPluginの下記部分を修正してください

```C#
public override void OnEnable()
{
    base.OnEnable();
    // ShowAd();　// <=コメントアウトを外す
}
```
```C#
private void ShowAd()
{
    // コメントアウトを外し、adstir管理画面に表示されているメディアIDと枠番号を入力してください
    // AdstirMRAdNative ad = new AdstirMRAdNative(メディアID, 枠番号); 
    ad.AdLoadStart();
}

```

### 利用条件
本Pluginでは、MRDesignLab, HoloLens-tool-kitを利用しています。

#### MRDesignLabs_Unity

tag: v0.1.2-Unity-5.6

#### MRDesingLabs gitのcommit番号

commit_no: 49fb1dc5ee20a090158a411d4c3b431c63bc8c48

## ライブラリ詳細
[[APIリファレンス|AdStirAds-API-Reference#HoloLens広告]]をご覧ください。