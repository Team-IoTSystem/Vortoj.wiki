# install.sh 概要
## テスト用環境
<b>User</b> : pi (~愚か~)<br>
<b>OS</b> : Raspbian Stretch Nov.2017<br>
Raspberry Pi3 model B にOSをインストールした後に以下を実行する.

## インストールの流れ
1. githubからinstall.shを取得する.<br>
```wget https://raw.githubusercontent.com/Team-IoTsystem/Vortoj/master/install.sh```
2. install.shの12~14行目について, 使用する環境に応じて変更する.<br>
```
初期IPアドレス：192.168.1.111
アクセスポイント名：Miagete-goLAN
アクセスポイントパスワード：yorunohoshiwo
```
3. 取得したinstall.shに実行権限を与える.<br>
```chmod u+x install.sh```
4. install.shを実行してインストールを開始する.<br>
```sudo -E ./install.sh```
5. 処理が終わり再起動されるまで待つ.<br>
6. MySQLの設定 (install.sh未対応)<br>
6-1.