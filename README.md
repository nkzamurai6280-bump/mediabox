# Mediabox PWA

## 起動
このフォルダを HTTPS 対応の静的ホスティング（GitHub Pages、Netlify など）に配置してください。PWAのインストールとService WorkerはHTTPS（またはlocalhost）で動作します。

ローカル確認は、このフォルダで `python3 -m http.server 8000` を実行し、`http://localhost:8000` を開きます。

## 仕様
- 登録したURL一覧をブラウザの localStorage に保存
- PWAシェルをService Workerでキャッシュ
- 直接動画ファイルURLはブラウザのダウンロード操作に渡す
- CORSを許可した直接動画URLはCache Storageへの保存を試行
- YouTube / ニコニコ動画のページURLはページを開くリンクとして登録

## 制限
YouTube・ニコニコ動画のページURLから動画データを抽出したり、ログイン制限・DRM・アクセス制御を回避したりする機能はありません。各サービスの公式機能、または権利者がダウンロードを許可した直接ファイルURLを利用してください。
大容量ファイルのCache Storage保存はブラウザの容量制限・CORS設定に依存します。確実な端末保存には「端末に保存」を利用してください。
