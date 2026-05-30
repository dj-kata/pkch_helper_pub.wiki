# 注意
- ツールの再配布はかたく禁じます。
- FullHD以上の解像度に対応したキャプチャボードが必須となります。
- ゲーム画面からポケモンの画像を取得するようになっていますが、色違いのアイコンもあるため全ポケモン登録できているわけではありません。
  - 認識用ファイルは起動時に最新化されます。
- ダメージ計算機能もまだ抜けが色々あるかと思いますがご容赦ください。
- 仮想カメラを使う場合はffmpeg.exeが必要ですが、ライセンスの都合上同梱していません。手動でインストールしてください。
- 技OCRはかなり重いです。高速化はもう少し検討しますが、PCスペック的に厳しい場合はoffにしてください。
- パーティにおけるポケモンの順番は合わせなくても良いように作ってはいますが、多分まだゲーム画面通りの順番で登録したほうが安全です。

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

## 2.2 アプリ側の初期設定設定
pkch_helperフォルダ内のpkch_helper.exeを起動する。

ファイル→OBS制御設定を開く。  
OBS連携設定が有効になっていることを確認し、ポート、パスワードの欄にOBS側と同じもの(2.1節)を入力する。  
<img width="310" alt="image" src="https://github.com/user-attachments/assets/82e22b83-9aff-42f3-b7de-a103543e7903" />

一度ダイアログ下部のOKをクリックする。再度```ファイル->OBS制御設定```を開く。  
取得元シーン、取得元ソースについて、2.1で作成したキャプチャボードが選択されるように設定し、ダイアログ下部のOKをクリックする。  
(この場合、シーン:ポケチャン対戦用、ソース:hdmiinput)  
<img width="306" alt="image" src="https://github.com/user-attachments/assets/5506d2c9-ef56-4d2b-921b-3f05a16ce380" />

画像保存ボタン(またはF6キー)を押して正しくキャプチャ画像が保存されていれば大丈夫です。  
以下のようにポケチャンのゲーム画面のみとなっていることを確認しておいてください。
<img width="1400" alt="20260525_011423_select" src="https://github.com/user-attachments/assets/8fdd55da-8738-4253-b03f-26189983e4bd" />

例えば以下のように、F6で保存される画像にゲーム画面以外のものが含まれているとコケやすいです。  
<img width="1400" alt="image" src="https://github.com/user-attachments/assets/4d3ec023-0486-4fdb-9607-73133c76c8a9" />

## 2.3 パーティ登録
自軍については手動での登録を行う必要があります。  
メニューバー内のパーティ登録より設定してください。
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/cd209504-8de4-4d2e-b0da-3195da37aad5" />

育成済みポケモンのテンプレートを保存して、そこから読み込むこともできます。  
また、タイプ相性タブでは攻撃時・防御時の相性一覧を確認することができます。  
<img width="962" alt="image" src="https://github.com/user-attachments/assets/9bad109d-80f4-427b-b16b-54e6576a9563" />

## 2.4 OBSオーバーレイの設定
```template\battle_overlay.html```または```template\battle_overlay_side_party.html```をOBSへドラッグ&ドロップする。  
前者は画面全体をゲーム画面とする場合のビューとなっています(バトル中のみパーティが表示される)。
後者は枠ありのビューとなっています。お好きなほうを使ってください。
<img width="1500" alt="image" src="https://github.com/user-attachments/assets/93a0a012-00c1-43e9-859d-a6bbfed50a2a" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/cd62f111-9eb4-4acd-a9e6-a23ac1a6c93a" />


## 2.5 その他設定
必要に応じて設定してください。  
対戦ログ保存をonにしておくと、後から各対戦のログをjsonファイルに出力することができます。  

技OCRを有効にすることで、各ターンの技のログも取得します。  
精度が完璧ではない点および負荷がかなり大きい点には注意しておきます。  
<img width="513" alt="image" src="https://github.com/user-attachments/assets/a2f639a3-c241-434c-a727-36d30d9db43b" />


また、ゲーム画面については仮想カメラ経由での取得もできます。  
(こちらのほうが低負荷だが、画面全体がゲーム画面となっている必要があるので注意。配信用途だと使いづらいかも。)  
仮想カメラを利用する場合は以下のように設定してください。
- ffmpeg.exeをダウンロードし、ffmpeg.exeのパスを指定
- 画像取得元を仮想カメラに設定
- OBS側で仮想カメラ開始のボタンをクリックする
- (自動制御機能を使わない場合、```OBS制御設定のOBS WebSocketを有効にする```のチェックは外しても大丈夫です)

# 3. 基本の使い方
(2.1~2.3の設定は完了している状態での、普段の使い方を示します。)  
pkch_helper.exeを起動し、画面上部のコンボボックスから使いたいパーティを選択します。  
あとはゲーム画面を取得して自動で処理されます。