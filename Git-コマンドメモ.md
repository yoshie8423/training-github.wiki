■Git-itというトレーニングアプリ
http://www.softantenna.com/wp/review/git-it/

<クローン>
git clone URL.....

<初期　マスターに入る>
git init

<ブランチの変更>
git checkout -b yoshie ←新規作成になる

<新規作成後のブランチ変更>
git checkout yoshie

<リモート先からブランチをつくる>
git branch -r

git checkout hogehoge
リモート先かからブランチ作る

【gitの途中から抜け出す】
git log → q で抜ける
git diff ↓
・「q」＋「!」＋エンター
・Shift＋「z」を2回繰り返す
のいずれかで、git diffの表示を終了させる、とのこと。

【ローカルリポジトリでの開発（基本）】
git status で状態を確認
git diff で変更した部分を確認
git add aaa.html bbb.html ccc.html ddd.html[追加するファイル] で変更をステージングに登録
git add --all で変更が加えられたファイルと、未追跡だったファイルだけをaddしてくれる。
git commit -m "[更新内容]" で変更をリポジトリに登録
git log --oneline でリポジトリの更新履歴を簡易確認


【ローカルリポジトリでの開発（発展）】
git rm [削除したいファイル] でファイルをgitの管理対象から削除
git rm -r [削除したいディレクトリ] でディレクトリをgitの管理対象から削除
git mv [移動したいファイルやディレクトリ] [移動先のパス] でディレクトリやファイルの移動・リネーム


【ローカルリポジトリでの開発（ブランチ操作）】
git branch でローカルリポジトリのブランチを表示
git branch [ブランチ名] でブランチを作成
git checkout [ブランチ名] でブランチを変更
git branch -D [ブランチ名]でブランチを削除
git branch -r -D origin/[ブランチ名]でリモートブランチを削除


【ローカルの変更を元に戻す】
git checkout ファイル名

全て戻したいときは
git checkout .

【リモートブランチが消えない！！】
git fetch --prune

【プルリクでコンフリクト】
 git pull origin master

マスターを落としてきて、該当箇所を修正

打ち消し系
http://qiita.com/shuntaro_tamura/items/06281261d893acf049ed


■ブランチが切り替わらない
http://qiita.com/iKenji/items/c03bd6e72f57291da24c

■とにかくピンチ　やらかした
http://qiita.com/muran001/items/dea2bbbaea1260098051

■gitでのヤバイ！を取り消す方法
http://qiita.com/ritukiii/items/74ee3274c3f218511a0c

■ワイルドカード
 git reset HEAD **/**.ts


【リモートリポジトリの利用】
git push -u origin [ブランチ名] でローカルリポジトリの変更内容を、リモートリポジトリに登録
git fetch origin [ブランチ名] でリモートリポジトリの内容を、ローカルリポジトリに登録
その後　git merge origin [ブランチ名]　でマージ


【一旦ブランチを切り替えたい】
■現在の作業を一旦退避
git stash

■退避した作業の復元
git stash pop


【すでにコミット＆pushしてしまったファイルを削除したいとき】
普通にGUIで削除しても、復活してしまいます。
（多分他の人のリポジトリに残ってるから？）
なので、git rm を使います。
git rm file.txt
git rm -r directory
これでgitの管理対象から外れます。
なお、Gitの管理対象からは外すけれど、手元には残しておきたい場合は、
git rm --cached hogehoge とします。
http://qiita.com/megu_ma/items/a438a71c84145f14d04e
Gitメモ２
やばいPRを間違ってマージしちゃったとき。
GitHubの方から取り消すためのPRを生成できます。(Revert)
RevertのPRをマージすると、元に戻ります。



【タグ便利かも】
http://www.backlog.jp/git-guide/stepup/stepup4_1.html
メッセージ付きでタグ付けする
git tag -am "バージョン1リリース" v1.0.0
リモートリポジトリに反映
git push --tags
あるいは、git push v1.0.0
大事なコミットは履歴に埋もれないよう、タグ付けしておくといいかもね。


【コミットしたものをガッチャンコ】
git add .
git commit --amend -m "hogehgoe"
git push -f


【差分抽出ツール】
 git diff [作業開始前コミッIDト] [最終コミットID] --name-only --diff-filter=MACR | git checkout-index --prefix=[出力先ディレクトリ] --stdin  


目黒英治 さん（eiji@fork.co.jp、eiji.meguro@fork.co.jp）
Gitメモ
すでにコミット＆pushしてしまったファイルを削除したいとき。
普通にGUIで削除しても、復活してしまいます。
（多分他の人のリポジトリに残ってるから？）
なので、git rm を使います。
git rm file.txt
git rm -r directory
これでgitの管理対象から外れます。
なお、Gitの管理対象からは外すけれど、手元には残しておきたい場合は、
git rm --cached hogehoge とします。
http://qiita.com/megu_ma/items/a438a71c84145f14d04e
Gitメモ２
やばいPRを間違ってマージしちゃったとき。
GitHubの方から取り消すためのPRを生成できます。(Revert)
RevertのPRをマージすると、元に戻ります。



【タグの付け方】
http://www.backlog.jp/git-guide/stepup/stepup5_1.html
コマンドだけ書くと、
$ git tag -a 'タグ名' -m 'メッセージ' コミットID 
コミットIDは指定しなくてもokですが、現在のブランチの最新の状態に対してタグ付けされることになります。
ローカルブランチのタグをリモートに登録するのは
$ git push origin タグ名
ローカルブランチのタグを削除するのは
$ git tag -d 'タグ名'
リモートブランチのタグを削除するのは、ちょっと特殊でー
$ git push --delete origin 'タグ名'
http://qiita.com/usamik26/items/7e53bae128bf130b8a32
色々な方法があるので、あくまでも一例ですが。
恐らく良枝さんのタグのイメージが違うのかな、「最初」は記憶しません。
「最後」だけ記録します。

差分ではなく、そのタグをつけた際の全体のデータを保存する。


タグのpushができてない場合
http://qiita.com/aki_55p/items/530754ac6e861122f29b


【GitHubのリリース機能を使う】
タグ打つとその時点のデータが勝手にzipで格納される
http://qiita.com/todogzm/items/db9f5f2cedf976379f84


【Gitで昔のコミットに戻るとき】
1. $ git log --oneline などでログIDを確認
2. git checkout [ログID] 
このときHEAD detachedという状態になるのですがー
変更したければ、別のブランチを作ってから変更を加える、、みたいにすれば良いと思います。
さっきは最初にこの方法を使ってから、元のpetブランチにマージしようとしたのですが、実行できずでした。
なので、別のやり方でコミットを戻しました。
2. $ git reset --hard [コミットID]
これで戻れます。
$ git reset --hardで戻した場合、
$ git log で履歴を見ても、戻したコミットIDまでの歴史しか表示されません。
でももし、間違って違うコミットIDにreset --hardしてしまったら、ヤバい！
と思いますが、それもGitでは問題なくてー
http://qiita.com/ritukiii/items/74ee3274c3f218511a0c
   【番外編】 git reset --hardを取り消したい。
に説明があります。
git reset --hardは慎重にやらねばなりませんが、
めったなことでGitは履歴を消さないので、安心して使ってください。
