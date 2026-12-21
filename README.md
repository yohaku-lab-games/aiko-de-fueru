# あいこで、ふえる。

スマホのフリック操作・PC対応の1人用じゃんけんブラウザゲーム（単一HTML・外部依存なし）。

## 同梱ファイル
- `index.html` — ゲーム本体（リアルな手の切り抜き画像・Web Audio SE・TOP5ローカルランキング・16:9 X共有カード生成すべて内蔵）
- `ogp.png` — X / SNSシェア用OGP画像（1200×630）

## GitHub Pages 公開手順（Antigravity 引き継ぎ用）
1. このフォルダの中身（`index.html`, `ogp.png`, `README.md`）をリポジトリのルートに配置します。
2. `index.html` 内の `og:image` と `twitter:image` の `content="./ogp.png"` を、公開予定の絶対URL（例: `https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png`）に書き換えます（Xのクローラーは絶対URLが必要なため）。
3. `git add . && git commit -m "Initial release: あいこで、ふえる。" && git push` でGitHubへプッシュします。
4. GitHubリポジトリの **Settings → Pages → Source: Deploy from a branch (`main` / `root`)** を有効にして公開完了です。

---
制作：余白ラボ (@yohakulabo_ai)
