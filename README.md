# Keeki factory website

Keeki factory の公式サイト用、GitHub Pages対応の静的サイトです。

## ファイル構成

- `index.html` — ページ本文
- `styles.css` — デザイン・レスポンシブ対応
- `script.js` — モバイルメニュー・コピーライト年表示
- `assets/mascot-sketch.jpg` — 提供いただいたキャラクター画像

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成します（例: `keeki-factory`）。
2. このフォルダ内のファイルと `assets` フォルダを、リポジトリのルートにアップロードします。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment** の Source を `Deploy from a branch` にします。
5. Branch を `main`、フォルダを `/ (root)` にして Save を押します。
6. 数分後、表示された `https://<ユーザー名>.github.io/keeki-factory/` で公開されます。

## 公開前に編集するところ

- アプリのURLが決まったら、`index.html` の各アプリカードにリンクを追加してください。現在は未提供のURLを推測せず、「リンク準備中」と表示しています。
- お問い合わせ先が決まったら、`mailto:hello@keeki-factory.example` を実際のメールアドレスに変更してください。
- Meigen / Loadmap のプラットフォームや詳細が確定したら、各カードの内容を更新してください。

## ローカルで確認

`index.html` をブラウザで開けば表示できます。Google Fontsを読み込むため、フォントの反映にはインターネット接続が必要です。接続できない場合は端末標準の明朝体にフォールバックします。
