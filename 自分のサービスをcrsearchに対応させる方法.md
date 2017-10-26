## ウィジェットを設置したい場合

[README](https://github.com/cpprefjp/crsearch/blob/master/README.md) と [browser.js](https://github.com/cpprefjp/crsearch/blob/master/js/browser.js) を参照。URLは適宜置き換えること。

必要なファイルは `dist/` 以下のもののみで、 `browser.*` 類はサンプル＆開発環境向けとして置いてあるので、必ずしも同一のものを置かなくても良い（これらは `dist/` 以下には生成されない）。

スクリプト自体には全面的にbabel-envを使っているので、ES2017+。ただしbabel-envとWebpackを使っているので、何も考えずビルド手順に従えばモダンブラウザでは何の依存関係もなく動く。

## プロバイダになりたい場合

1. Webサーバのルートに `crsearch.json` という名前でデータベースファイルを置く
2. `crsearch.js` を使っている検索プロバイダに自分のサーバを追加してもらうように要請する
