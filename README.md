# レパートリー練習帳（オフライン版）

序盤レパートリーを自分のPGNから練習するWebアプリ。一度開けばネットなしで使える。
iPhoneではSafariで開いて「共有 → ホーム画面に追加」。

レパートリーと学習記録はその端末の中にだけ保存される（このリポジトリには入らない）。

## 素材

- 駒「メリダ」：Armando Hernandez Marroquin（GPLv2以降）。Lichess（lichess-org/lila）の public/piece/merida より
- 駒「スタンダード」：Colin M.L. Burnett（GPLv2以降）。Lichess（lichess-org/lila）の public/piece/cburnett より
- タクティクス問題：Lichess パズルデータベース（CC0）
- エンジン：Stockfish.js 18 lite single（GPLv3、https://github.com/nmrugg/stockfish.js 、元は Stockfish https://github.com/official-stockfish/Stockfish ）。sf/ フォルダ。sf_engine.js はこれをブラウザで使うための自作の部品

## PGNの `[StartPly "n"]`（章ごとの出題開始位置）

PGNの各章（1局）の見出しに `[StartPly "6"]` と書くと、その章は本線の最初の6手（白黒それぞれ1手と数える）を自動で進めた局面から出題する。

- `[SetUp "1"][FEN "..."]` の章は、そのFENの局面から数える。
- StartPly より前で分かれる変化は、これまでどおり出題する。自動で進めるのは本線の手だけ。
- 優先順位は、練習帳の「ゲームごとの設定」で手で決めた出題開始 → StartPly → 最初から。
- 数字でない値・本線の長さより大きい値は無視して、最初から練習する（画面にも表示される）。
