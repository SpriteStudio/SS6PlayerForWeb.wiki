========================================================

# SS6Player For Web

  Copyright(C) Web Technology Corp. All rights reserved.

========================================================

## <a name="about">概要</a>

OPTPiX SpriteStudio 6 で制作したアニメーションデータを Web ブラウザ上で再生するためのプログラム集です。

下記の構成となっています。

- [ssfblib](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ssfblib)
    - アニメーションデータファイル ssfb をパースするライブラリです。
- [ss6player-pixi](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ss6player-pixi)
    - [pixi.js](https://www.pixijs.com/) 上でアニメーションを再生するプレイヤーライブラリです。
- [ss6player-rpgmakermz](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/develop/packages/ss6player-rpgmakermz)
    - [RPGツクールMZ](https://tkool.jp/mz/) 上でアニメーションを再生するプラグインです。
- [ssfb-cli](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ssfb-cli)
    - アニメーションデータファイル ssfb のアニメ名一覧を表示する CLI コマンドです。
- [ssfbviewer](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/master/packages/ssfbviewer)
    - アニメーションデータファイル ssfb のデータをブラウザ上で表示するデバッグツールです。


## <a name="demo">デモ</a>

再生で利用しているアニメーションのオリジナルデータは[こちら](https://www.webtech.co.jp/help/ja/spritestudio/download/sample/#basic_anime)からダウンロードできます。

### ss6player-pixi
ss6player-pixi を利用したサンプルアニメーションは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/Player/index.html)です。  

### ss6player-rpgmakermz
ss6player-rpgmakermz を利用したサンプルアニメーションは[こちら](https://spritestudio.github.io/SS6PlayerForWeb/mz/SampleProject/index.html) です。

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

### node, npm インストール
SS6Player For Web のトランスパイルに node と npm コマンドが必要になります。
node, npm コマンドは下記よりダウンロードしてください。

[npm ダウンロードページ](https://nodejs.org/ja/download/)

### アニメーションデータの作成方法
SpriteStudio 6 のプロジェクトファイル  sspj からアニメーションデータファイル ssfb ファイルをコンバートします。
コンバートには Ss6Converter を利用します。

Ss6Converter は SpriteStudio6-SDK に同封するツールです。利用方法に関しては[こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

### 全体ビルド
SS6PlayerForWeb/ ディレクトリ上で下記コマンドを実行してください

```
npm i
npm run bootstrap
npm run build
```

## <a name="use">使用手順</a>
### ss6player-pixi
#### 組み込み方法
Player をプログラムへの組み込むサンプルは [Player/sample.js](../blob/master/packages/ss6player-pixi/Player/sample.js) となります。

#### サンプル動作確認
SS6PlayerForWeb/ ディレクトリ上、あるいは SS6PlayerForWeb/packages/ss6player-pixi ディレクトリ上で下記コマンドを実行してください。

```
npm run view
```

ローカル環境で http サーバを起動し、ブラウザ上で Player/sample.js の動作を確認できます。

### ss6player-rpgmakermz

詳細は ss6player-rpgmakermz の [README.md](https://github.com/SpriteStudio/SS6PlayerForWeb/tree/develop/packages/ss6player-rpgmakermz) を参照してください。

#### 組み込み方法
Player をプログラムへの組み込むサンプルは [SampleProject](../blob/master/packages/ss6player-rpgmakermz/SampleProject/) となります。

#### サンプル動作確認
SS6PlayerForWeb/ ディレクトリ上で下記コマンドを実行してください。

```
npm run mzview
```

あるいは SS6PlayerForWeb/packages/ss6player-rpgmakermz ディレクトリ上で下記コマンドを実行してください。

```
npm run view
```

ローカル環境で http サーバを起動し、ブラウザ上で SampleProject の動作を確認できます。

### ssfb-cli
#### インストール
SS6PlayerForWeb/packages/ssfb-cli 上で下記コマンドを実行し `ssfb-cli` コマンドをインストールします。

```
npm i -g
```

#### 使い方
引数に ssfb ファイルを渡すと、 ssfb ファイルのアニメーション一覧を表示します。

```
ssfb-cli ./SS6PlayerForWeb/TestData/MeshBone/Knight.ssbp.ssfb
Knight_arrow: Arrow_Attack
Knight_arrow: Setup
Knight_bomb: Balloon
Knight_bomb: Bomb_Attack
Knight_bomb: Dribble
Knight_bomb: Setup
Knight_lance: Lance_Attack
Knight_lance: Setup
```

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

### <a href="https://github.com/SpriteStudio/SS6PlayerForWeb/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS6PlayerForWeb/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForWeb/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForWeb/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS6PlayerForWeb/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS6PlayerForWeb]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

========================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。
