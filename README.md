# 好奇心の標本箱

ふと興味を持ったことを、AIのClaudeと対話しながら、触って遊べる小さなコンテンツにしています。

## 構成

```
index.html        一覧ページ（works.js から自動でカードを作る）
work.html         作品ページ（work.html#作品id で表示）
style.css         見た目
works.js          作品リスト ← 作品を増やすときはここに1件足す
works/<id>/       作品ごとのフォルダ
  index.html      作品本体（アーティファクトのHTML）
  thumb.jpg       サムネイル（4:3）
```

## 作品の増やし方

1. `works/<id>/` フォルダを作り、アーティファクトのHTMLを `index.html` として置く
2. サムネイルを `thumb.jpg`（4:3）として置く
3. `works.js` に1件追加する（verb は 眺める / つくる / 遊ぶ / しらべる のどれか）

Claudeに「このアーティファクトを標本箱に追加して」と頼めば、1〜3をまとめて行えます。
