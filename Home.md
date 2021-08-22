Welcome to the laravel-practice wiki!

## 開発ルール

- コード修正時はdevelop（及びmaster）ブランチで修正しないこと
  - developから新しくブランチを切って修正すること
  - ブランチ名は #\[issue番号\]_\[修正概要\] とすること
    - ex) #1\_create_web_app_base
    - 修正概要が1単語で表現出来ない時はアンダーバー_で単語同士を繋ぐ（スネークケース） 。
- （推奨）コミットは搭載機能毎、細かい単位で行うこと
- コミットメッセージは頭に#issue番号を入れること
  - ex) #1\_backendディレクトリにWebアプリの基本骨格を作成しました。
- 修正が済んだらdevelopブランチに取り込むためにプルリクエスト（以下、プルリク）をする
  - タイトル欄はブランチ名でOK（なんの修正したか、issue番号と一緒にわかるようになってればいい）
  - Projectsは適切なものを指定
  - (推奨)Assigneesは自分のアカウントを指定
  - (推奨)ReviewersはRV者のアカウントを指定
  - (推奨)Lavelsはプルリク内容にあった内容を指定
  - (推奨)Pipelineが全て通過していることを確認(失敗してたら通過するようにソースコード修正)
  - 他の開発メンバーにRVしてもらって全員からOKもらう
- プルリクが承認されたらdevelopにマージ（masterにはマージしないこと）
- (推奨)プルリク前にはテストコードやフォーマットチェックを実施。問題があれば修正してそれ用のコミットをする（）

## 便利なVSCodeプラグイン

- PHP Debug
- PHP Intelephense
- Docker
- Git History
- GitLens - Git supercharged
- GitHub Pull Requests and Issues
- indent-rainbow
- Prettier - Code format

## デプロイ先
developにマージされた内容は以下のサイトで確認可能予定

https://git.heroku.com/peaceful-plateau-46355.git

MySQLとRedisのアドオンが必要.無料プランがあるがクレカ情報が必要。
- https://elements.heroku.com/addons/cleardb
- https://elements.heroku.com/addons/heroku-redis