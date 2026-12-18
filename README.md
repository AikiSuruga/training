# ベースボール・チャレンジ（PWA版）

中学1年生の野球少年向け体力トレーニング管理アプリです。  
GitHub Pages にそのままアップロードして、スマホの「ホーム画面に追加」でアプリとして使えます。

## ファイル構成
- `index.html` : アプリ本体（PWA対応済み）
- `manifest.webmanifest` : アプリ情報・アイコン設定
- `sw.js` : オフラインキャッシュ用 Service Worker
- `icons/` : アプリアイコン一式（180 / 192 / 512 / maskable-512）

## GitHub Pages で公開する手順
1. GitHub で新しいリポジトリ（例：`baseball-challenge`）を作成（Public）。
2. このフォルダ内のファイルをすべてリポジトリの直下にアップロードして Commit。
3. リポジトリの **Settings → Pages** を開く。
4. **Source** を `Deploy from a branch`、**Branch** を `main` / `(root)` に設定して **Save**。
5. 数分後に表示される URL（`https://ユーザー名.github.io/baseball-challenge/`）をスマホで開く。
6. Safari（iPhone）は「共有 → ホーム画面に追加」、Chrome（Android）は「メニュー → アプリをインストール」で完了！
