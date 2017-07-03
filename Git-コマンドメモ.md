■Git-itというトレーニングアプリ<br>
http://www.softantenna.com/wp/review/git-it/

<クローン><br>
git clone URL.....

<初期　マスターに入る><br>
git init

<ブランチの変更><br>
git checkout -b yoshie ←新規作成になる

<新規作成後のブランチ変更><br>
git checkout yoshie

<リモート先からブランチをつくる><br>
git branch -r

git checkout hogehoge<br>
リモート先かからブランチ作る

【gitの途中から抜け出す】<br>
git log → q で抜ける<br>
git diff ↓<br>
・「q」＋「!」＋エンター<br>
・Shift＋「z」を2回繰り返す<br>
のいずれかで、git diffの表示を終了させる、とのこと。


【ローカルリポジトリでの開発（基本）】<br>
git status で状態を確認<br>
git diff で変更した部分を確認<br>
git add aaa.html bbb.html ccc.html ddd.html[追加するファイル] で変更をステージングに登録<br>
git add --all で変更が加えられたファイルと、未追跡だったファイルだけをaddしてくれる。<br>
git commit -m "[更新内容]" で変更をリポジトリに登録<br>
git log --oneline でリポジトリの更新履歴を簡易確認


【ローカルリポジトリでの開発（発展）】<br>
git rm [削除したいファイル] でファイルをgitの管理対象から削除<br>
git rm -r [削除したいディレクトリ] でディレクトリをgitの管理対象から削除<br>
git mv [移動したいファイルやディレクトリ] [移動先のパス] でディレクトリやファイルの移動・リネーム<br>


【ローカルリポジトリでの開発（ブランチ操作）】<br>
git branch でローカルリポジトリのブランチを表示<br>
git branch [ブランチ名] でブランチを作成<br>
git checkout [ブランチ名] でブランチを変更<br>
git branch -D [ブランチ名]でブランチを削除<br>
git branch -r -D origin/[ブランチ名]でリモートブランチを削除


【ローカルの変更を元に戻す】<br>
git checkout ファイル名

全て戻したいときは<br>
git checkout .

【リモートブランチが消えない！！】<br>
git fetch --prune

【プルリクでコンフリクト】<br>
 git pull origin master

マスターを落としてきて、該当箇所を修正<br>

打ち消し系<br>
http://qiita.com/shuntaro_tamura/items/06281261d893acf049ed


■ブランチが切り替わらない<br>
http://qiita.com/iKenji/items/c03bd6e72f57291da24c

■とにかくピンチ　やらかした<br>
http://qiita.com/muran001/items/dea2bbbaea1260098051

■gitでのヤバイ！を取り消す方法<br>
http://qiita.com/ritukiii/items/74ee3274c3f218511a0c

