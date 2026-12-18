# AI楽曲マスタリング（PWA版）

AIで作った曲を、EQ・コンプ・リミッター・音圧（LUFS）までブラウザ内で仕上げるWebアプリです。
音源は端末の中だけで処理され、外部には送信されません。一度開けばオフラインでも動きます。

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| index.html | アプリ本体 |
| manifest.webmanifest | ホーム画面に追加したときの名前・アイコン設定 |
| sw.js | オフライン用キャッシュ（Service Worker） |
| lame.min.js | MP3書き出し用エンコーダ（lamejs 1.2.1、LGPL） |
| LICENSE-lamejs.txt | lamejs のライセンス |
| icons/ | アプリアイコン |
| .nojekyll | GitHub Pages の自動変換を止める空ファイル |

## 更新するとき

ファイルを差し替えたら、sw.js の 1 行目付近にある `VERSION = 'aim-v1'` を `aim-v2` のように上げてください。
上げないと、iPhone に古い版がキャッシュとして残ることがあります。
