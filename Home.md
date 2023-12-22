# コラボレイティブ開発特論グループ１のWikiです。

## GitHub デフォルトブランチ変更のお知らせ

### デフォルトブランチを「development」にしました。

* mainにはdevelopmentブランチからPullRequestを作ってください。  
  
流れはこのようになります。
1. developmentを最新にする。
1. developmentから派生したブランチを作る。
1. 派生したブランチをpushしてdevelopmentに対してPullRequestを作成する。
1. PullRequestをマージする。（小山のCloudflare開発環境にデプロイされる予定です）
1. developmentからmainブランチへPullRequestを作成する。
1. mainブランチへマージする。（嵯峨さんCloudflareにデプロイされます）

* Settings -> Automatically delete head branchesにチェックを入れました。

## ストーリーポイント（Estimate）

* 課題の大きさを表し下記の値を設定します。

|ストーリーポイント|必要な労力|必要な時間|タスクの複雑さ|リスクや不確実性|
|---|---|---|---|---|
|1|わずか|数分|わずか|ない|
|2|わずか|数時間|わずか|ない|
|3|軽い|1日|若干|ない|
|5|適度|数日間|適度|若干|
|8|大きい|1週間|適度|適度|
|13|非常に大きい|1ヶ月間|高い|高い|



## Pull Requestをマージした際、ブランチを消すように設定しました。

* Settings -> Branchesからルールを追加

## 参考URL

* [Google Cloud Translation APIの用語集機能を試してみる](https://tech.aptpod.co.jp/entry/2020/12/18/100000)

* [Get started In this guide, you will get started with Cloudflare Pages, and deploy your first website to the Pages platform.](https://developers.cloudflare.com/pages/get-started/guide/)

## スプリント計画（Sprint 1）

|日付|スプリント|計画|
|---|---|---|
|1/5|スプリント1|開発環境構築とCI/CD構築＋アプリのモック|

### 課題
* フロント
> * モック作成（嵯峨、友廣、川辺）<br>
トップと検索結果表示イメージ検討（ラフ有）<br>
Reactに落とし込むところまで
> * API提供のニュースサイトPickUP（川辺）

* バック
> * frontからserverless Javascriptを呼べるかテストをしたい（小山）<br>
> * Cloudflare　dev準備（小山、（嵯峨））<br>
sprint reviewは商用ブランチで行う
> * dev用のmainブランチを切る（小山、川辺）

## 振り返り（2023/12/22）

* Keep  
（小山）コミュニケーション良好で、プレゼン資料もスムーズに作成できた  
（友廣）  
（川辺）コミュニケーションが非常に円滑で困ったことがあったらすぐに助けてくれるため、不安になることがなかった  
助けを求めやすい環境  
（嵯峨）プレゼン資料作成、スムーズに連携できた。デプロイ部分で貢献できた  

* Problem  
（小山）問題なかった    
（友廣）  
（川辺）タイムマネージメントが難しかった  
プレゼン内容が文語で長くなりやすい  
（嵯峨）アプリ開発に携われなかった。現在できている開発環境やビルドツールが理解できていない  

* Try  
（小山）サーバレスに挑戦する    
（友廣）  
（川辺）ひと段落ついたので、開発作業に本腰を入れる  
シンプルで明確に伝えるスキルを身に着けたい  
まずは、作って（JavaScrip）Add/commit/push/pullの一連の作業を体にしみこませる  
（嵯峨）アプリ開発に貢献する  


## 振り返り（2023/12/15）

* Keep<br>
（小山）コミュニケーション良好、継続していきたい  
（友廣）コミュニケーション良好、自分の担当が少しでも進捗できたこと  
（川辺）チームメンバーに恵まれた、コミュニケーション良好、技術力をつけていけそう  
（嵯峨）各分野でスキルの高いチームメンバーに恵まれた、少しでも技術力をあげたい  

* Problem<br>
（小山）先走り過ぎているのでは？  
（友廣）slack上のコミュニケーション、Gitにナレッジためる  
（川辺）タイムマネジメント必須。技術力のなさを補う  
（嵯峨）小山さんの成果物を動かすまでが精一杯で開発に貢献できていない  

* Try<br>
（小山）よりコミュニケーションを図っていきたい  
（友廣）Reactコードを書き始めたい。  
（川辺）自分のできることは積極的に取り組む、先回ってやっていけるようにしたい、技術力上げたい、ダメそうだったら根を上げます  
（嵯峨）アプリかインフラのどちらかから少しでもcommitしたい  



## Tips

* ブランチを作成し移動する。

`git switch -c [your branch]`

* git commitする際にissueに紐づける。

`git commit -m 'feat: xxxxxx. #イシュー番号'`

* 消えてもいいから元の状態に戻したい場合

`git reset --hard HEAD^`

* 指定するファイルだけもとに戻したい場合

`git checkout /path/to/file`