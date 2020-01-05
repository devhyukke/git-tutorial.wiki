# GitHub チュートリアル
## Repositories
[[Repositories]]

##  GitBash コマンド
### 初期設定
```
[user]
  name = xxxxxxxx
  email = xxxxxxxx@xxxx
[color]
  ui = auto
```
* `git config --global user.name "xxxxxxxx"`
* `git config --global user.email "xxxxxxxx@xxxx"` 名前とメールアドレスを設定
* `git config --global color.ui auto` コマンド出力を読みやすくする

### 認証設定
* `ssh-keygen -t rsa -C "xxxxxxxx@xxxx"` 公開鍵認証に必要なSSH Keyを作成
    * GitHubにおいて、作成したリポジトリにSSHを利用した公開鍵認証でアクセスする
    * `passphrase`はパスワードのこと
* `cat ~/.ssh/id_rsa.pub` ファイル内容を確認
* `clip < ~/.ssh/id_rsa.pub` Windows ファイル内容をクリップボードにコピー
* `pbcopy < ~/.ssh/id_rsa.pub` Mac ファイル内容をクリップボードにコピー

### リポジトリ操作
* `git clone git@github.com:xxxx/xxxx.git` 作成したリポジトリをローカル環境に複製
    * 複製元はGitHubのWebページ上にある[SSH clone URL]を指定
* `git status` リポジトリの状況を確認
* `git log` ログを出力
* `git add` ステージに追加
* `git commit` ローカルリポジトリにコミット

### Git Flow
* `brew install git-flow` Git Flow インストール
    * コマンドで Git Flow を扱えるようにする