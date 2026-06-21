# 単語帳アプリ

GitHub Pages でそのまま公開できる単語帳アプリです。

## ファイル構成

```
index.html   ← システム本体（UI・ロジック）。普段は触らなくてOK
cards.js     ← カードデータ。更新するのはほぼこのファイルだけ
```

## カードを追加・編集する方法

`cards.js` を開いて、配列に1行追加するだけです。

```js
{ subject:"数学", unit:"微分", q:"xⁿの微分は？", a:"nxⁿ⁻¹" },
```

- `subject` … 大カテゴリ（教科）。新しい名前を書けば自動でタブが増えます。
- `unit` … 小カテゴリ（単元）。同様に自動でタブが増えます。
- `q` / `a` … 問題と答え。

既存カードを直したいときは、該当行の `q` か `a` の文字列を書き換えるだけです。
`index.html` 側の編集は基本的に不要です。

## GitHub Pages へのデプロイ手順

1. このリポジトリ（`index.html` と `cards.js`）を GitHub にプッシュ
2. リポジトリの Settings → Pages → Source を `main` ブランチ / ルートに設定
3. 数分後に `https://ユーザー名.github.io/リポジトリ名/` でアクセス可能に

## アップデートの流れ

1. `cards.js` をローカルで編集
2. `git add cards.js && git commit -m "カード追加" && git push`
3. 数十秒〜数分でGitHub Pages側にも反映される

## スマホでアプリ化する

公開後、ChromeでURLを開いて「ホーム画面に追加」すればアプリのように使えます。

アイコンを設定したい場合は、`icon.png`（推奨180x180px程度）をリポジトリに置き、
`index.html` の `<head>` 内にあるコメントアウトされたこの行を有効にしてください。

```html
<link rel="apple-touch-icon" href="icon.png">
```
