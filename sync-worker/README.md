# 同期サーバー（Cloudflare Worker）の設定

練習帳の端末間同期に使う小さなサーバーです。無料の範囲で動きます。

1. Cloudflare にログインし、左のメニューから「Storage & Databases」→「KV」で Namespace を1つ作る（名前は何でも可）。
2. 「Workers & Pages」→「Create」→「Hello World」から Worker を作り、「Edit code」で中身を `worker.js` の内容に置き換えて Deploy する。
3. 作った Worker の「Settings」→「Bindings」で KV Namespace を追加する。Variable name は `STORE`、Namespace は手順1で作ったもの。
4. 同じ「Settings」→「Variables and Secrets」で、Type を Secret にして `SYNC_TOKEN` を追加し、合言葉（長めのランダムな文字列）を入れる。
5. Worker の URL（`https://〇〇.workers.dev`）と合言葉を、各端末の練習帳「レパートリー」タブ →「端末間の同期」に入れる。
