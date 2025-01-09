余ったandroidスマホとTermuxでラジオ録音サーバを作ろう  
  
　WindowsPCをラジオ録音のために24時間稼働させるのはちょっと大変ですよね。そこで、 余ったandroidスマホ/タブレットでrfriendsを動かしてラジオ録音サーバにしようというものです。もちろん余ってないものでもいいのですが普段使いのものとは分けたほうがいいとおもいます。  
  
> [!IMPORTANT]
> インストール時にセキュリティ関連のアラームが表示されますが、基本は許可で進めてください。気になる方はインストールを中止してください。  
  
![20240730031653](https://github.com/user-attachments/assets/25805019-414e-4d84-9bfa-4ab47cd112d1)

初版：2021/01/19  
改版：2025/01/09  
  
## １．準備  
以下のものが必要になります。  
  
androidスマートホンまたはタブレット(OS5.0以上)  
  
androidOS5.0未満では動作しません。  
  
以下のリンクよりインストールスクリプトをスマホのダウンロードディレクトリにダウンロードしてください。  
  
https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.sh  
https://raw.githubusercontent.com/rfriends/rfriends_termux/main/t.zip 
[tmx.sh](attach:https://raw.githubusercontent.com/rfriends/rfriends_termux/main/tmx)
  
## ２．Termuxのインストール   
  
### 1.1 Termuxのダウンロード  
  
　以下のリンクよりスマホのダウンロードディレクトリにtermuxをダウンロードしてください。  
  
2024/06/21のバージョンは0.119.0-beta.1です。  
  
Github  
  ~~https://github.com/termux/termux-app/releases~~
  ~~https://github.com/termux/termux-app/releases/download/v0.119.0-beta.1/termux-app_v0.119.0-beta.1+apt-android-7-github-debug_universal.apk~~ 
  
F-droid  
  
https://f-droid.org/ja/packages/com.termux/  
  
https://f-droid.org/repo/com.termux_1020.apk  
  
### 1.2 Termuxのインストール  
  
　ファイルマネージャを起動し、ダウンロードディレクトリにあるcom.termux_1020.apkをタップしてtermuxをインストールしてください。  
  
![20240731170225](https://github.com/user-attachments/assets/8b2ea8c4-add9-47d8-9b68-bcfc2ee4e418)

上記のような画面が出たら、"詳細"を押して下さい。（androidのバージョンにより画面は異なります）  
  
![20240731170246](https://github.com/user-attachments/assets/d3dd3e75-d302-4bf9-9f56-fd04849a08c5)

さらに、"インストールする"を押してtermuxのインストールを行ってください。  
  
以上でtermuxのインストールは完了です。  
  
## ３．rfriends3のインストール  
  
### 3.1 Termuxの起動  
  
Termuxを起動してください。  
  
![20241117100049](https://github.com/user-attachments/assets/c0950249-21ee-48b2-9376-d877a6fc0f38)


これ以降は、Termux内での操作となります。  
  
![20240730031653](https://github.com/user-attachments/assets/244857da-26ec-44c2-b896-7c089f5d094d)

### 3.2 ツールおよびrfriends3をインストールする  
  
1) ダウンロードディレクトリにあるt.shを実行する。  
  
```
$ cd  
$ termux-setup-storage  
$ cd storage/downloads/  
$ sh t.sh  
```
  
2) 途中、以下のメッセージが出たら許可をタップしてください。  
  
  
![20241118095941](https://github.com/user-attachments/assets/f5e2d134-bb48-4659-a239-0364c11c0971)

  
3) また、以下のメッセージが出たら、リターンキーを押してください。  
  
![20241118100131](https://github.com/user-attachments/assets/f3e1945d-ffe0-4e57-ba1b-ffbd352702dd)

  
  
4) インストールスクリプトが完了したら、  
  
finished  
  
が表示されます。  
  
次にexitを入力して、termuxを一旦終了してください。  
  
```
$ exit   
```
注）終了しないとサービスの有効化で失敗します。  
  
### 3.3 サービス（atd, crond,sshd,lighttpd）およびwake-lockの有効化  
  
termuxを再度実行後、termux-sevicesを使用してサービス（atd, crond,sshd,lighttpd）およびwake-lockを有効化する。  
  
```
$ cd  
$ sh svenable.sh  
```
  
![20240731171233](https://github.com/user-attachments/assets/a3ab21b3-c792-4adc-ac87-2b65342cfcc5)

上記のような画面が出たら、"許可"(または"はい")を押してください。これにより予約録音ができるようになります。  
  
また、ロック画面に以下のようなメッセージが表示されます。  
![20241117094850](https://github.com/user-attachments/assets/f65bf20e-5bca-4b05-bdde-773547684306)
  
wake-lockの有効化を行わないと、スマホがスリープしたときにTermuxも停止してしまい録音が中断されます。ただし、有効化した場合は、ACアダプタに接続しての運用を行ってください。スマホを再起動したときは再度確認が必要です。  
  
スクリプトが完了したら、  
  
ブラウザで、http://xxx.xxx.xxx.xxx:8000 にアクセスしてください。  
  
が表示されます。上記アドレスをメモしてください。  
  
以上でrfriends3のインストールは完了です。Webサーバ（lighttpd）はすでに起動しています。  
  
## ４．rfriends3の設定  
  
### 4.1 rfriends3のWebサーバへのアクセス  
  
　androidスマホ自身または同一LAN に接続されたPC等からWEBブラウザ（chrome,edge,firefox等）で上記でメモした  
  
xxx.xxx.xxx.xxx:8000  
  
と入力し、以下のような画面が出たら成功です。ブックマークすると便利です。  
  
![20241117095011](https://github.com/user-attachments/assets/48dbca05-40eb-4652-94ac-13e382cb600a)

### 4.2 rfriends3を最新にアップデート  
  
ヘルプ - システム更新(SYS)  
  
により、rfriends3を開発版（1.1.2-a03以上）にupdateする。  
  
![20241117095042](https://github.com/user-attachments/assets/3abf2b86-ce7b-4f18-9ce5-3cced82a3197)

以降、バージョンによりメニュー番号が異なっている可能性があります。  
  
### 4.3 デイリー処理の設定  
  
設定 - 定期実行 - 登録  
  
を選択し、crontab登録をクリックします。これにより、指定した時刻に予約・録音ができるようになります。  
  
![20241117095113](https://github.com/user-attachments/assets/8e64e866-f6d5-4407-b9b5-618ba799286f)

## ５．確認テスト  
  
Timefree - 録音・聴取  
  
で、１，２個試しに録音してみてください。  
  
![20241117095132](https://github.com/user-attachments/assets/4aa70993-d93a-4e5f-8738-ca55ceadcd60)

　録音が終了したら、androidのファイルマネージャでダウンロードディレクトリ/usrを参照してください。  
![20241104045420](https://github.com/user-attachments/assets/98326b6f-d188-4f8a-b849-6193583e02c1)
  
　録音したファイルがtimefree以下に見つかるとおもいます。  
  
![20241104045528](https://github.com/user-attachments/assets/fe06c493-5077-4e96-bb9a-8ae8e8bdd7db)

　以上で、インストールの確認は終了です。  
  
## ６．その他  
  
### 6.1 外部PCからのSSHアクセス  
  
外部からSSHアクセスをしない方は以下の操作は不要です。  
  
SSHアクセスのためのパスワードを設定してください。  
  
```
$ passwd  
```
  
これで、4.1で取得したIP アドレスを使って、ＰＣ等から  
ssh -p 8022 hogehoge@XXX.XXX.XXX.XXX  
でアクセスできます。hogehogeは任意です。  
  
teratermやRLoginを使用すると便利です。  
  
PCがLinuxでWARNINGが出て接続できないときはPCのホームディレクトリの.ssh/known_hostsを削除してみてください。  
  
### 6.2 sftpによるファイル転送  
  
　sshによるアクセスができたらPCでsftpによるファイル転送に挑戦してみましょう。  
  
ファイル転送ソフトでsftpに対応しているソフトをインストールしてください。ここでは、FileZillaを使用します。  
  
以下のように設定してください。IP アドレスは4.1で取得したもの、ユーザ名は任意です。  
  
![20241112074558](https://github.com/user-attachments/assets/f06ae3d7-d030-4773-aa6d-bb76ef821b49)

成功すると以下のような画面になります。  
  
![20241112074821](https://github.com/user-attachments/assets/cdaa34a5-373d-40ab-9361-72c7532e9ee9)

### 6.3 録音ディレクトリ（内部、microSD）の設定  
  
　初期はスマホのダウンロードディレクトリに設定されています。通常はそのまま変更する必要はありません。  
  
rfriends3の画面で  
  
設定 - 録音フォルダ  
  
を選択し、録音データの格納場所を指定します。  
  
1) スマホのダウンロードディレクトリの場合  
  
```
usrdir=/data/data/com.termux/files/home/storage/downloads/usr/  
tmpdir = ""  
```
  
2) 外部microSDの場合  
  
~/storage以下にmedia-1というディレクトリが存在しない場合は、termuxがmicroSDを認識していません。termux-setup-storageを再度実行してみてください。  
  
![20241128070819](https://github.com/user-attachments/assets/87314d73-cc63-4d88-94d3-be314d6bdbbb)

```
usrdir = "/data/data/com.termux/files/home/storage/media-1/"  
tmpdir = ""  
```
  
実際のディレクトリは以下になります。  
  
![20241028065119](https://github.com/user-attachments/assets/d6e7deaf-27f8-4032-b116-dbadf777b231)

usrdir    :     /storage/1D15-8A5B/Android/media/com.termux/  
  
1D15-8A5B部分はそれぞれの環境で異なります。  
  
  
ファイルマネージャで  
  
/Android/media/com.termux/  
  
にアクセスすればデータが参照できます。  
  
  
  
## ７．最後に  
  
　以下はいわゆるお約束の記述です。  
  
・使用は自己責任にてお願いします。当方はいかなる責任も持ちません。 使用を中止したい場合はtermuxをアンインストールしてください。  
  
・このソフトはパケットを消費するため、Wifi環境下での使用をお勧めします。 2時間番組で約40MBになります。外出等で使用をいったん中止する場合は、Termuxをexitしてください。  
  
・劣化したバッテリのスマホを使用すると火災の原因にもなります。  
  
　より良いものにするために、バグ報告・改善提案等をお待ちしています。  
  
では、素敵なラジオライフを！  
  
以上  