■ワイルドカード<br>
 git reset HEAD **/**.ts


【リモートリポジトリの利用】<br>
git push -u origin [ブランチ名] でローカルリポジトリの変更内容を、リモートリポジトリに登録<br>
git fetch origin [ブランチ名] でリモートリポジトリの内容を、ローカルリポジトリに登録<br>
その後　git merge origin [ブランチ名]　でマージ<br>


【一旦ブランチを切り替えたい】<br>
■現在の作業を一旦退避<br>
git stash

■退避した作業の復元<br>
git stash pop


【すでにコミット＆pushしてしまったファイルを削除したいとき】<br>
普通にGUIで削除しても、復活してしまいます。<br>
（多分他の人のリポジトリに残ってるから？）<br>
なので、git rm を使います。<br>
git rm file.txt<br>
git rm -r directory<br>
これでgitの管理対象から外れます。<br>
なお、Gitの管理対象からは外すけれど、手元には残しておきたい場合は、<br>
git rm --cached hogehoge とします。<br>
http://qiita.com/megu_ma/items/a438a71c84145f14d04e

Gitメモ２<br>
やばいPRを間違ってマージしちゃったとき。<br>
GitHubの方から取り消すためのPRを生成できます。(Revert)<br>
RevertのPRをマージすると、元に戻ります。


【タグ便利かも】<br>
http://www.backlog.jp/git-guide/stepup/stepup4_1.html<br>
メッセージ付きでタグ付けする<br>
git tag -am "バージョン1リリース" v1.0.0<br>
リモートリポジトリに反映<br>
git push --tags<br>
あるいは、git push v1.0.0<br>
大事なコミットは履歴に埋もれないよう、タグ付けしておくといいかもね。


【コミットしたものをガッチャンコ】<br>
git add .<br>
git commit --amend -m "hogehgoe"<br>
git push -f


【差分抽出ツール】<br>
 git diff [作業開始前コミッIDト] [最終コミットID] --name-only --diff-filter=MACR | git checkout-index --prefix=[出力先ディレクトリ] --stdin  


【すでにコミット＆pushしてしまったファイルを削除したいとき。】<br>
普通にGUIで削除しても、復活してしまいます。<br>
（多分他の人のリポジトリに残ってるから？）<br>
なので、git rm を使います。

git rm file.txt<br>
git rm -r directory<br>
これでgitの管理対象から外れます。<br>
なお、Gitの管理対象からは外すけれど、手元には残しておきたい場合は、<br>
git rm --cached hogehoge とします。<br>
http://qiita.com/megu_ma/items/a438a71c84145f14d04e<br>


【やばいPRを間違ってマージしちゃったとき。】<br>
GitHubの方から取り消すためのPRを生成できます。(Revert)<br>
RevertのPRをマージすると、元に戻ります。


【タグの付け方】<br>
http://www.backlog.jp/git-guide/stepup/stepup5_1.html

コマンドだけ書くと、<br>
$ git tag -a 'タグ名' -m 'メッセージ' コミットID <br>
コミットIDは指定しなくてもokですが、現在のブランチの最新の状態に対してタグ付けされることになります。<br>
ローカルブランチのタグをリモートに登録するのは<br>
$ git push origin タグ名<br>
ローカルブランチのタグを削除するのは<br>
$ git tag -d 'タグ名'<br>
リモートブランチのタグを削除するのは、ちょっと特殊でー<br>
$ git push --delete origin 'タグ名'<br>
http://qiita.com/usamik26/items/7e53bae128bf130b8a32<br>
色々な方法があるので、あくまでも一例ですが。<br>
恐らく良枝さんのタグのイメージが違うのかな、「最初」は記憶しません。<br>
「最後」だけ記録します。

差分ではなく、そのタグをつけた際の全体のデータを保存する。


タグのpushができてない場合<br>
http://qiita.com/aki_55p/items/530754ac6e861122f29b


【GitHubのリリース機能を使う】<br>
タグ打つとその時点のデータが勝手にzipで格納される<br>
http://qiita.com/todogzm/items/db9f5f2cedf976379f84


【Gitで昔のコミットに戻るとき】<br>
1. $ git log --oneline などでログIDを確認<br>
2. git checkout [ログID] <br>
このときHEAD detachedという状態になるのですがー<br>
変更したければ、別のブランチを作ってから変更を加える、、みたいにすれば良いと思います。<br>
さっきは最初にこの方法を使ってから、元のpetブランチにマージしようとしたのですが、実行できずでした。<br>
なので、別のやり方でコミットを戻しました。<br>
2. $ git reset --hard [コミットID]<br>
これで戻れます。<br>
$ git reset --hardで戻した場合、<br>
$ git log で履歴を見ても、戻したコミットIDまでの歴史しか表示されません。<br>
でももし、間違って違うコミットIDにreset --hardしてしまったら、ヤバい！<br>
と思いますが、それもGitでは問題なくてー<br>
http://qiita.com/ritukiii/items/74ee3274c3f218511a0c<br>
   【番外編】 git reset --hardを取り消したい。<br>
に説明があります。<br>
git reset --hardは慎重にやらねばなりませんが、<br>
めったなことでGitは履歴を消さないので、安心して使ってください。
