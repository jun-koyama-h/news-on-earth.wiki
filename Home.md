# コラボレイティブ開発特論グループ１のWikiです。

## GitHub Pagesの設定

* PagesのBuild and DeploymentでSource->GitHub Actionsを選択

* Static HTMLをConfigureしてcommitしました。

## マージしたブランチを消すように変更しました。

* Settings -> Automatically delete head branchesにチェックを入れました。

## Pull Requestをマージした際、ブランチを消すように設定しました。

* Settings -> Branchesからルールを追加

## 振り返り（2023/12/15）

* Keep

* Problem

* Try


## Tips

* ブランチを作成し移動する。

`git switch -c [your branch]`

* git commitする際にissueに紐づける。

`git commit -m 'feat: xxxxxx. #イシュー番号'`

* 消えてもいいから元の状態に戻したい場合

`git reset --hard HEAD^`

* 指定するファイルだけもとに戻したい場合

`git checkout /path/to/file`