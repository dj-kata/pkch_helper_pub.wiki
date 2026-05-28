# 動作環境
下記の環境で確認しています。
```
OS: Windows11 64bit(25H2)
CPU: Intel系(i7-12700F)
GPU: NVIDIA系(RTX5060)
ウイルス対策ソフト: Windows Defender
OBS: 32.0.1
ゲーム本体: Nintendo Switch 2
キャプチャボード: Live Gamer EXTREME 3 GC551G2
```

注意点
- OBS28.0以降でないと動きません。
- 32bitOSでは動作しません。
- 月間ノーツ数の加算機能はプレー設定(Start->E2)の「判定の数リアルタイム表示」を有効にしないと動きません。
- INFINITAS用PCから配信用PCにキャプチャボード経由で映像を送る構成では動きません。

# 1. ダウンロードとインストール
pkch_helperの[最新版のzip](https://github.com/dj-kata/pkch_helper_pub/releases/latest/download/pkch_helper.zip)をダウンロードし、好きなフォルダに解凍する。  
OneDriveで管理されているフォルダ(デスクトップ等)では同梱ファイルがロールバックされる等の問題が起きやすいため、  
OneDriveを無効化するか、Dドライブ内などのOneDriveに干渉されないフォルダへインストールすることを推奨します。

[OBSのインストール](https://obsproject.com/ja/download)も行っておいてください。

最近のOBSのバージョンでは標準搭載されているはずですが、  
ツール内に```WebSocketサーバー設定```の項目がない場合は
[OBSwebsocket](https://github.com/obsproject/obs-websocket/releases)をインストールしておいてください。  
アルファ版は不安定らしいので非推奨です。  
～～Windows-Installer.exeと書いてあるファイルをダウンロードして実行します。  
インストール後にOBSを再起動すると、メニューバー内ツールの中に**obs-websocket設定**が出てきます。

# 2. 初期設定
## 2.1 OBS側の設定
OBS側で```ツール->WebSocketサーバ設定```を開き、以下の状態にする。
- ```WebSocketサーバーを有効する```にチェックする
- サーバーポート番号(デフォルト:4444)、パスワードを設定する。ポート番号とパスワードはpkch_helperに入力するため、控えておくこと。

pkch_helperとの連携でしか使わないので、普段使わない長いパスワードにしておくのが良いと思います。

<img width="667" alt="image" src="https://github.com/user-attachments/assets/2e24b115-962b-4970-90ed-7a23cdacd468" />

また、キャプチャボード経由でゲーム画面をキャプチャするためのソースを用意しておく。  
ソース一覧の下部にある+をクリックして```映像キャプチャデバイス```を選択し、好きな名前をつけてOKをクリックする。(ここではhdmiinputと設定した)  
<img width="999" alt="image" src="https://github.com/user-attachments/assets/3191157b-23b9-4887-8733-eeb38142ae26" />  
<img width="914" alt="image" src="https://github.com/user-attachments/assets/d99dc89c-9319-456a-a9fd-3562d9debd48" />

## 2.2 打鍵カウンタの設定
inf_daken_counter内のnotes_counter.exeを起動する。

ファイル→OBS制御設定を開く。  
ポート、パスワードの欄にOBS側と同じもの(2.1節)を入力する。
<img width="1111" height="164" alt="image" src="https://github.com/user-attachments/assets/e9c73473-3437-4f23-be56-16d95ae70eee" />

一度ダイアログ下部のOKをクリックする。  
メイン画面のOBS接続状態が```監視対象ソース未設定```となるので、再度```ファイル->OBS制御設定```を開く。

```新しい制御設定を追加```のセクションにて、以下のように選択する。
- アクションは```監視対象ソース指定```を、
- 対象シーンはゲーム画面を置いているシーン名を選択する。(ここでは```打鍵カウンタのテスト```を選択)
- 対象ソースはINFINITASの画面キャプチャに使うものを選択する。(ここでは```INFINITAS```を選択)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/8230b5cf-4321-40ad-a31e-ef1ed36f19a1" />  

選択できたら```設定を追加```をクリックする。  
監視対象ソースの部分に設定したソース名が表示されることを確認し、ダイアログ下部のOKをクリックする。  
<img width="261" alt="image" src="https://github.com/user-attachments/assets/07a9b4e8-69aa-4980-9ce8-64ae1cecb6e0" />  

メイン画面に接続中と表示されればOK。  
<img width="569" height="420" alt="image" src="https://github.com/user-attachments/assets/53d2bc62-d259-41b1-9976-d0d04c750c8c" />
