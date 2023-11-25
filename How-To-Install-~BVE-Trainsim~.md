# BVE Trainsim向けLocalServer インストール手順

前提として、AtsEXがインストールされている必要があります。AtsEXのインストール手順は、AtsEXのホームページをご確認ください。

## 1. ファイルダウンロード

TRViS.LocalServers.BveTs のファイルをダウンロードします。
本リポジトリのReleasesページより、`TRViS.LocalServers.BveTs.zip`、または `TRViS.LocalServers.BveTs.7z` をダウンロードしてください。
-> https://github.com/TetsuOtter/TRViS.LocalServers/releases/tag/bvets-v1.0.0

ダウンロードしたら、適当な場所に中身を展開してください。

- README.md
- LICENSE
- TRViS.LocalServers.BveTs.dll
- TRViS.LocalServers.BveTs.deps

以上4つのファイル・フォルダが入っていると思います。

## 2. AtsEXの拡張機能として導入

1. BVE実行ファイルがあるフォルダに移動し、そこにある `Input Devices` フォルダを開きます
2. 中に `AtsEx` フォルダ (ショートカット) があるので、それも開きます  
  (`AtsEx` ショートカットがなければ、AtsEXの導入ができていない可能性があります)
3. `Resources` フォルダの中に `Extensions` フォルダがあるので、そこに `TRViS.LocalServers.BveTs.dll` と `TRViS.LocalServers.BveTs.deps` を貼り付けます

## 3. BVE起動

この拡張機能を組み込んだ後初回の起動では、ファイアウォールの例外設定への追加を求めるポップアップが表示されます。

英語版ですが、Windows 11だとこんな感じで表示されます。

![Screenshot 2023-11-23 at 23 16 41](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/69519eed-ed9c-4424-bb87-c05428738350)

こちらのポップアップ、よくわからない方は **「パブリックネットワーク」 と 「プライベートネットワーク」 の両方にチェックが入っている** ことを確認したうえで、「許可」ボタンをクリックしてください。
この辺りの設定に詳しい方は、必要最小限で全然構いません。

## 4. 接続用QRコード表示

TRViSで時刻表ファイルを読み込むため、接続用のQRコードを表示します。

BVEで右クリックメニューを表示し、その真ん中らへんにある「TRViS用QRコードを表示」ボタンをクリックしてください。

![Screenshot 2023-11-25 at 3 00 40](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/458aaa63-d3de-4c0a-94c4-b15e2877ad26)

クリックすると、画像右のようにブラウザが立ち上がり、接続用のQRコードが表示されます。

## 5. TRViS起動

あらかじめTRViSをインストールした端末で、PCと同じネットワークに接続し、4の手順で表示したQRコードを読み取ります。

![IMG_0025](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/cbf28579-bc6f-48c2-ab59-359bce991eb8)

このスクショはiOS12.5.7での表示ですが、こんな感じで「TRViSで開く」みたいな表示が出るので、それをタップします。

TRViSが起動すると、接続先の確認と、ファイルサイズの確認が行われるので、いずれも問題なければOKを押してください。

## よくある質問

準備中
