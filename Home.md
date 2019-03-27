========================================================

# SS6Player For Web

  Copyright(C) Web Technology Corp. All rights reserved.

========================================================

## <a name="about">概要</a>

OPTPiX SpriteStudio 6 で制作したアニメーションデータを ブラウザ 上で再生するためのプログラムです。  
更新内容は [Releases](../releases) を参照してください。
  
## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](compatible_sdk_versions)を参照してください。  

- 対応するSpriteStudio 6 SDKのバージョン  
対応するssbpファイルのフォーマットバージョンは11です。  
OPTPiX SpriteStudio 6 SDK v1.6.xに含まれるSs6Converterで動作確認をしています。  

- 対応するSpriteStudio 6 のバージョン  
OPTPiX SpriteStudio Ver.6.2.1に対応しています。    
  
## （重要）SS6PlayerとSpriteStudio6SDKの互換性について  
SpriteStudio6SDKに付属されているSs6converterで出力するssbpファイルにはフォーマットバージョンが存在します。  
[フォーマットバージョンの一覧はこちら](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
SS6Playerの対応しているフォーマットバージョンを確認し、対応したSs6converterを使用してください。  

## <a name="use">使用手順
### npm インストール
SS6Player のトランスパイルに npm コマンドが必要になります。
npm コマンドは下記よりダウンロードしてください。

[npm ダウンロードページ](https://nodejs.org/ja/download/)

### アニメーションデータの作成方法
アニメーションデータを再生するには sspj ファイルから ssfb ファイルを作成する必要があります。
ssfb ファイルは Ss6Converter から作製します。

Ss6Converter については[こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

### Player の組み込み方法
Player をプログラムへの組み込むサンプルは [Player/sample.js](../blob/master/Player/sample.js) となります。

### サンプル動作確認
Player/sample.js をローカル環境で動作させる方法になります。

1. `npm i` で依存 node モジュールをダウンロードします
2. `npm run build` で ts ファイルをトランスコンパイルし js ファイルを生成します。
3. `npm run view` で http サーバを起動し、ブラウザを起動します。

## <a name="seigen">制限される機能
### 使用可能なアトリビュートについて  
SpriteStudio上で使用できるアトリビュートだけ表示するには、リポジトリに含まれる「plugins」フォルダを「マイドキュメント\SpriteStudio」にコピーしてください。  
プロジェクト設定の互換性設定に以下の項目が増え、アトリビュートを制限する事が出来ます。    
- SS6PlayerForWeb
 
使用できるアトリビュートの詳細は互換性一覧を確認してください。  
[OPTPiX SpriteStudio 互換性の比較表 SS6PlayerForWeb](
https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)  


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
