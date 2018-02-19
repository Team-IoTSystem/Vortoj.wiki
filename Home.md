# Welcome to Vortoj !
\~SecHack365が生み出した~画期的な~IoT管理システム\~

Vortojの使い方や導入方法をお探しの方は, こちらのWikiをご覧ください.

## Vortoj
IoTデバイスを取り扱う, あなたのソリューションです.<br>

SecHack365プロジェクトで制作され, OSSとして提供しています.

## What's "Vortoj" ?
```Vortoj``` とは, Esperanto語で```言の葉```という意味の言葉です.<br>

私たちの持っているIoTデバイスをつなげ, 情報を伝え続けていくという気持ちが込められています.

## About
### Vortoj-PacketFilter
packetをキャプチャするモジュールです. 実行して起動することで,<br>ブリッジに接続されたIoTデバイスのpacketを集めるはたらきをします.<br>

集められたpacketは, Mysqlによって管理されたDBに格納され,<br>プロセス間通信を行いパケットデータを後述するWebAPIサーバに送ります.

### Vortoj-APIServer
mysqlからpacketデータを引き取って, WebAPIを通じて提供します.

### Vortoj-StreamingAPIServer
UnixdomainSocketのプロセス間通信でpacketデータをやり取りし, WebSocket通信を通じて提供します.

### install.sh
一連の基盤システムを, Raspberry Piへ導入するための手助けをします.