# ZIGNOS Official Site

ZIGNOS Project の公式サイト。Astro + Starlight の静的サイトで、GitHub Pages
(org ルート)に配信する。開発・運営は [Studio NØSa.](https://studio-nosa.live/)。

- 公開 URL: <https://zignos.studio-nosa.live/>
- リポジトリ名: `studio-nosa-tech/studio-nosa-tech.github.io`(**Public**)
- ドキュメント: `/docs/`(このリポジトリの `src/content/docs` が**正**)

## 開発

必要: Node.js 22.23 以上(npm 同梱)。

```bash
npm install
npm run dev       # http://localhost:4321/
npm run build     # dist/ に静的ファイルを生成
npm run preview   # ビルド結果をローカルで確認
```

画像(favicon / OGP)を作り直す場合:

```bash
node scripts/make-assets.mjs   # public/favicon.png, public/og.png
```

## 構成

```
astro.config.mjs          site / Starlight(sidebar, logo, locale)
src/
  assets/logo.png         ヘッダー・ヒーロー用ロゴ(透過)
  assets/wallpaper.webp   キービジュアル / OGP の元画像
  content/docs/docs/      公開ドキュメント(日本語・既定)
  content/docs/en/docs/   公開ドキュメント(英語・/en/)
  content/i18n/ja.json    Starlight UI の日本語上書き
  layouts/PageLayout.astro  ランディング等の共通レイアウト(lang=ja|en)
  pages/                  /, /what-is-zignos/, /download/, /about/, /news/, 404
  pages/en/               英語版のマーケティング / ニュースページ
  styles/site.css         ランディング系のデザイン
  styles/starlight.css    ドキュメントのブランド配色
public/                   favicon.png, og.png, wallpaper.png(壁紙配布用)
scripts/make-assets.mjs   favicon / OGP の生成
.github/workflows/deploy.yml  GitHub Pages へのビルド/デプロイ
```

## 翻訳

日本語が既定ロケール(`/`)、英語は `/en/`。Docs は
`src/content/docs/en/docs/` に日本語と同じパスで置き、マーケティングページは
`src/pages/en/` に置く。用語・リンクの規則は [`TRANSLATING.md`](TRANSLATING.md)
を参照。未翻訳の Docs ページは Starlight が日本語にフォールバックする。

## デプロイ(GitHub Pages)

Public リポジトリ `studio-nosa-tech/studio-nosa-tech.github.io`(org ルート Pages)
として公開済み。`main` に push すると `.github/workflows/deploy.yml` が
自動でビルド・デプロイする。Pages の Source は **GitHub Actions**。

初回セットアップの手順(再作成時):

1. `studio-nosa-tech` に **Public** リポジトリ
   `studio-nosa-tech.github.io` を作成する(org ルート Pages になる)
2. `main` を push する
3. リポジトリの **Settings → Pages → Build and deployment → Source** を
   **GitHub Actions** にする
4. Actions の `Deploy to GitHub Pages` が走り、
   `https://zignos.studio-nosa.live/` で公開される

独自ドメイン `zignos.studio-nosa.live` を **Settings → Pages → Custom domain**
に設定済み。DNS は Cloudflare の `zignos` CNAME → `studio-nosa-tech.github.io`
(DNS only)で、`public/CNAME` にも同じドメインを置いている。

## ドキュメントの方針

- 公開ドキュメントの**正はこのリポジトリ**。`src/content/docs/docs/` を編集する
- 初回は `zignos` リポジトリの `docs/` から次の 5 本を移行した:
  install / stage3 / design-pkg / design-system / roadmap
- 移行時に内部情報を除去している:
  - ビルド VM のホスト名・ユーザー名・初期パスワード
  - 非公開リポジトリ / 非公開 Release へのリンク
  - 公開していない `env.md`(開発環境・VM 運用)と `design-bootstrap.md` への参照
- `zignos` 側の `docs/` は今後、公開ドキュメントへのポインタに整理する

## ダウンロード(Coming soon)

stage3 の配布はまだ準備中。`src/pages/download.astro` は「準備中」表示にしてある。
公開時は次を行う:

1. このリポジトリの Releases に stage3(必要なら分割)と sha256 を添付
2. `download.astro` にダウンロードリンクとチェックサムを追加
3. `news/` にリリース告知を追加

## 注意

- このリポジトリは Public になる。秘密情報・内部ホスト名・認証情報を置かない
- 依存はビルド時のみ(`node_modules` はコミットしない)
