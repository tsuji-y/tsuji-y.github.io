# tsuji-y.github.io

辻村優毅の個人サイト。GitHub Pages のユーザーページとして `https://tsuji-y.github.io/` で公開する。素の HTML/CSS のみで構成され、ビルド工程はない（JavaScript もなし）。

## 構成

```
index.html              Home (EN)
research/index.html     Research (EN)
cv/index.html            CV (EN)
resources/index.html    Resources (EN)
ja/index.html            ホーム (JA)
ja/research/index.html  研究 (JA)
ja/cv/index.html        経歴 (JA)
ja/resources/index.html 神頼み (JA)
assets/style.css        共通スタイルシート（サイト全体で1枚のみ）
404.html                 404ページ
.nojekyll                 GitHub Pages の Jekyll 処理を無効化する空ファイル
.gitignore
README.md
```

英語ページと日本語ページは1対1で対応しており、各ページのヘッダーナビにある言語切替リンク（English / 日本語）で対応ページ同士を行き来できる。

## 更新方法

HTML ファイルを直接編集し、`git commit` → `git push` すれば GitHub Pages に反映される（ビルドコマンドは不要）。内部リンクはすべてルート絶対パス（`/research/` など）で書かれているため、サイトはドメイン直下に配置する前提。

ページを増減したときは `sitemap.xml` も更新すること（各ページの `<head>` にある canonical / hreflang タグも新ページに合わせて追加する）。`googled*.html` は Google Search Console の所有権確認ファイルなので削除しない。

## ローカルでの確認方法

リポジトリのルートで以下を実行する。

```
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開く。

## 写真・CV PDF の追加

- 顔写真: `index.html` と `ja/index.html` の `<h1>` 付近に `<!-- photo slot: ... -->` というコメントがあり、その指示どおりに `<img class="portrait" src="/assets/photo.jpg" alt="...">` を追加すればよい。`.portrait` の CSS は `assets/style.css` に用意済み（画像が無い間は何も表示されない）。
- CV の PDF: `cv/index.html` と `ja/cv/index.html` の末尾に `<!-- PDF CV link slot: ... -->` というコメントがある。PDF を `assets/cv.pdf` として配置し、コメント内のリンクをコメントアウト解除すればよい。
