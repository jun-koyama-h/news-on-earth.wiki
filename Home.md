# コラボレイティブ開発特論グループ１のWikiです。

## GitHub Pagesの設定

* PagesのBuild and DeploymentでSource->GitHub Actionsを選択

* Static HTMLをConfigureしてcommitしました。

## マージしたブランチを消すように変更しました。

* Settings -> Automatically delete head branchesにチェックを入れました。

## Pull Requestをマージした際、ブランチを消すように設定しました。

* Settings -> Branchesからルールを追加

## 振り返り（2023/12/15）

* Keep<br>
（小山）コミュニケーション良好、継続していきたい
（友廣）コミュニケーション良好、自分の担当が少しでも進捗できたこと
（川辺）チームメンバーに恵まれた、コミュニケーション良好、技術力をつけていけそう

* Problem
（小山）先走り過ぎているのでは？
（友廣）slack上のコミュニケーション、Gitにナレッジためる
（川辺）タイムマネジメント必須。技術力のなさを補う

* Try
（小山さん）
よりコミュニケーションを図っていきたい
（友廣さん）
Reactコードを書き始めたい。
（川辺）自分のできることは積極的に取り組む
割きまわってやっていけるようにしたい
技術力上げたい
ダメそうだったら根を上げます


## Tips

* ブランチを作成し移動する。

`git switch -c [your branch]`

* git commitする際にissueに紐づける。

`git commit -m 'feat: xxxxxx. #イシュー番号'`

* 消えてもいいから元の状態に戻したい場合

`git reset --hard HEAD^`

* 指定するファイルだけもとに戻したい場合

`git checkout /path/to/file`