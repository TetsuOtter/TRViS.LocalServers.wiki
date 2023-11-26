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
3. `1.0` フォルダの中に `Extensions` フォルダがあるので、その `Extensions` フォルダの中に `TRViS.LocalServers.BveTs.dll` と `TRViS.LocalServers.BveTs.deps` を貼り付けます
4. 貼り付けた `TRViS.LocalServers.BveTs.dll` と `TRViS.LocalServers.BveTs.deps` について、プロパティを開いて「ブロックの解除」を選択してください。  
   ブロック解除の詳細は、こちらのサイトをご覧ください -> https://atmarkit.itmedia.co.jp/ait/articles/1603/11/news050.html

ファイルを配置すると、Extensionsフォルダはこんな感じになっているかと思います。
![Screenshot 2023-11-26 at 1 21 49](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/f0509da6-f4a9-4264-9884-7b5ea3aaa4ff)

## 3. BVE起動

この拡張機能を組み込んだ後初回の起動では、ファイアウォールの例外設定への追加を求めるポップアップが表示されます。

英語版ですが、Windows 11だとこんな感じで表示されます。

<img width="909" alt="Screenshot 2023-11-23 at 23 16 41" src="https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/c8451a18-7805-453b-ac53-badc368972bc">

こちらのポップアップ、よくわからない方は **「パブリックネットワーク」 と 「プライベートネットワーク」 の両方にチェックが入っている** ことを確認したうえで、「許可」ボタンをクリックしてください。
この辺りの設定に詳しい方は、必要最小限で全然構いません。

## 4. 接続用QRコード表示

TRViSで時刻表ファイルを読み込むため、接続用のQRコードを表示します。

BVEで右クリックメニューを表示し、その真ん中らへんにある「TRViS用QRコードを表示」ボタンをクリックしてください。

![Screenshot 2023-11-25 at 3 00 40](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/b732fc50-4ca1-4ab4-a5c0-f8a9abcdbc35)

クリックすると、画像右のようにブラウザが立ち上がり、接続用のQRコードが表示されます。

## 5. TRViS起動

あらかじめTRViSをインストールした端末で、PCと同じネットワークに接続し、4の手順で表示したQRコードを読み取ります。

![IMG_0025](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/8d4f4283-6791-41ef-826b-8aad248616b3)

このスクショはiOS12.5.7での表示ですが、こんな感じで「TRViSで開く」みたいな表示が出るので、それをタップします。

TRViSが起動すると、接続先の確認と、ファイルサイズの確認が行われるので、いずれも問題なければOKを押してください。

## よくある質問

### ファイルまたはアセンブリ...依存関係の1つを読み込めませんでした。操作はサポートされません...

DLしたファイル (`TRViS.LocalServers.BveTs.dll` と `TRViS.LocalServers.BveTs.deps`) のブロック解除をお願いします 🙇 
こちらのサイトが参考になります→ https://atmarkit.itmedia.co.jp/ait/articles/1603/11/news050.html

### Resourcesフォルダの中のExtensionsフォルダに配置してもうまくいかない！

申し訳ありません🙇🙇🙇  
説明を間違えておりまして、11/26(日)の1時頃にこのページの説明も更新しました。

正しくは、`Resources` フォルダではなく `1.0` フォルダの中の…になります。
![Screenshot 2023-11-26 at 1 21 49](https://github.com/TetsuOtter/TRViS.LocalServers/assets/31824852/f0509da6-f4a9-4264-9884-7b5ea3aaa4ff)
