# Repositories

## Description

### 💻 Command
`git clone git@github.com:xxxx/xxxx.git` 作成したリポジトリをローカル環境に複製

* 複製元はGitHubのWebページ上にある[SSH clone URL]を指定
* `git status` リポジトリの状況(現在のブランチや変更内容など)を確認
* `git log` ログを出力

#### a) Branches
`git branch` ブランチを確認

* `git branch -r` リモートブランチを確認 `-r`

##### Checkout
`git checkout [local] [remote]` リモートブランチをローカルにチェックアウト

* `git checkout any_feature origin/any_feature ` 
* `git checkout -b any_feature origin/any_feature` ブランチ作成＆チェックアウトを併せて実行 `-b`

##### Git Flow
コマンドで Git Flow を扱えるようにするため、 homebrew でインストール

1. `sudo chown $USER /usr/local/lib/pkgconfig` 
    * `/usr/local/lib/pkgconfig` でエラーになるため権限を付与
1. `brew install git-flow` Git Flow インストール
1. `cd /git/hello-world/git-tutorial`
1. `git flow init -d` 初期化
1. `git push --all` すべてプッシュ

##### b) Pull
`git pull` リモートブランチからローカルブランチにプル

* `git pull origin [remote]:[local]` 指定したリモートブランチをローカルにプル
* `git pull origin master:master` ローカルブランチ現在地を切り替えずにプル可能
    * `origin` は、デフォルトのリポジトリの場所の別名

#### c) Commits
`git commit -m "Change README."` コメント付きでコミット

* `git commit --amend` コミットを上書き
    * `git commit --amend --no-edit` エディタ立ち上げない
* `git add .` すべてステージに追加
* `git reset .` すべてステージから除去 
    * `git reset --hard HEAD^` コミットを一つ前に取り消し修正無しにする
        * リベース済みのブランチを削除せずに最新化
            ```java
            git fetch
            git reset --hard origin/feature/test
            ```
    * `git reset --soft HEAD^` コミットを一つ前に取り消し修正をステージしたまま
        * `git reset --soft HEAD~{3}` コミットを三つ前に取り消す
* `git cherry-pick [commit id]` 指定したコミットをブランチ現在地に取り込む
    * `git cherry-pick 1c748c18c6f9251dfab092d094fab6ea43b7deb4` ユニークなコミットIDを指定
* `git revert [commit id]` 指定したコミットを差し戻しする
    * `git revert [commit id] --no-edit` エディタ Vim を開かずにコミットメッセージを編集しない

##### d) Push
`git push` リモートブランチにローカルブランチをプッシュ

* オプションなしの場合、カレントブランチと push.default 設定によって挙動が決まる
* `git push [remote repository] [local branch]:[remote branch]` リモートリポジトリのブランチにローカルブランチをプッシュ
* `git push [remote repository] [branch]` リモートとローカルの対象のブランチ名が同じ場合は省略可能
* `git push origin [branch]` 対象のブランチをプッシュする
    * `git push origin HEAD` ブランチ名を省略可能
    * `git push --force origin feature/test` 強制プッシュ
        * `--force` の代わりに `-f` でも可

##### e) Fetch
`git fetch` リモートリポジトリの最新履歴をローカルリポジトリに取得

* `git fetch origin` デフォルトのリポジトリにあるブランチすべてを取得
* `git fetch --prune` リモートに存在しなくなったブランチすべてローカルから削除
* `git fetch --prune-tags` リモートに存在しなくなったタグすべてローカルから削除

##### f) Rebase
`git rebase [branch]` ブランチ現在地を対象ブランチにリベースする

* `git rebase develop`
    * `git rebase --onto [dest] [src] [target]` 対象を派生元から派生先へそのまま移動
    * `git rebase --onto release/1.3.0 develop feature/any_feature` GitFlow を跨いでリベースする場合は特に意識する

#### Releases

##### a) Tags
`git tag` タグを一覧表示

* `git show [name]` タグの情報を表示
* `git tag [name]` タグを作成
    * 現在のブランチの最新に対してタグ付け
    * `git tag -a [name] -m 'any comments'` コメント付きでタグを作成
* `git tag -d [name]` タグを削除

### 📝 Local Rules
ブランチ作成の目安として命名規則

|prefix|意図|
|----|----|
|`add_`|ファイル追加や新規実装など|
|`bugfix_`|バグ対応|
|`change_`|仕様変更など|
|`refactor_`|リファクタリング|
|`remove_`|ファイル削除や実装削減など|
|`disable_`|コメントアウトなど無効

## Reference
* [git-flow chartsheet](http://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)
* [Git GUI クライアントについて](https://qiita.com/makua/items/99da59d3ef174787dc9a)
    * [Sourcetree - ATLASSIAN](https://ja.atlassian.com/software/sourcetree)
    * [Fork](https://git-fork.com)
* [自分用メモ](https://qiita.com/Naoki206/items/e5520453f92dcd4274f1)
* https://qiita.com/yaotti/items/b64ab993c78a47941869