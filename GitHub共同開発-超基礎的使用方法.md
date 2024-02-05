**Last Update：2023/06/07, Masato Inoue**
# 目次
[**導入**](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E5%B0%8E%E5%85%A5-1)
1. [はじめに](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#1-%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)
1. [repository (リポジトリ) とは](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#2-repository%E3%81%A8%E3%81%AF)
1. [branch (ブランチ) とは](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#3-branch%E3%81%A8%E3%81%AF)  

[**実践**](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E5%AE%9F%E8%B7%B5)  

4. [repositoryに公開鍵を登録](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#4-repository%E3%81%AB%E5%85%AC%E9%96%8B%E9%8D%B5%E3%82%92%E7%99%BB%E9%8C%B2)
1. [repositoryをローカル環境に**clone (クローン)**](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#5-repository%E3%82%92%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E3%81%ABclone)
1. [ローカルbranchの確認](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#6-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABbranch%E3%81%AE%E7%A2%BA%E8%AA%8D)
1. [ローカルbranchの切り替え](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#7-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABbranch%E3%81%AE%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88)
1. [新規branchの作成](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#8-%E6%96%B0%E8%A6%8Fbranch%E3%81%AE%E4%BD%9C%E6%88%90)
1. [ローカルbranch変更点のpush (プッシュ)](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#9-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABbranch%E5%A4%89%E6%9B%B4%E7%82%B9%E3%81%AEpush)
1. [リモートbranch変更点のpull (プル)](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#10-%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88branch%E5%A4%89%E6%9B%B4%E7%82%B9%E3%81%AEpull)
1. [最新のリモートrepositoryを読み込み](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#11-%E6%9C%80%E6%96%B0%E3%81%AE%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88repository%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)
1. [自身の変更を削除してpull](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#12-%E8%87%AA%E8%BA%AB%E3%81%AE%E5%A4%89%E6%9B%B4%E7%82%B9%E3%82%92%E5%89%8A%E9%99%A4%E3%81%97%E3%81%A6pull)  
1. [commitの削除](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#13-commit%E3%81%AE%E5%89%8A%E9%99%A4)
1. ~~リモート・ローカルbranchの変更点のマージ~~　必要であれば追記
***
# 導入
***
# 1. はじめに
GitHubは様々な用途で使用されていますが，本来の役目としては「**作成したコードの公開・エンジニアの共同開発**」です．
個人のアカウントで作成したコードを公開し，世界中のエンジニアへ提供することができます．また，作成したコードに対して世界中のエンジニアに意見を求めることに使用されることもあります．
個人でなくとも，企業がサービスの一環でアプリケーション使用のためのコードをGitHubを介して公開していることも少なくありません．おそらくみなさんは研究活動において公開されているコードを使用させてもらうタイミングもあるかと思います．

今回皆さんが行うのはエンジニアの共同開発の体験のようなものです．複数の人が一つのプロジェクト内においてコードを共同で開発し，一つのプログラムとして完成を目指します．
このwikiでは，cansatの強度開発を行うにあたって必要となるコマンドと使用方法を最低限のレベルで説明します．是非使い方を覚えて，スムーズなcansatの開発を行っていきましょう！！

# 2. repositoryとは
repositoryとは，以下のようなひとまとまりとして使用されます．
* **プロジェクトの共同開発プラットフォーム**.  
  * **プログラムの共有，編集**
  * **変更履歴の保存(バージョン管理)**
  * **開発環境のパッケージ化**.  
* 個人プロジェクトの開発プラットフォーム・バックアップ.  
  * 個人専用のプライベートrepository
  * 開発済みのコード・環境を世界と共有するパブリックrepository
* 企業（or個人）提供の製品使用のためのAPI使用方法公開プラットフォーム.  
  * ex. 既製品ステレオカメラAPIを使用した開発のためのサンプルコード集

今回我々が当てはまるのは，上記太字に示している部分です．githubのお試しだと思って使ってみてください！

# 3. branchとは
branchとは，repositoryの中でもさらにまとまりを分けている単位のことです.  
repositoryを作成すると自動的にデフォルトのbrnachが作成され，branchの名前も`main`か`master`のどちらかになります．（本repositoryの場合は`main`）.  
repositoryの中でbranchが複数使用される環境は以下の通りです．
* 長い開発のバージョン管理.  
  * ある一つのシステムに**A**という機能の追加を完了した➡︎開発の一区切りとしてbranchを分け，Aまでの機能がある開発環境，A追加後さらに別の機能の開発を進める開発環境に分ける等.  
* 最終的なプロジェクトの完成系の候補となる複数の開発環境の作成.  
  * デフォルトのブランチ(`main`)以外のbranchは，デフォルトのブランチの更新用としても使用される.  
    ➡︎第三者が，ローカル環境にrepositoryを**clone（ダウンロードに似ているが後に詳細記載）できるのはデフォルトbranchのみ**（厳密には他のブランチもできる場合もありますが今回は省略）  
## ローカルbranchとリモートbranch
ローカル環境に対して，インターネット上のrepositoryが有している環境をリモート環境と呼んだりします．それに準じて各branchに対しても，ローカルのbranchをローカルbranch，リモートのbranchをリモートbranchといいます．ややこしいですが，大事な違いなので理解しておきましょう．  
* ローカルbranch  
  * 実際にコードを書いたりファイルの追加・削除を行える，いわゆるローカル環境で，**そのPCでしか見ることができない**．  
* リモートbranch  
  * ユーザーがpushしない限り変更されることのない環境で，いわゆるインターネット上のbranch**どこからでも見られる**．
***
# 実践
***
# 4. repositoryに公開鍵を登録
repositoryに変更を加えるには，編集者としてpcを登録する必要があります．ここでは，その登録方法について順に記載していきます．必要となる作業のみを書き連ねていくため，理由や仕組みが気になる人は検索してみてください．  
## 公開鍵・秘密鍵の生成
**【windowsの場合】**  
①vscodeでターミナルを開く or [GitBash](https://gitforwindows.org/)をダウンロードして開く（推奨）  
**【macの場合】**  
①vscodeでターミナルを開く　or terminalを開く（推奨）  
②ホームディレクトリで以下コマンドをコピペ（GitBashの場合には右クリックからペースト）  
  ```terminal
  cd
  ssh-keygen
  ```
③以後全てEnterのみ ➡︎ ここまでで公開鍵・秘密鍵が生成される  
④以下コマンドでPUBファイル（*.pub）＝公開鍵が生成されていることと，ファイル名を確認（おそらく`id_rsa.pub`が生成済み？）  
  ```
  ls
  ```
## 公開鍵の登録
⑤以下コマンドで公開鍵を表示し，コピー  
  ```
  cd .ssh
  cat PUBファイル名.pub
  ```
⑥repositoryオーナーが公開鍵をrepositoryに登録  
* 自分アカウントの設定画面にて公開鍵を登録しておくと，そのPCからは自分で作成したrepositoryすべてにアクセス可能になる
> <img width="800" alt="スクリーンショット 2023-03-15 15 53 15" src="https://user-images.githubusercontent.com/92346511/225230591-81e06feb-63ff-45de-a070-7db6adf816f0.png">  

# 5. repositoryをローカル環境にclone
cloneとは，github上にある環境（リモート環境）をローカル環境にコピーするようなイメージです．しかし，一度コピーして終わるのであればダウンロードで済みますが，**clone**することによってローカル・リモートの変更をお互いに反映させることができるようになります．
**【windowsの場合】**  
①vscodeでターミナルを開く or [GitBash](https://gitforwindows.org/)をダウンロードして開く（推奨）  
**【macの場合】**  
①vscodeでターミナルを開く　or terminalを開く（推奨）  
②[cdコマンド](https://www.ibm.com/docs/ja/aix/7.1?topic=c-cd-command)でcloneしたいディレクトリに移動  
②①で以下コマンドを実行．尚，cloneしたい`該当repository`は以下画像の画面からsshをコピー．
```
git clone `該当repository`
```
> <img width="800" alt="image" src="https://user-images.githubusercontent.com/92346511/226313703-b070f01c-8ce5-46d2-a6fb-4de62d22b075.png">

***
以下，コマンド説明が主

# 6. ローカルbranchの確認
出力のうち`*`があるbranchが現在自分がいるbranch
```
git branch
```
# 7. ローカルbranchの切り替え
```
git checkout `移動先branch名`
```
# 8. 新規branchの作成
現在のローカルbranchの内容・環境がそのまま新規branchの環境になる
何かしらの変更を加えて[push](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#9-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABbranch%E5%A4%89%E6%9B%B4%E7%82%B9%E3%81%AEpush)することでリモートbranchにも作成・反映される
```
git checkout -b `新規branch名`
```
# 9. ローカルbranch変更点のpush
基本はローカルbranchと同じbranchにpushするが，別のbranchにpushすることもできる（できるだけだからしないで）
```
git add `変更のあるファイルパス・フォルダパス`　`複数あれば並列記述可能`
git commit -m "`どのような変更を加えたかのメモのようなメッセージ`"
git push origin `pushしたいリモートbranch名`
```
# 10. リモートbranch変更点のpull
他人が[push](https://github.com/KeioTeamWolvez2023/wolvez2023-soft/wiki/GitHub%E5%85%B1%E5%90%8C%E9%96%8B%E7%99%BA-%E8%B6%85%E5%9F%BA%E7%A4%8E%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#9-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABbranch%E5%A4%89%E6%9B%B4%E7%82%B9%E3%81%AEpush)した内容をリモートbranchからローカルbranchに反映させる．
```
git pull origin `pullしたいリモートbranch名`
```
# 11. 最新のリモートrepositoryを読み込み
他人が新しくbranchを作成した場合等は一度`fetch`する必要がある
```
git fetch
```
# 12. 自身の変更点を削除してpull
他人が`push`したものを`pull`しようとした際に，現在の変更点を先に`commit`しろ，と怒られることがしばしば．  
しかし，どこかのパラメータをいじっただけで大した変更を加えていないから，`push`して変に壊したくない．という時に使えるのが以下のコマンド． 　
```
git reset --hard
```
これは，前回`pull`（`push`していれば`push`）をしてから変更を加えたところを無かったことにすることができる．
# 13. commitの削除
**自身が行った**直前の`commit`の削除を行うためには以下のコマンドを入力
```
git reset --soft HEAD^
```
これだけでも`commit`を削除することはできるが，変更されたファイルは`add`された状態，ステージされた状態である．  
したがって，ローカルでの変更点（保存状況）はそのままにして，一旦`add`と`commit`どちらも取り消してまっさらにしたい，という場合には以下のコマンドを入力すれば良い．
```
git reset --soft HEAD^
git reset HEAD
```