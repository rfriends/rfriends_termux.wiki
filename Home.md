[余ったandroidスマホとTermuxでラジオ録音サーバを作ろう (14版)](https://rfriends.hatenablog.com/entry/2023/07/18/210107)[Termux](https://rfriends.hatenablog.com/archive/category/Termux) [ラジオ録音](https://rfriends.hatenablog.com/archive/category/%E3%83%A9%E3%82%B8%E3%82%AA%E9%8C%B2%E9%9F%B3) [android](https://rfriends.hatenablog.com/archive/category/android)
[編集](https://blog.hatena.ne.jp/rfriends/rfriends.hatenablog.com/edit?entry=820878482950859267)
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余った[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)/[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)でrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。

---------------------------------------------------------------

　インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。

---------------------------------------------------------------

　なお、これは以下の記事の改定版です。

[[Termux] 余ったandroidスマホでラジオ録音サーバを作ろう (四版)](https://rfriends.hatenablog.com/entry/2021/11/07/165614)

 



[１．準備](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%91%E6%BA%96%E5%82%99)
[２．Termuxのインストール ](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%92Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[1.1 Termuxのダウンロード](https://rfriends.hatenablog.com/entry/2023/07/18/210107#11-Termux%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
[1.2 Termuxのインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#12-Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[３．rfriends3のインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%93rfriends3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[3.1 Termuxの起動](https://rfriends.hatenablog.com/entry/2023/07/18/210107#31-Termux%E3%81%AE%E8%B5%B7%E5%8B%95)
[3.2 ツールおよびrfriends3をインストールする](https://rfriends.hatenablog.com/entry/2023/07/18/210107#32-%E3%83%84%E3%83%BC%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3rfriends3%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
[3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化](https://rfriends.hatenablog.com/entry/2023/07/18/210107#33-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9atd-crondsshdlighttpd%E3%81%8A%E3%82%88%E3%81%B3wake-lock%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)
[４．rfriends3の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%94rfriends3%E3%81%AE%E8%A8%AD%E5%AE%9A)
[4.1 rfriends3のWebサーバへのアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#41-rfriends3%E3%81%AEWeb%E3%82%B5%E3%83%BC%E3%83%90%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[4.2 rfriends3を最新にアップデート](https://rfriends.hatenablog.com/entry/2023/07/18/210107#42-rfriends3%E3%82%92%E6%9C%80%E6%96%B0%E3%81%AB%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
[4.3 デイリー処理の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#43-%E3%83%87%E3%82%A4%E3%83%AA%E3%83%BC%E5%87%A6%E7%90%86%E3%81%AE%E8%A8%AD%E5%AE%9A)
[５．確認テスト](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%95%E7%A2%BA%E8%AA%8D%E3%83%86%E3%82%B9%E3%83%88)
[６．その他](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%96%E3%81%9D%E3%81%AE%E4%BB%96)
[6.1 外部PCからのSSHアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#61-%E5%A4%96%E9%83%A8PC%E3%81%8B%E3%82%89%E3%81%AESSH%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[6.2 sftpによるファイル転送](https://rfriends.hatenablog.com/entry/2023/07/18/210107#62-sftp%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81)
[6.3 録音ディレクトリ（内部、microSD）の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#63-%E9%8C%B2%E9%9F%B3%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E9%83%A8microSD%E3%81%AE%E8%A8%AD%E5%AE%9A)
[1) スマホのダウンロードディレクトリの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#1-%E3%82%B9%E3%83%9E%E3%83%9B%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%A0%B4%E5%90%88)
[2) 外部microSDの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#2-%E5%A4%96%E9%83%A8microSD%E3%81%AE%E5%A0%B4%E5%90%88)
[７．最後に](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%97%E6%9C%80%E5%BE%8C%E3%81%AB)
初版：2021/01/19
改版：2025/01/09

１．準備
以下のものが必要になります。

[android](https://d.hatena.ne.jp/keyword/android)スマートホンまたは[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)(OS5.0以上)

androidOS5.0未満では動作しません。

 

以下のリンクよりインストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにダウンロードします。

https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh

 

２．Termuxのインストール 

1.1 Termuxのダウンロード

　以下のリンクより[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにtermuxをダウンロードしてください。

2024/06/21のバージョンは0.119.0-beta.1です。

 

[Github](https://d.hatena.ne.jp/keyword/Github)

https://github.com/termux/termux-app/releases

https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk

 

F-droid

https://f-droid.org/ja/packages/com.termux/

https://f-droid.org/repo/com.termux_1020.apk

1.2 Termuxのインストール
　ファイルマネージャを起動し、ダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。



上記のような画面が出たら、"詳細"を押して下さい。（[android](https://d.hatena.ne.jp/keyword/android)のバージョンにより画面は異なります）



さらに、"インストールする"を押してtermuxのインストールを行ってください。

以上でtermuxのインストールは完了です。

３．rfriends3のインストール
3.1 Termuxの起動
Termuxを起動してください。



これ以降は、Termux内での操作となります。



3.2 ツールおよびrfriends3をインストールする
1) まず、環境を最新にします。

$ termux-setup-storage
$ pkg update
$ pkg upgrade -y
$ pkg install git -y
2)  termux用のrfriends3インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を実行する。

以下の a) または b) の方法を実施してください。将来は b) に移行しますが、現在は a) のほうが安定しています。

 

a) 従来のやり方

$ cd ~/
$ [wget](https://d.hatena.ne.jp/keyword/wget) rfriends.s1009.[xrea](https://d.hatena.ne.jp/keyword/xrea).com/rftermux.sh
$ sh rftermux.sh 
 

b) [github](https://d.hatena.ne.jp/keyword/github)を経由したやり方

$ cd ~/storage/downloads/
$ sh t.sh
$ git clone https://github.com/rfriends/rfriends_termux.git
$ cd rfriends_termux
$ sh rfriends3_termux.sh 
 

3) 途中、以下のメッセージが出たら許可をタップしてください。



3) また、以下のメッセージが出たら、リターンキーを押してください。



4) インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

finished

が表示されます。

次にexitを入力して、termuxを一旦終了してください。

$ exit 
注）終了しないとサービスの有効化で失敗します。

3.3 サービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockの有効化
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockを有効化する。

 

$ cd
$ sh svenable.sh
 



上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。

 

また、ロック画面に以下のようなメッセージが表示されます。



wake-lockの有効化を行わないと、[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)がスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を再起動したときは再度確認が必要です。

 

[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

 

ブラウザで、http://xxx.xxx.xxx.xxx:8000/ にアクセスしてください。

 

が表示されます。上記アドレスをメモしてください。

以上でrfriends3のインストールは完了です。Webサーバ（[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）はすでに起動しています。

４．rfriends3の設定
4.1 rfriends3のWebサーバへのアクセス
　[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)自身または同一LAN に接続されたPC等から[WEBブラウザ](https://d.hatena.ne.jp/keyword/WEB%A5%D6%A5%E9%A5%A6%A5%B6)（[chrome](https://d.hatena.ne.jp/keyword/chrome),edge,[firefox](https://d.hatena.ne.jp/keyword/firefox)等）で上記でメモした

xxx.xxx.xxx.xxx:8000

と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。

 



4.2 rfriends3を最新にアップデート
ヘルプ - システム更新(SYS)

により、rfriends3を開発版（1.1.2-a03以上）にupdateする。

 



以降、バージョンによりメニュー番号が異なっている可能性があります。

4.3 デイリー処理の設定
設定 - 定期実行 - 登録

を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。

 



５．確認テスト
Timefree - 録音・聴取

で、１，２個試しに録音してみてください。

 



 

　録音が終了したら、[android](https://d.hatena.ne.jp/keyword/android)のファイルマネージャでダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ/usrを参照してください。

 



 

　録音したファイルがtimefree以下に見つかるとおもいます。



　以上で、インストールの確認は終了です。

６．その他
6.1 外部PCからの[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセス
外部から[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスをしない方は以下の操作は不要です。

 

[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスのためのパスワードを設定してください。

$ passwd
 

これで、4.1で取得したIP アドレスを使って、ＰＣ等から
[ssh](https://d.hatena.ne.jp/keyword/ssh) -p 8022 hogehoge@XXX.XXX.XXX.XXX
でアクセスできます。hogehogeは任意です。

[teraterm](https://d.hatena.ne.jp/keyword/teraterm)やRLoginを使用すると便利です。

 

PCが[Linux](https://d.hatena.ne.jp/keyword/Linux)でWARNINGが出て接続できないときはPCのホーム[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの.[ssh](https://d.hatena.ne.jp/keyword/ssh)/known_hostsを削除してみてください。

6.2 sftpによるファイル転送
　[ssh](https://d.hatena.ne.jp/keyword/ssh)によるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。

ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、[FileZilla](https://d.hatena.ne.jp/keyword/FileZilla)を使用します。

以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。



成功すると以下のような画面になります。



 

6.3 録音[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ（内部、[microSD](https://d.hatena.ne.jp/keyword/microSD)）の設定
　初期は[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リに設定されています。通常はそのまま変更する必要はありません。

 

rfriends3の画面で

設定 - 録音フォルダ

を選択し、録音データの格納場所を指定します。

 

1) [スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの場合
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/
tmpdir = ""

2) 外部[microSD](https://d.hatena.ne.jp/keyword/microSD)の場合
~/storage以下にmedia-1という[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リが存在しない場合は、termuxが[microSD](https://d.hatena.ne.jp/keyword/microSD)を認識していません。termux-setup-storageを再度実行してみてください。



usrdir = "/data/data/com.termux/files/home/storage/media-1/"
tmpdir = ""

 

実際の[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リは以下になります。

usrdir    :     /storage/1D15-8A5B/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

1D15-8A5B部分はそれぞれの環境で異なります。


ファイルマネージャで

/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

にアクセスすればデータが参照できます。



７．最後に
　以下はいわゆるお約束の記述です。

 

・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。

・このソフトはパケットを消費するため、[Wifi](https://d.hatena.ne.jp/keyword/Wifi)環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。

・劣化したバッテリの[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を使用すると火災の原因にもなります。

 

　より良いものにするために、バグ報告・改善提案等をお待ちしています。

では、素敵な[ラジオライフ](https://d.hatena.ne.jp/keyword/%A5%E9%A5%B8%A5%AA%A5%E9%A5%A4%A5%D5)を！

 

以上[余ったandroidスマホとTermuxでラジオ録音サーバを作ろう (14版)](https://rfriends.hatenablog.com/entry/2023/07/18/210107)[Termux](https://rfriends.hatenablog.com/archive/category/Termux) [ラジオ録音](https://rfriends.hatenablog.com/archive/category/%E3%83%A9%E3%82%B8%E3%82%AA%E9%8C%B2%E9%9F%B3) [android](https://rfriends.hatenablog.com/archive/category/android)
[編集](https://blog.hatena.ne.jp/rfriends/rfriends.hatenablog.com/edit?entry=820878482950859267)
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余った[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)/[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)でrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。

---------------------------------------------------------------

　インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。

---------------------------------------------------------------

　なお、これは以下の記事の改定版です。

[[Termux] 余ったandroidスマホでラジオ録音サーバを作ろう (四版)](https://rfriends.hatenablog.com/entry/2021/11/07/165614)

 



[１．準備](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%91%E6%BA%96%E5%82%99)
[２．Termuxのインストール ](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%92Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[1.1 Termuxのダウンロード](https://rfriends.hatenablog.com/entry/2023/07/18/210107#11-Termux%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
[1.2 Termuxのインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#12-Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[３．rfriends3のインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%93rfriends3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[3.1 Termuxの起動](https://rfriends.hatenablog.com/entry/2023/07/18/210107#31-Termux%E3%81%AE%E8%B5%B7%E5%8B%95)
[3.2 ツールおよびrfriends3をインストールする](https://rfriends.hatenablog.com/entry/2023/07/18/210107#32-%E3%83%84%E3%83%BC%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3rfriends3%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
[3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化](https://rfriends.hatenablog.com/entry/2023/07/18/210107#33-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9atd-crondsshdlighttpd%E3%81%8A%E3%82%88%E3%81%B3wake-lock%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)
[４．rfriends3の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%94rfriends3%E3%81%AE%E8%A8%AD%E5%AE%9A)
[4.1 rfriends3のWebサーバへのアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#41-rfriends3%E3%81%AEWeb%E3%82%B5%E3%83%BC%E3%83%90%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[4.2 rfriends3を最新にアップデート](https://rfriends.hatenablog.com/entry/2023/07/18/210107#42-rfriends3%E3%82%92%E6%9C%80%E6%96%B0%E3%81%AB%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
[4.3 デイリー処理の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#43-%E3%83%87%E3%82%A4%E3%83%AA%E3%83%BC%E5%87%A6%E7%90%86%E3%81%AE%E8%A8%AD%E5%AE%9A)
[５．確認テスト](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%95%E7%A2%BA%E8%AA%8D%E3%83%86%E3%82%B9%E3%83%88)
[６．その他](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%96%E3%81%9D%E3%81%AE%E4%BB%96)
[6.1 外部PCからのSSHアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#61-%E5%A4%96%E9%83%A8PC%E3%81%8B%E3%82%89%E3%81%AESSH%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[6.2 sftpによるファイル転送](https://rfriends.hatenablog.com/entry/2023/07/18/210107#62-sftp%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81)
[6.3 録音ディレクトリ（内部、microSD）の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#63-%E9%8C%B2%E9%9F%B3%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E9%83%A8microSD%E3%81%AE%E8%A8%AD%E5%AE%9A)
[1) スマホのダウンロードディレクトリの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#1-%E3%82%B9%E3%83%9E%E3%83%9B%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%A0%B4%E5%90%88)
[2) 外部microSDの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#2-%E5%A4%96%E9%83%A8microSD%E3%81%AE%E5%A0%B4%E5%90%88)
[７．最後に](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%97%E6%9C%80%E5%BE%8C%E3%81%AB)
初版：2021/01/19
改版：2025/01/09

１．準備
以下のものが必要になります。

[android](https://d.hatena.ne.jp/keyword/android)スマートホンまたは[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)(OS5.0以上)

androidOS5.0未満では動作しません。

 

以下のリンクよりインストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにダウンロードします。

https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh

 

２．Termuxのインストール 

1.1 Termuxのダウンロード

　以下のリンクより[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにtermuxをダウンロードしてください。

2024/06/21のバージョンは0.119.0-beta.1です。

 

[Github](https://d.hatena.ne.jp/keyword/Github)

https://github.com/termux/termux-app/releases

https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk

 

F-droid

https://f-droid.org/ja/packages/com.termux/

https://f-droid.org/repo/com.termux_1020.apk

1.2 Termuxのインストール
　ファイルマネージャを起動し、ダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。



上記のような画面が出たら、"詳細"を押して下さい。（[android](https://d.hatena.ne.jp/keyword/android)のバージョンにより画面は異なります）



さらに、"インストールする"を押してtermuxのインストールを行ってください。

以上でtermuxのインストールは完了です。

３．rfriends3のインストール
3.1 Termuxの起動
Termuxを起動してください。



これ以降は、Termux内での操作となります。



3.2 ツールおよびrfriends3をインストールする
1) まず、環境を最新にします。

$ termux-setup-storage
$ pkg update
$ pkg upgrade -y
$ pkg install git -y
2)  termux用のrfriends3インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を実行する。

以下の a) または b) の方法を実施してください。将来は b) に移行しますが、現在は a) のほうが安定しています。

 

a) 従来のやり方

$ cd ~/
$ [wget](https://d.hatena.ne.jp/keyword/wget) rfriends.s1009.[xrea](https://d.hatena.ne.jp/keyword/xrea).com/rftermux.sh
$ sh rftermux.sh 
 

b) [github](https://d.hatena.ne.jp/keyword/github)を経由したやり方

$ cd ~/storage/downloads/
$ sh t.sh
$ git clone https://github.com/rfriends/rfriends_termux.git
$ cd rfriends_termux
$ sh rfriends3_termux.sh 
 

3) 途中、以下のメッセージが出たら許可をタップしてください。



3) また、以下のメッセージが出たら、リターンキーを押してください。



4) インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

finished

が表示されます。

次にexitを入力して、termuxを一旦終了してください。

$ exit 
注）終了しないとサービスの有効化で失敗します。

3.3 サービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockの有効化
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockを有効化する。

 

$ cd
$ sh svenable.sh
 



上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。

 

また、ロック画面に以下のようなメッセージが表示されます。



wake-lockの有効化を行わないと、[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)がスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を再起動したときは再度確認が必要です。

 

[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

 

ブラウザで、http://xxx.xxx.xxx.xxx:8000/ にアクセスしてください。

 

が表示されます。上記アドレスをメモしてください。

以上でrfriends3のインストールは完了です。Webサーバ（[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）はすでに起動しています。

４．rfriends3の設定
4.1 rfriends3のWebサーバへのアクセス
　[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)自身または同一LAN に接続されたPC等から[WEBブラウザ](https://d.hatena.ne.jp/keyword/WEB%A5%D6%A5%E9%A5%A6%A5%B6)（[chrome](https://d.hatena.ne.jp/keyword/chrome),edge,[firefox](https://d.hatena.ne.jp/keyword/firefox)等）で上記でメモした

xxx.xxx.xxx.xxx:8000

と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。

 



4.2 rfriends3を最新にアップデート
ヘルプ - システム更新(SYS)

により、rfriends3を開発版（1.1.2-a03以上）にupdateする。

 



以降、バージョンによりメニュー番号が異なっている可能性があります。

4.3 デイリー処理の設定
設定 - 定期実行 - 登録

を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。

 



５．確認テスト
Timefree - 録音・聴取

で、１，２個試しに録音してみてください。

 



 

　録音が終了したら、[android](https://d.hatena.ne.jp/keyword/android)のファイルマネージャでダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ/usrを参照してください。

 



 

　録音したファイルがtimefree以下に見つかるとおもいます。



　以上で、インストールの確認は終了です。

６．その他
6.1 外部PCからの[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセス
外部から[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスをしない方は以下の操作は不要です。

 

[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスのためのパスワードを設定してください。

$ passwd
 

これで、4.1で取得したIP アドレスを使って、ＰＣ等から
[ssh](https://d.hatena.ne.jp/keyword/ssh) -p 8022 hogehoge@XXX.XXX.XXX.XXX
でアクセスできます。hogehogeは任意です。

[teraterm](https://d.hatena.ne.jp/keyword/teraterm)やRLoginを使用すると便利です。

 

PCが[Linux](https://d.hatena.ne.jp/keyword/Linux)でWARNINGが出て接続できないときはPCのホーム[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの.[ssh](https://d.hatena.ne.jp/keyword/ssh)/known_hostsを削除してみてください。

6.2 sftpによるファイル転送
　[ssh](https://d.hatena.ne.jp/keyword/ssh)によるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。

ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、[FileZilla](https://d.hatena.ne.jp/keyword/FileZilla)を使用します。

以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。



成功すると以下のような画面になります。



 

6.3 録音[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ（内部、[microSD](https://d.hatena.ne.jp/keyword/microSD)）の設定
　初期は[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リに設定されています。通常はそのまま変更する必要はありません。

 

rfriends3の画面で

設定 - 録音フォルダ

を選択し、録音データの格納場所を指定します。

 

1) [スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの場合
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/
tmpdir = ""

2) 外部[microSD](https://d.hatena.ne.jp/keyword/microSD)の場合
~/storage以下にmedia-1という[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リが存在しない場合は、termuxが[microSD](https://d.hatena.ne.jp/keyword/microSD)を認識していません。termux-setup-storageを再度実行してみてください。



usrdir = "/data/data/com.termux/files/home/storage/media-1/"
tmpdir = ""

 

実際の[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リは以下になります。

usrdir    :     /storage/1D15-8A5B/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

1D15-8A5B部分はそれぞれの環境で異なります。


ファイルマネージャで

/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

にアクセスすればデータが参照できます。



７．最後に
　以下はいわゆるお約束の記述です。

 

・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。

・このソフトはパケットを消費するため、[Wifi](https://d.hatena.ne.jp/keyword/Wifi)環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。

・劣化したバッテリの[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を使用すると火災の原因にもなります。

 

　より良いものにするために、バグ報告・改善提案等をお待ちしています。

では、素敵な[ラジオライフ](https://d.hatena.ne.jp/keyword/%A5%E9%A5%B8%A5%AA%A5%E9%A5%A4%A5%D5)を！

 

以上[余ったandroidスマホとTermuxでラジオ録音サーバを作ろう (14版)](https://rfriends.hatenablog.com/entry/2023/07/18/210107)[Termux](https://rfriends.hatenablog.com/archive/category/Termux) [ラジオ録音](https://rfriends.hatenablog.com/archive/category/%E3%83%A9%E3%82%B8%E3%82%AA%E9%8C%B2%E9%9F%B3) [android](https://rfriends.hatenablog.com/archive/category/android)
[編集](https://blog.hatena.ne.jp/rfriends/rfriends.hatenablog.com/edit?entry=820878482950859267)
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余った[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)/[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)でrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。

---------------------------------------------------------------

　インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。

---------------------------------------------------------------

　なお、これは以下の記事の改定版です。

[[Termux] 余ったandroidスマホでラジオ録音サーバを作ろう (四版)](https://rfriends.hatenablog.com/entry/2021/11/07/165614)

 



[１．準備](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%91%E6%BA%96%E5%82%99)
[２．Termuxのインストール ](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%92Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[1.1 Termuxのダウンロード](https://rfriends.hatenablog.com/entry/2023/07/18/210107#11-Termux%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
[1.2 Termuxのインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#12-Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[３．rfriends3のインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%93rfriends3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[3.1 Termuxの起動](https://rfriends.hatenablog.com/entry/2023/07/18/210107#31-Termux%E3%81%AE%E8%B5%B7%E5%8B%95)
[3.2 ツールおよびrfriends3をインストールする](https://rfriends.hatenablog.com/entry/2023/07/18/210107#32-%E3%83%84%E3%83%BC%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3rfriends3%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
[3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化](https://rfriends.hatenablog.com/entry/2023/07/18/210107#33-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9atd-crondsshdlighttpd%E3%81%8A%E3%82%88%E3%81%B3wake-lock%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)
[４．rfriends3の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%94rfriends3%E3%81%AE%E8%A8%AD%E5%AE%9A)
[4.1 rfriends3のWebサーバへのアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#41-rfriends3%E3%81%AEWeb%E3%82%B5%E3%83%BC%E3%83%90%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[4.2 rfriends3を最新にアップデート](https://rfriends.hatenablog.com/entry/2023/07/18/210107#42-rfriends3%E3%82%92%E6%9C%80%E6%96%B0%E3%81%AB%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
[4.3 デイリー処理の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#43-%E3%83%87%E3%82%A4%E3%83%AA%E3%83%BC%E5%87%A6%E7%90%86%E3%81%AE%E8%A8%AD%E5%AE%9A)
[５．確認テスト](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%95%E7%A2%BA%E8%AA%8D%E3%83%86%E3%82%B9%E3%83%88)
[６．その他](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%96%E3%81%9D%E3%81%AE%E4%BB%96)
[6.1 外部PCからのSSHアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#61-%E5%A4%96%E9%83%A8PC%E3%81%8B%E3%82%89%E3%81%AESSH%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[6.2 sftpによるファイル転送](https://rfriends.hatenablog.com/entry/2023/07/18/210107#62-sftp%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81)
[6.3 録音ディレクトリ（内部、microSD）の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#63-%E9%8C%B2%E9%9F%B3%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E9%83%A8microSD%E3%81%AE%E8%A8%AD%E5%AE%9A)
[1) スマホのダウンロードディレクトリの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#1-%E3%82%B9%E3%83%9E%E3%83%9B%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%A0%B4%E5%90%88)
[2) 外部microSDの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#2-%E5%A4%96%E9%83%A8microSD%E3%81%AE%E5%A0%B4%E5%90%88)
[７．最後に](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%97%E6%9C%80%E5%BE%8C%E3%81%AB)
初版：2021/01/19
改版：2025/01/09

１．準備
以下のものが必要になります。

[android](https://d.hatena.ne.jp/keyword/android)スマートホンまたは[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)(OS5.0以上)

androidOS5.0未満では動作しません。

 

以下のリンクよりインストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにダウンロードします。

https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh

 

２．Termuxのインストール 

1.1 Termuxのダウンロード

　以下のリンクより[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにtermuxをダウンロードしてください。

2024/06/21のバージョンは0.119.0-beta.1です。

 

[Github](https://d.hatena.ne.jp/keyword/Github)

https://github.com/termux/termux-app/releases

https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk

 

F-droid

https://f-droid.org/ja/packages/com.termux/

https://f-droid.org/repo/com.termux_1020.apk

1.2 Termuxのインストール
　ファイルマネージャを起動し、ダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。



上記のような画面が出たら、"詳細"を押して下さい。（[android](https://d.hatena.ne.jp/keyword/android)のバージョンにより画面は異なります）



さらに、"インストールする"を押してtermuxのインストールを行ってください。

以上でtermuxのインストールは完了です。

３．rfriends3のインストール
3.1 Termuxの起動
Termuxを起動してください。



これ以降は、Termux内での操作となります。



3.2 ツールおよびrfriends3をインストールする
1) まず、環境を最新にします。

$ termux-setup-storage
$ pkg update
$ pkg upgrade -y
$ pkg install git -y
2)  termux用のrfriends3インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を実行する。

以下の a) または b) の方法を実施してください。将来は b) に移行しますが、現在は a) のほうが安定しています。

 

a) 従来のやり方

$ cd ~/
$ [wget](https://d.hatena.ne.jp/keyword/wget) rfriends.s1009.[xrea](https://d.hatena.ne.jp/keyword/xrea).com/rftermux.sh
$ sh rftermux.sh 
 

b) [github](https://d.hatena.ne.jp/keyword/github)を経由したやり方

$ cd ~/storage/downloads/
$ sh t.sh
$ git clone https://github.com/rfriends/rfriends_termux.git
$ cd rfriends_termux
$ sh rfriends3_termux.sh 
 

3) 途中、以下のメッセージが出たら許可をタップしてください。



3) また、以下のメッセージが出たら、リターンキーを押してください。



4) インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

finished

が表示されます。

次にexitを入力して、termuxを一旦終了してください。

$ exit 
注）終了しないとサービスの有効化で失敗します。

3.3 サービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockの有効化
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockを有効化する。

 

$ cd
$ sh svenable.sh
 



上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。

 

また、ロック画面に以下のようなメッセージが表示されます。



wake-lockの有効化を行わないと、[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)がスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を再起動したときは再度確認が必要です。

 

[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

 

ブラウザで、http://xxx.xxx.xxx.xxx:8000/ にアクセスしてください。

 

が表示されます。上記アドレスをメモしてください。

以上でrfriends3のインストールは完了です。Webサーバ（[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）はすでに起動しています。

４．rfriends3の設定
4.1 rfriends3のWebサーバへのアクセス
　[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)自身または同一LAN に接続されたPC等から[WEBブラウザ](https://d.hatena.ne.jp/keyword/WEB%A5%D6%A5%E9%A5%A6%A5%B6)（[chrome](https://d.hatena.ne.jp/keyword/chrome),edge,[firefox](https://d.hatena.ne.jp/keyword/firefox)等）で上記でメモした

xxx.xxx.xxx.xxx:8000

と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。

 



4.2 rfriends3を最新にアップデート
ヘルプ - システム更新(SYS)

により、rfriends3を開発版（1.1.2-a03以上）にupdateする。

 



以降、バージョンによりメニュー番号が異なっている可能性があります。

4.3 デイリー処理の設定
設定 - 定期実行 - 登録

を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。

 



５．確認テスト
Timefree - 録音・聴取

で、１，２個試しに録音してみてください。

 



 

　録音が終了したら、[android](https://d.hatena.ne.jp/keyword/android)のファイルマネージャでダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ/usrを参照してください。

 



 

　録音したファイルがtimefree以下に見つかるとおもいます。



　以上で、インストールの確認は終了です。

６．その他
6.1 外部PCからの[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセス
外部から[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスをしない方は以下の操作は不要です。

 

[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスのためのパスワードを設定してください。

$ passwd
 

これで、4.1で取得したIP アドレスを使って、ＰＣ等から
[ssh](https://d.hatena.ne.jp/keyword/ssh) -p 8022 hogehoge@XXX.XXX.XXX.XXX
でアクセスできます。hogehogeは任意です。

[teraterm](https://d.hatena.ne.jp/keyword/teraterm)やRLoginを使用すると便利です。

 

PCが[Linux](https://d.hatena.ne.jp/keyword/Linux)でWARNINGが出て接続できないときはPCのホーム[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの.[ssh](https://d.hatena.ne.jp/keyword/ssh)/known_hostsを削除してみてください。

6.2 sftpによるファイル転送
　[ssh](https://d.hatena.ne.jp/keyword/ssh)によるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。

ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、[FileZilla](https://d.hatena.ne.jp/keyword/FileZilla)を使用します。

以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。



成功すると以下のような画面になります。



 

6.3 録音[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ（内部、[microSD](https://d.hatena.ne.jp/keyword/microSD)）の設定
　初期は[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リに設定されています。通常はそのまま変更する必要はありません。

 

rfriends3の画面で

設定 - 録音フォルダ

を選択し、録音データの格納場所を指定します。

 

1) [スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの場合
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/
tmpdir = ""

2) 外部[microSD](https://d.hatena.ne.jp/keyword/microSD)の場合
~/storage以下にmedia-1という[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リが存在しない場合は、termuxが[microSD](https://d.hatena.ne.jp/keyword/microSD)を認識していません。termux-setup-storageを再度実行してみてください。



usrdir = "/data/data/com.termux/files/home/storage/media-1/"
tmpdir = ""

 

実際の[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リは以下になります。

usrdir    :     /storage/1D15-8A5B/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

1D15-8A5B部分はそれぞれの環境で異なります。


ファイルマネージャで

/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

にアクセスすればデータが参照できます。



７．最後に
　以下はいわゆるお約束の記述です。

 

・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。

・このソフトはパケットを消費するため、[Wifi](https://d.hatena.ne.jp/keyword/Wifi)環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。

・劣化したバッテリの[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を使用すると火災の原因にもなります。

 

　より良いものにするために、バグ報告・改善提案等をお待ちしています。

では、素敵な[ラジオライフ](https://d.hatena.ne.jp/keyword/%A5%E9%A5%B8%A5%AA%A5%E9%A5%A4%A5%D5)を！

 

以上[余ったandroidスマホとTermuxでラジオ録音サーバを作ろう (14版)](https://rfriends.hatenablog.com/entry/2023/07/18/210107)[Termux](https://rfriends.hatenablog.com/archive/category/Termux) [ラジオ録音](https://rfriends.hatenablog.com/archive/category/%E3%83%A9%E3%82%B8%E3%82%AA%E9%8C%B2%E9%9F%B3) [android](https://rfriends.hatenablog.com/archive/category/android)
[編集](https://blog.hatena.ne.jp/rfriends/rfriends.hatenablog.com/edit?entry=820878482950859267)
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余った[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)/[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)でrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。

---------------------------------------------------------------

　インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。

---------------------------------------------------------------

　なお、これは以下の記事の改定版です。

[[Termux] 余ったandroidスマホでラジオ録音サーバを作ろう (四版)](https://rfriends.hatenablog.com/entry/2021/11/07/165614)

 



[１．準備](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%91%E6%BA%96%E5%82%99)
[２．Termuxのインストール ](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%92Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[1.1 Termuxのダウンロード](https://rfriends.hatenablog.com/entry/2023/07/18/210107#11-Termux%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
[1.2 Termuxのインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#12-Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[３．rfriends3のインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%93rfriends3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[3.1 Termuxの起動](https://rfriends.hatenablog.com/entry/2023/07/18/210107#31-Termux%E3%81%AE%E8%B5%B7%E5%8B%95)
[3.2 ツールおよびrfriends3をインストールする](https://rfriends.hatenablog.com/entry/2023/07/18/210107#32-%E3%83%84%E3%83%BC%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3rfriends3%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
[3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化](https://rfriends.hatenablog.com/entry/2023/07/18/210107#33-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9atd-crondsshdlighttpd%E3%81%8A%E3%82%88%E3%81%B3wake-lock%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)
[４．rfriends3の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%94rfriends3%E3%81%AE%E8%A8%AD%E5%AE%9A)
[4.1 rfriends3のWebサーバへのアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#41-rfriends3%E3%81%AEWeb%E3%82%B5%E3%83%BC%E3%83%90%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[4.2 rfriends3を最新にアップデート](https://rfriends.hatenablog.com/entry/2023/07/18/210107#42-rfriends3%E3%82%92%E6%9C%80%E6%96%B0%E3%81%AB%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
[4.3 デイリー処理の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#43-%E3%83%87%E3%82%A4%E3%83%AA%E3%83%BC%E5%87%A6%E7%90%86%E3%81%AE%E8%A8%AD%E5%AE%9A)
[５．確認テスト](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%95%E7%A2%BA%E8%AA%8D%E3%83%86%E3%82%B9%E3%83%88)
[６．その他](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%96%E3%81%9D%E3%81%AE%E4%BB%96)
[6.1 外部PCからのSSHアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#61-%E5%A4%96%E9%83%A8PC%E3%81%8B%E3%82%89%E3%81%AESSH%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[6.2 sftpによるファイル転送](https://rfriends.hatenablog.com/entry/2023/07/18/210107#62-sftp%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81)
[6.3 録音ディレクトリ（内部、microSD）の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#63-%E9%8C%B2%E9%9F%B3%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E9%83%A8microSD%E3%81%AE%E8%A8%AD%E5%AE%9A)
[1) スマホのダウンロードディレクトリの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#1-%E3%82%B9%E3%83%9E%E3%83%9B%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%A0%B4%E5%90%88)
[2) 外部microSDの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#2-%E5%A4%96%E9%83%A8microSD%E3%81%AE%E5%A0%B4%E5%90%88)
[７．最後に](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%97%E6%9C%80%E5%BE%8C%E3%81%AB)
初版：2021/01/19
改版：2025/01/09

１．準備
以下のものが必要になります。

[android](https://d.hatena.ne.jp/keyword/android)スマートホンまたは[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)(OS5.0以上)

androidOS5.0未満では動作しません。

 

以下のリンクよりインストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにダウンロードします。

https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh

 

２．Termuxのインストール 

1.1 Termuxのダウンロード

　以下のリンクより[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにtermuxをダウンロードしてください。

2024/06/21のバージョンは0.119.0-beta.1です。

 

[Github](https://d.hatena.ne.jp/keyword/Github)

https://github.com/termux/termux-app/releases

https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk

 

F-droid

https://f-droid.org/ja/packages/com.termux/

https://f-droid.org/repo/com.termux_1020.apk

1.2 Termuxのインストール
　ファイルマネージャを起動し、ダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。



上記のような画面が出たら、"詳細"を押して下さい。（[android](https://d.hatena.ne.jp/keyword/android)のバージョンにより画面は異なります）



さらに、"インストールする"を押してtermuxのインストールを行ってください。

以上でtermuxのインストールは完了です。

３．rfriends3のインストール
3.1 Termuxの起動
Termuxを起動してください。



これ以降は、Termux内での操作となります。



3.2 ツールおよびrfriends3をインストールする
1) まず、環境を最新にします。

$ termux-setup-storage
$ pkg update
$ pkg upgrade -y
$ pkg install git -y
2)  termux用のrfriends3インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を実行する。

以下の a) または b) の方法を実施してください。将来は b) に移行しますが、現在は a) のほうが安定しています。

 

a) 従来のやり方

$ cd ~/
$ [wget](https://d.hatena.ne.jp/keyword/wget) rfriends.s1009.[xrea](https://d.hatena.ne.jp/keyword/xrea).com/rftermux.sh
$ sh rftermux.sh 
 

b) [github](https://d.hatena.ne.jp/keyword/github)を経由したやり方

$ cd ~/storage/downloads/
$ sh t.sh
$ git clone https://github.com/rfriends/rfriends_termux.git
$ cd rfriends_termux
$ sh rfriends3_termux.sh 
 

3) 途中、以下のメッセージが出たら許可をタップしてください。



3) また、以下のメッセージが出たら、リターンキーを押してください。



4) インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

finished

が表示されます。

次にexitを入力して、termuxを一旦終了してください。

$ exit 
注）終了しないとサービスの有効化で失敗します。

3.3 サービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockの有効化
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockを有効化する。

 

$ cd
$ sh svenable.sh
 



上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。

 

また、ロック画面に以下のようなメッセージが表示されます。



wake-lockの有効化を行わないと、[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)がスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を再起動したときは再度確認が必要です。

 

[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

 

ブラウザで、http://xxx.xxx.xxx.xxx:8000/ にアクセスしてください。

 

が表示されます。上記アドレスをメモしてください。

以上でrfriends3のインストールは完了です。Webサーバ（[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）はすでに起動しています。

４．rfriends3の設定
4.1 rfriends3のWebサーバへのアクセス
　[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)自身または同一LAN に接続されたPC等から[WEBブラウザ](https://d.hatena.ne.jp/keyword/WEB%A5%D6%A5%E9%A5%A6%A5%B6)（[chrome](https://d.hatena.ne.jp/keyword/chrome),edge,[firefox](https://d.hatena.ne.jp/keyword/firefox)等）で上記でメモした

xxx.xxx.xxx.xxx:8000

と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。

 



4.2 rfriends3を最新にアップデート
ヘルプ - システム更新(SYS)

により、rfriends3を開発版（1.1.2-a03以上）にupdateする。

 



以降、バージョンによりメニュー番号が異なっている可能性があります。

4.3 デイリー処理の設定
設定 - 定期実行 - 登録

を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。

 



５．確認テスト
Timefree - 録音・聴取

で、１，２個試しに録音してみてください。

 



 

　録音が終了したら、[android](https://d.hatena.ne.jp/keyword/android)のファイルマネージャでダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ/usrを参照してください。

 



 

　録音したファイルがtimefree以下に見つかるとおもいます。



　以上で、インストールの確認は終了です。

６．その他
6.1 外部PCからの[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセス
外部から[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスをしない方は以下の操作は不要です。

 

[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスのためのパスワードを設定してください。

$ passwd
 

これで、4.1で取得したIP アドレスを使って、ＰＣ等から
[ssh](https://d.hatena.ne.jp/keyword/ssh) -p 8022 hogehoge@XXX.XXX.XXX.XXX
でアクセスできます。hogehogeは任意です。

[teraterm](https://d.hatena.ne.jp/keyword/teraterm)やRLoginを使用すると便利です。

 

PCが[Linux](https://d.hatena.ne.jp/keyword/Linux)でWARNINGが出て接続できないときはPCのホーム[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの.[ssh](https://d.hatena.ne.jp/keyword/ssh)/known_hostsを削除してみてください。

6.2 sftpによるファイル転送
　[ssh](https://d.hatena.ne.jp/keyword/ssh)によるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。

ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、[FileZilla](https://d.hatena.ne.jp/keyword/FileZilla)を使用します。

以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。



成功すると以下のような画面になります。



 

6.3 録音[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ（内部、[microSD](https://d.hatena.ne.jp/keyword/microSD)）の設定
　初期は[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リに設定されています。通常はそのまま変更する必要はありません。

 

rfriends3の画面で

設定 - 録音フォルダ

を選択し、録音データの格納場所を指定します。

 

1) [スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの場合
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/
tmpdir = ""

2) 外部[microSD](https://d.hatena.ne.jp/keyword/microSD)の場合
~/storage以下にmedia-1という[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リが存在しない場合は、termuxが[microSD](https://d.hatena.ne.jp/keyword/microSD)を認識していません。termux-setup-storageを再度実行してみてください。



usrdir = "/data/data/com.termux/files/home/storage/media-1/"
tmpdir = ""

 

実際の[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リは以下になります。

usrdir    :     /storage/1D15-8A5B/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

1D15-8A5B部分はそれぞれの環境で異なります。


ファイルマネージャで

/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

にアクセスすればデータが参照できます。



７．最後に
　以下はいわゆるお約束の記述です。

 

・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。

・このソフトはパケットを消費するため、[Wifi](https://d.hatena.ne.jp/keyword/Wifi)環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。

・劣化したバッテリの[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を使用すると火災の原因にもなります。

 

　より良いものにするために、バグ報告・改善提案等をお待ちしています。

では、素敵な[ラジオライフ](https://d.hatena.ne.jp/keyword/%A5%E9%A5%B8%A5%AA%A5%E9%A5%A4%A5%D5)を！

 

以上[余ったandroidスマホとTermuxでラジオ録音サーバを作ろう (14版)](https://rfriends.hatenablog.com/entry/2023/07/18/210107)[Termux](https://rfriends.hatenablog.com/archive/category/Termux) [ラジオ録音](https://rfriends.hatenablog.com/archive/category/%E3%83%A9%E3%82%B8%E3%82%AA%E9%8C%B2%E9%9F%B3) [android](https://rfriends.hatenablog.com/archive/category/android)
[編集](https://blog.hatena.ne.jp/rfriends/rfriends.hatenablog.com/edit?entry=820878482950859267)
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余った[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)/[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)でrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。

---------------------------------------------------------------

　インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。

---------------------------------------------------------------

　なお、これは以下の記事の改定版です。

[[Termux] 余ったandroidスマホでラジオ録音サーバを作ろう (四版)](https://rfriends.hatenablog.com/entry/2021/11/07/165614)

 



[１．準備](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%91%E6%BA%96%E5%82%99)
[２．Termuxのインストール ](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%92Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[1.1 Termuxのダウンロード](https://rfriends.hatenablog.com/entry/2023/07/18/210107#11-Termux%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
[1.2 Termuxのインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#12-Termux%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[３．rfriends3のインストール](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%93rfriends3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
[3.1 Termuxの起動](https://rfriends.hatenablog.com/entry/2023/07/18/210107#31-Termux%E3%81%AE%E8%B5%B7%E5%8B%95)
[3.2 ツールおよびrfriends3をインストールする](https://rfriends.hatenablog.com/entry/2023/07/18/210107#32-%E3%83%84%E3%83%BC%E3%83%AB%E3%81%8A%E3%82%88%E3%81%B3rfriends3%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
[3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化](https://rfriends.hatenablog.com/entry/2023/07/18/210107#33-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9atd-crondsshdlighttpd%E3%81%8A%E3%82%88%E3%81%B3wake-lock%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96)
[４．rfriends3の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%94rfriends3%E3%81%AE%E8%A8%AD%E5%AE%9A)
[4.1 rfriends3のWebサーバへのアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#41-rfriends3%E3%81%AEWeb%E3%82%B5%E3%83%BC%E3%83%90%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[4.2 rfriends3を最新にアップデート](https://rfriends.hatenablog.com/entry/2023/07/18/210107#42-rfriends3%E3%82%92%E6%9C%80%E6%96%B0%E3%81%AB%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)
[4.3 デイリー処理の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#43-%E3%83%87%E3%82%A4%E3%83%AA%E3%83%BC%E5%87%A6%E7%90%86%E3%81%AE%E8%A8%AD%E5%AE%9A)
[５．確認テスト](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%95%E7%A2%BA%E8%AA%8D%E3%83%86%E3%82%B9%E3%83%88)
[６．その他](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%96%E3%81%9D%E3%81%AE%E4%BB%96)
[6.1 外部PCからのSSHアクセス](https://rfriends.hatenablog.com/entry/2023/07/18/210107#61-%E5%A4%96%E9%83%A8PC%E3%81%8B%E3%82%89%E3%81%AESSH%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
[6.2 sftpによるファイル転送](https://rfriends.hatenablog.com/entry/2023/07/18/210107#62-sftp%E3%81%AB%E3%82%88%E3%82%8B%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81)
[6.3 録音ディレクトリ（内部、microSD）の設定](https://rfriends.hatenablog.com/entry/2023/07/18/210107#63-%E9%8C%B2%E9%9F%B3%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E5%86%85%E9%83%A8microSD%E3%81%AE%E8%A8%AD%E5%AE%9A)
[1) スマホのダウンロードディレクトリの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#1-%E3%82%B9%E3%83%9E%E3%83%9B%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%A0%B4%E5%90%88)
[2) 外部microSDの場合](https://rfriends.hatenablog.com/entry/2023/07/18/210107#2-%E5%A4%96%E9%83%A8microSD%E3%81%AE%E5%A0%B4%E5%90%88)
[７．最後に](https://rfriends.hatenablog.com/entry/2023/07/18/210107#%EF%BC%97%E6%9C%80%E5%BE%8C%E3%81%AB)
初版：2021/01/19
改版：2025/01/09

１．準備
以下のものが必要になります。

[android](https://d.hatena.ne.jp/keyword/android)スマートホンまたは[タブレット](https://d.hatena.ne.jp/keyword/%A5%BF%A5%D6%A5%EC%A5%C3%A5%C8)(OS5.0以上)

androidOS5.0未満では動作しません。

 

以下のリンクよりインストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにダウンロードします。

https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh

 

２．Termuxのインストール 

1.1 Termuxのダウンロード

　以下のリンクより[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにtermuxをダウンロードしてください。

2024/06/21のバージョンは0.119.0-beta.1です。

 

[Github](https://d.hatena.ne.jp/keyword/Github)

https://github.com/termux/termux-app/releases

https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk

 

F-droid

https://f-droid.org/ja/packages/com.termux/

https://f-droid.org/repo/com.termux_1020.apk

1.2 Termuxのインストール
　ファイルマネージャを起動し、ダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。



上記のような画面が出たら、"詳細"を押して下さい。（[android](https://d.hatena.ne.jp/keyword/android)のバージョンにより画面は異なります）



さらに、"インストールする"を押してtermuxのインストールを行ってください。

以上でtermuxのインストールは完了です。

３．rfriends3のインストール
3.1 Termuxの起動
Termuxを起動してください。



これ以降は、Termux内での操作となります。



3.2 ツールおよびrfriends3をインストールする
1) まず、環境を最新にします。

$ termux-setup-storage
$ pkg update
$ pkg upgrade -y
$ pkg install git -y
2)  termux用のrfriends3インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)を実行する。

以下の a) または b) の方法を実施してください。将来は b) に移行しますが、現在は a) のほうが安定しています。

 

a) 従来のやり方

$ cd ~/
$ [wget](https://d.hatena.ne.jp/keyword/wget) rfriends.s1009.[xrea](https://d.hatena.ne.jp/keyword/xrea).com/rftermux.sh
$ sh rftermux.sh 
 

b) [github](https://d.hatena.ne.jp/keyword/github)を経由したやり方

$ cd ~/storage/downloads/
$ sh t.sh
$ git clone https://github.com/rfriends/rfriends_termux.git
$ cd rfriends_termux
$ sh rfriends3_termux.sh 
 

3) 途中、以下のメッセージが出たら許可をタップしてください。



3) また、以下のメッセージが出たら、リターンキーを押してください。



4) インストール[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

finished

が表示されます。

次にexitを入力して、termuxを一旦終了してください。

$ exit 
注）終了しないとサービスの有効化で失敗します。

3.3 サービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockの有効化
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,[sshd](https://d.hatena.ne.jp/keyword/sshd),[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）およびwake-lockを有効化する。

 

$ cd
$ sh svenable.sh
 



上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。

 

また、ロック画面に以下のようなメッセージが表示されます。



wake-lockの有効化を行わないと、[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)がスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を再起動したときは再度確認が必要です。

 

[スクリプト](https://d.hatena.ne.jp/keyword/%A5%B9%A5%AF%A5%EA%A5%D7%A5%C8)が完了したら、

 

ブラウザで、http://xxx.xxx.xxx.xxx:8000/ にアクセスしてください。

 

が表示されます。上記アドレスをメモしてください。

以上でrfriends3のインストールは完了です。Webサーバ（[lighttpd](https://d.hatena.ne.jp/keyword/lighttpd)）はすでに起動しています。

４．rfriends3の設定
4.1 rfriends3のWebサーバへのアクセス
　[android](https://d.hatena.ne.jp/keyword/android)[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)自身または同一LAN に接続されたPC等から[WEBブラウザ](https://d.hatena.ne.jp/keyword/WEB%A5%D6%A5%E9%A5%A6%A5%B6)（[chrome](https://d.hatena.ne.jp/keyword/chrome),edge,[firefox](https://d.hatena.ne.jp/keyword/firefox)等）で上記でメモした

xxx.xxx.xxx.xxx:8000

と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。

 



4.2 rfriends3を最新にアップデート
ヘルプ - システム更新(SYS)

により、rfriends3を開発版（1.1.2-a03以上）にupdateする。

 



以降、バージョンによりメニュー番号が異なっている可能性があります。

4.3 デイリー処理の設定
設定 - 定期実行 - 登録

を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。

 



５．確認テスト
Timefree - 録音・聴取

で、１，２個試しに録音してみてください。

 



 

　録音が終了したら、[android](https://d.hatena.ne.jp/keyword/android)のファイルマネージャでダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ/usrを参照してください。

 



 

　録音したファイルがtimefree以下に見つかるとおもいます。



　以上で、インストールの確認は終了です。

６．その他
6.1 外部PCからの[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセス
外部から[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスをしない方は以下の操作は不要です。

 

[SSH](https://d.hatena.ne.jp/keyword/SSH)アクセスのためのパスワードを設定してください。

$ passwd
 

これで、4.1で取得したIP アドレスを使って、ＰＣ等から
[ssh](https://d.hatena.ne.jp/keyword/ssh) -p 8022 hogehoge@XXX.XXX.XXX.XXX
でアクセスできます。hogehogeは任意です。

[teraterm](https://d.hatena.ne.jp/keyword/teraterm)やRLoginを使用すると便利です。

 

PCが[Linux](https://d.hatena.ne.jp/keyword/Linux)でWARNINGが出て接続できないときはPCのホーム[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの.[ssh](https://d.hatena.ne.jp/keyword/ssh)/known_hostsを削除してみてください。

6.2 sftpによるファイル転送
　[ssh](https://d.hatena.ne.jp/keyword/ssh)によるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。

ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、[FileZilla](https://d.hatena.ne.jp/keyword/FileZilla)を使用します。

以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。



成功すると以下のような画面になります。



 

6.3 録音[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リ（内部、[microSD](https://d.hatena.ne.jp/keyword/microSD)）の設定
　初期は[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リに設定されています。通常はそのまま変更する必要はありません。

 

rfriends3の画面で

設定 - 録音フォルダ

を選択し、録音データの格納場所を指定します。

 

1) [スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)のダウンロード[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リの場合
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/
tmpdir = ""

2) 外部[microSD](https://d.hatena.ne.jp/keyword/microSD)の場合
~/storage以下にmedia-1という[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リが存在しない場合は、termuxが[microSD](https://d.hatena.ne.jp/keyword/microSD)を認識していません。termux-setup-storageを再度実行してみてください。



usrdir = "/data/data/com.termux/files/home/storage/media-1/"
tmpdir = ""

 

実際の[ディレクト](https://d.hatena.ne.jp/keyword/%A5%C7%A5%A3%A5%EC%A5%AF%A5%C8)リは以下になります。

usrdir    :     /storage/1D15-8A5B/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

1D15-8A5B部分はそれぞれの環境で異なります。


ファイルマネージャで

/[Android](https://d.hatena.ne.jp/keyword/Android)/media/com.termux/

にアクセスすればデータが参照できます。



７．最後に
　以下はいわゆるお約束の記述です。

 

・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。

・このソフトはパケットを消費するため、[Wifi](https://d.hatena.ne.jp/keyword/Wifi)環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。

・劣化したバッテリの[スマホ](https://d.hatena.ne.jp/keyword/%A5%B9%A5%DE%A5%DB)を使用すると火災の原因にもなります。

 

　より良いものにするために、バグ報告・改善提案等をお待ちしています。

では、素敵な[ラジオライフ](https://d.hatena.ne.jp/keyword/%A5%E9%A5%B8%A5%AA%A5%E9%A5%A4%A5%D5)を！

 

以上