> [!IMPORTANT]
> 後継の **SpriteStudio Player for Web** へ移行してください。
>
> <https://github.com/cri-middleware/SSPlayerForWeb>
>
> 移行先のパッケージは次のとおりです。
>
> - `ss6player-pixi` → [`@spritestudio/ssplayer-pixi`](https://www.npmjs.com/package/@spritestudio/ssplayer-pixi)
> - `ss6player-lib` → [`@spritestudio/ssplayer-core`](https://www.npmjs.com/package/@spritestudio/ssplayer-core)
> - `ss6player-rpgmakermz` → `ssplayer-rmmz`（[RPG ツクール MZ で使う](https://cri-middleware.github.io/SSPlayerForWeb/ja/usage/rmmz)）
>
> 移行の手順は [SS6Player からの移行](https://cri-middleware.github.io/SSPlayerForWeb/ja/migration_from_ss6) を参照してください。
>
> プラットフォームごとの Player とツールは [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/ja/) を参照してください。

========================================================

# SS6Player For Web

Copyright © CRI Middleware Co., Ltd.

========================================================

## <a name="about">概要</a>

[OPTPiX SpriteStudio 7.0](https://www.webtech.co.jp/help/ja/spritestudio7/download/) と [OPTPiX SpriteStudio 6](https://www.webtech.co.jp/help/ja/spritestudio/download/) で制作したアニメーションデータを Web ブラウザ上で再生するためのプログラム集です。

下記の構成となっています。

- [ss6player-pixi](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-pixi)
    - [pixi.js](https://www.pixijs.com/) v8 上でアニメーションを再生するプレイヤーライブラリです。
- [ss6player-rpgmakermz](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-rpgmakermz)
    - [RPGツクールMZ](https://tkool.jp/mz/) 上でアニメーションを再生するプラグインです。
- [ss6player-viewer](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-viewer)
    - ss6player-pixi へアニメーションの再生確認用の機能と [sspkg](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/sspkg) の再生機能を追加したプレイヤーライブラリです。
- [ss6player-pixi6](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-pixi6)
    - [pixi.js](https://www.pixijs.com/) v6 上でアニメーションを再生するプレイヤーライブラリです。
- [ss6player-lib](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-lib)
    - アニメーションデータファイル ssfb を player 向けのデータへ変換するライブラリです。
- [ssfblib](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ssfblib)
    - アニメーションデータファイル ssfb をパースするライブラリです。

## <a name="demo">デモ</a>

再生で利用しているアニメーションのオリジナルデータは[こちら](https://www.webtech.co.jp/help/ja/spritestudio/download/sample/#basic_anime)からダウンロードできます。

### ss6player-pixi
ss6player-pixi を利用したサンプルアニメーションは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/Player/index.html)です。  

ss6player-pixi を利用した UI サンプルは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/ui-examples/index.html)です。

### ss6player-rpgmakermz
ss6player-rpgmakermz を利用したサンプルアニメーションは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/mz/SampleProject/index.html) です。

### ss6player-viewer
ss6player-viewer を利用したサンプルアニメーションは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/ViewerPlayer/index.html)です。

## <a name="status">対応状況</a>

- [更新履歴](../releases)
- [対応機能一覧 - SS6PlayerForWeb](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/) 最新版で対応している機能の一覧です。
- [対応予定](../projects/2) 次のリリースに反映予定の機能追加、改善、不具合修正です。
- [未定の課題](../projects/1) 対応時期が未定の課題です。
- [既知の不具合](../issues?labels=bug&page=1&state=open) 現在報告されている不具合です。
- マスク機能について：PIXI.js の仕様と SpriteStudio のマスクパーツの動作仕様の違いから対応の目処が立たず保留になっています。申し訳ありません。独自に対応させる場合は、feature/mask ブランチを参考にしてください。

## <a name="compatibility">SpriteStudioとの互換性

本プレイヤーが対応するSDK/SpriteStudio のバージョンについては[対応バージョン一覧](compatible_versions)を参照してください。  

## <a name="prepare">準備</a>
ビルド環境と再生するアニメーションデータの用意します。
ビルドには node と npm が必要になります。

### ソースコードの取得

zip アーカイブをダウンロードするか [Git](https://git-scm.com/) でリポジトリをクローンしてください。

```bash
git clone https://github.com/SpriteStudio/SS6PlayerForWeb.git
```

### node, npm インストール
SS6Player For Web のトランスパイルに node と npm コマンドが必要になります。
node, npm コマンドは下記よりダウンロードしてください。

[npm ダウンロードページ](https://nodejs.org/ja/download/)

### 全体ビルド
SS6PlayerForWeb/ ディレクトリ上で下記コマンドを実行してください

```
npm i
npm run build
```

### アニメーションデータの作成方法
SpriteStudio 6 のプロジェクトファイル  sspj からアニメーションデータファイル ssfb ファイルをコンバートします。
コンバートには Ss6Converter を利用します。

Ss6Converter は SpriteStudio6-SDK に同封するツールです。利用方法に関しては[こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)


## <a name="use">使用手順</a>
### ss6player-pixi
ss6player-pixi の[使い方](../blob/master/packages/ss6player-pixi#%E4%BD%BF%E3%81%84%E6%96%B9) を参照してください。

### ss6player-rpgmakermz

ss6player-rpgmakermz の[使い方](../blob/master/packages/ss6player-rpgmakermz#%E4%BD%BF%E3%81%84%E6%96%B9) を参照してください。

### ss6player-viewer

ss6player-viewer の[使い方](../blob/master/packages/ss6player-viewer#%E4%BD%BF%E3%81%84%E6%96%B9) を参照してください。

## <a name="seigen">制限される機能
 
#### 使用できるアトリビュート、拡張機能、ブレンド方法等の詳細は互換性一覧を確認してください。  
[OPTPiX SpriteStudio 互換性の比較表 SS6PlayerForWeb](
https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)  

#### SpriteStudio で利用できる機能を上記の設定に制限し、準拠させることができます。

1. SpriteStudio を終了した状態で、[プレイヤー設定ファイル](https://github.com/SpriteStudio/SS6PlayerForWeb/blob/master/plugins/player_settings/SS6PlayerForWeb.ss-playersettings)を`マイドキュメント\SpriteStudio\plugins\player_settings\` フォルダ内にコピーします。(macOS では、`マイドキュメント`は`書類`になります)
1. SpriteStudio を起動し、プロジェクト設定→互換性設定→再生対象のプラットフォームにて、`SS6PlayerForWeb vX.X.X` を選択します。

設定の手順については[こちら](https://www.webtech.co.jp/help/ja/spritestudio/guide/tips/add_compatible/#add_compatible)も参考にしてください。(Unity の記載をWeb に読み替えてください)

## <a name="download">ダウンロード
[各バージョンのダウンロードはこちら](../releases)  

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。  

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。
