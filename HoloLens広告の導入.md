# 対応端末
Microsoft HoloLens

# 対応OS
Windows10

# 対応UnityのVersion
Unity5.6

## プロジェクトへのunitypackageのインポート
1. 配布されたunitypackageを導入するプロジェクトが開いた状態でダブルクリックします。
2. ダイアログが開かれるので、[Import]ボタンを押してください。

## 広告の設置
以下のどちらかの方法で広告を設置してください。
#### SceneにGameObjectを配置する

#### 広告の有効化
```C#
    public class AdstirMRPlugin : AdstirMRPluginBase
    {
        private bool initializeCanvasFlg = false;

        public override void OnEnable()
        {
            base.OnEnable();
            // ShowAd();　// <=コメントアウトを外す
        }

        private void ShowAd()
        {
            AdstirMRAdNative ad = new AdstirMRAdNative(メディアID, 枠番号); // <= adstir管理画面に表示されている番号を入力してください
            ad.AdLoadStart();
        }
```

### 利用条件
本Pluginでは、MRDesignLab, HoloLens-tool-kitを利用しています。
各Assetのgitのcommit番号は49fb1dc5ee20a090158a411d4c3b431c63bc8c48です

## ライブラリ詳細
[[APIリファレンス|AdStirAds-API-Reference#HoloLens広告]]をご覧ください。