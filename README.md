---
docs: true
title: パチンコ物理ゲーム ハンズオン
---

# パチンコ物理ゲーム ハンズオン

Phaser 3 + Matter.js で「パチンコ物理ゲーム（アングリーバード風：鳥をパチンコで飛ばして構造物を崩し、標的を倒す）」を
少しずつ作っていく教材です。手を動かしてコードを組み立てながら進めます。

まずは白黒の図形だけで物理と操作を作り、次にゲームのルール（標的・残弾・スコア）を足し、
最後に画像や音で装飾していきます。

Phaser 本体は CDN（cdnjs）から読み込みます。

## その他のハンズオン

ほかのハンズオンは、まとめサイト **[ハンズ音頭](https://handsondo.dev/)** で探せます。

## 素材のライセンス

- 絵文字画像（🐦 鳥・🐷 ブタ・📦 箱）: [Twemoji](https://github.com/jdecked/twemoji) — グラフィックは CC-BY 4.0
- 効果音（発射・命中）: [Kenney Interface Sounds](https://kenney.nl) — CC0 1.0
- BGM: 本教材用に自作したループ曲 — CC0 1.0

## リポジトリの構成

- 教材: [`sections/`](./sections/) — 章（`sections/<NN-章>/`）と節（`sections/<NN-章>/<NN-節>/`）。各節の `example/` がその節を終えたときのゲームのコード
- サイト: [`site/`](./site/) — Astro + Starlight。`sections/` とこの README から GitHub Pages のサイトを作る
- 完成コード一覧: [`assets/examples/`](./assets/examples/) — 各節の `example/` と同じ完成コードを通し番号で並べたもの

サイトを手元で動かすとき:

```sh
cd site
pnpm install
pnpm run dev
```

`pnpm run build` で `site/dist/` に静的サイトを出力します。`main` への push で GitHub Actions（`.github/workflows/deploy-docs.yml`）が GitHub Pages にデプロイします。
