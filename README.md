# presen

reveal.jsを使ったテキストベースのプレゼン管理リポジトリ。

## セットアップ

### 前提条件

- Node.js 25以上

### インストール

```bash
npm install
```

## 使い方

### 開発サーバー起動（ホットリロードあり）

```bash
npm start
```

ブラウザで http://localhost:8000 を開く。

### スライドの操作

| キー | 動作 |
|------|------|
| `→` / `Space` | 次のスライド |
| `←` | 前のスライド |
| `↓` | 縦方向の次のスライド |
| `f` | フルスクリーン |
| `s` | スピーカーノート表示 |
| `o` | スライド一覧表示 |
| `Esc` | 一覧表示を閉じる |

## ディレクトリ構成

```
presen/
├── index.html        # メインのスライドファイル
├── package.json
└── node_modules/
    └── reveal.js/
```

## スライドの書き方

`index.html` の `<div class="slides">` 内に `<section>` タグでスライドを追加する。

### 基本構造

```html
<section>
  <h2>スライドタイトル</h2>
  <p>内容</p>
</section>
```

### 縦方向のスライド（サブスライド）

```html
<section>
  <section>親スライド</section>
  <section>子スライド（↓で移動）</section>
</section>
```

### コードブロック

```html
<section>
  <pre><code data-trim data-noescape>
const hello = "world";
console.log(hello);
  </code></pre>
</section>
```

### アニメーション（フラグメント）

```html
<section>
  <p class="fragment">最初に表示</p>
  <p class="fragment fade-in">次に表示</p>
  <p class="fragment highlight-red">その次に赤くなる</p>
</section>
```

### スピーカーノート

```html
<section>
  <h2>タイトル</h2>
  <aside class="notes">
    ここに話す内容のメモを書く。聴衆には見えない。
  </aside>
</section>
```

## テーマ変更

`index.html` の以下の行を変更する。

```html
<link rel="stylesheet" href="node_modules/reveal.js/dist/theme/black.css">
```

利用可能なテーマ: `black` / `white` / `league` / `beige` / `sky` / `night` / `serif` / `simple` / `solarized` / `moon` / `dracula`
