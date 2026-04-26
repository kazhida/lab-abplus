# ABplus研究所

Astro で構築した ABplus研究所のサイトです。  
トップページ、ブログ記事一覧、タグ一覧、タグ別一覧、個人情報保護方針ページを含みます。

## 動作環境

- Node.js `>= 22.12.0`
- npm

## セットアップ

```sh
npm install
```

## 開発コマンド

```sh
npm run dev
```

ローカル開発サーバーを `http://localhost:4321` で起動します。

```sh
npm run build
```

本番用の静的ファイルを `dist/` に出力します。

```sh
npm run preview
```

ビルド済みサイトをローカルで確認します。

## 主な構成

```text
src/
├── assets/images/          画像アセット
├── components/            共通 UI
│   └── BlogItem.astro     記事一覧カード
├── layouts/
│   ├── BaseLayout.astro
│   └── MarkdownPostLayout.astro
└── pages/
    ├── index.astro        トップページ
    ├── blog.astro         記事一覧
    ├── privacy.astro      個人情報保護方針
    ├── posts/*.md         ブログ記事
    └── tags/              タグ一覧・タグ別一覧
```

## 記事の追加

記事は `src/pages/posts/*.md` に Markdown で追加します。  
各記事は `MarkdownPostLayout.astro` を使う前提です。

### frontmatter 例

```md
---
layout: ../../layouts/MarkdownPostLayout.astro
title: '記事タイトル'
author: [経験に学ぶ愚者]
tags: ['keyboard', 'modulo']
image: assets/images/example-cover.jpg
date: '2026-04-26T00:00:00.000Z'
draft: false
excerpt: 記事の概要
---
```

### frontmatter の注意

- `image` は `assets/images/...` 形式で指定します
- 画像ファイル本体は `src/assets/images/` に配置します
- `tags` は配列で指定します
- `date` は ISO 8601 形式の文字列を想定しています

## 補足

- 記事ページ先頭には frontmatter の `image` を表示します
- 記事一覧カードではカバー画像、タイトル、タグ、日付を表示します
- タグは `/tags/[tag]/` へリンクします
