後々ReadMeに移す
設定資料：https://remix.run/docs/en/main/start/quickstart

- ビルド
  - `npx remix vite:build`
- アプリの実行
  - `npm run dev`
- ローカル URL
  - `http://localhost:3000`
- Vercel URL
  - `https://frontend-coding-test-cyan.vercel.app/`

# 初期設定

- ライブラリとかインストール
  - `npm install`
  - `npm install remix`（不要なはずだけど、remix パッケージが存在しない場合はインストール）

## 上手くいかない時
- モジュールのキャッシュをクリア
  - `npx vite --force`
- 依存関係を再インストールする
  - `rm -rf node_modules`
  - `rm package-lock.json`
  - `npm install`

## パッケージのインストール

- Recharts
  - `npm install recharts`