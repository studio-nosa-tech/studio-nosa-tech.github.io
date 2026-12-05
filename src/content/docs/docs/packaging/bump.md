---
title: バージョン更新 (zpkg bump)
description: update.conf と自動推論による上流検出、安全にレシピを更新する zpkg bump の使い方。
---

## 概要

`zpkg bump` は上流の新バージョンを検出し、レシピの `version` / `sources` /
`checksums` / `build` / `revision` をまとめて更新します。

検出方法は `update.conf` があればそれを優先し、無ければレシピの `version` と
単一の `sources` から自動推論します。GitHub の archive / release URL と、
版を含むファイル名の一覧 URL に対応します。全チャンネルの全レシピが
`--check` の対象です。`--check` はレシピを書き換えないため、まず全体の差分を
確認できます。

```sh
# 検出だけ(読み取り専用)
zpkg bump --check --all-channels
zpkg bump --check --channel testing curl mesa

# 明示バージョンで適用(update.conf が無くても使える)
zpkg bump hwdata 0.413 --channel stable --apply

# 上流検出で適用し、ビルドまで検証する
zpkg bump mesa --channel testing --apply --build

# コミット / PR(PR は --build と --yes が必須)
zpkg bump mesa --channel testing --apply --build --commit
zpkg bump mesa --channel testing --apply --build --pr --yes
```

## 全レシピを対象にした、開かれた更新の仕組み

`update.conf` が無いレシピも、`version` と `sources` から検出方法を組み立てる
ため、全チャンネルの全レシピが `--check` の対象になります。自動推論は次の形を
扱います。

- **GitHub archive** — `github.com/<owner>/<repo>/archive/refs/tags/<tag>...`
- **GitHub release** — `github.com/<owner>/<repo>/releases/download/<tag>/<asset>`
- **一覧 URL** — 版を含むファイル名、または `.../6.8.3/` のような版ディレクトリ
  (親ディレクトリの一覧を読みます)

メタパッケージ、複数ソース、コミット固定、独自形式のタグなど、推論できない
上流だけが `manual` と表示されます。`update.conf` を置けば自動検出に参加でき、
`TYPE=manual` なら明示的に除外できます。

これにより、レシピを追加する人も保守する人も同じ手順で更新候補を確認し、
PR を送れます。**誰でも開発に協力できるわかりやすい仕組み**です。

全件の `--check` では、一時的に到達できない上流を `error` として表示し、
残りのレシピの確認を続けます。特定のパッケージを指定したときは、その
パッケージの検出エラーで停止します。

## 全パッケージを一斉に適用

`--all-packages` を付けると、選択したチャンネルの全レシピを検出し、`--apply` で
更新可能なものをまとめて適用します。

```sh
# testing の全レシピを適用し、ビルドまで検証
zpkg bump --all-packages --channel testing --apply --build

# 全チャンネルを 1 ブランチ・1 PR にまとめる
zpkg bump --all-packages --all-channels --apply --build --pr --yes
```

- `manual` / `no-update` / `blocked` / `downgrade` / `error` のレシピは変更せず、
  一覧と `Summary` に残ります
- `--build` は depends / makedepends がインストール済みか先に確認します。不足が
  あるレシピは `blocked` になり、他は続行します。チェックはパッケージ単位で、
  ヘッダや実行ファイルの存在までは保証しません
- 1 つのレシピの検出・取得・検証に失敗しても他は続行します。適用前に失敗した
  ものは書き込まれません
- `--build` で 1 つでもビルドに失敗したら、そのバッチ全体をロールバックします
- `--pr` は適用した全レシピを 1 ブランチ・1 PR にまとめます(`--build` と
  `--yes` が必須)
- `--all-channels` は一括で PR を作るためのものです。マージはチャンネルごとに、
  unstable → testing → stable の検証順を守ってください

## 進捗表示

`--check` / `--apply` の間は stderr に `Checking` / `Preparing` / `Building` /
`Built` を表示します。端末では検出行をその場で更新し、パイプやログでは 1 行ずつ
残します。`--json` の計画 JSON は stdout のままなので、進捗と混ざりません。

## 安全装置

`bump` は「がばがば」にならないよう、検出と適用を分離しています。

1. `--check` は読み取り専用。`--apply` を明示したときだけ書き込む
2. 新しいソースを実際に取得して SHA-256 を計算する
3. 書き換え後のレシピを一時ディレクトリで再ロードして検証する
4. 複数レシピは「prepare → write → build」の順に処理し、失敗時は全ファイルを
   バックアップから戻す
5. `.git` があるツリーでは未コミット変更があると拒否する(`--force` で回避)
6. ダウングレードは既定で拒否(`--allow-downgrade`)、同一バージョンは
   `--accept-retag` を付けたときだけ checksums を再計算する
7. `--pr` は `--build` と `--yes` を要求し、PR を開くだけで自動マージしない
8. `SERIES` を外れた候補は拒否する(`--allow-series-change` で明示許可)

ビルドまで成功したレシピだけが「適用済み」になります。`--build` を付けた場合、
失敗すると書き込みもロールバックされます。

## 依存の最低バージョン検査

`--apply` は新しいソースの `configure.ac` / `CMakeLists.txt` / `meson.build`
から最低依存バージョンを抽出し、`depends` / `makedepends` にある依存が
recipe tree の版で満たせるか確認します。満たせない場合はレシピを書かずに
停止します。

```sh
zpkg bump libxslt 1.1.45 --channel testing --apply
# libxslt: upstream requires libxml2 >= 2.15.1 (configure.ac:407; tree: 2.13.9)

# 明示的に上書きする
zpkg bump libxslt 1.1.45 --channel testing --apply --ignore-requirements
```

明示パッケージなら、書き込みなしで同じ検査ができます。

```sh
zpkg bump --check --check-deps libxslt 1.1.45 --channel testing
```

- `pkgconfig.map`(recipe tree 直下)と zpkg の組み込み表でモジュール名を
  レシピ名に解決します。未対応モジュールは警告で、ブロックしません
- そのレシピの `depends` / `makedepends` に宣言されている依存だけを対象に
  するため、条件付き依存や無効化した機能の誤検知を抑えています
- 全件の `--check --all-channels` はソースを取得しません。深い検査は
  `--apply` と明示パッケージの `--check-deps` だけです
- 現時点では最低バージョンのみ。soname / ABI 変更は検出しません

## update.conf

自動推論を上書きしたいときに置きます。`KEY=VALUE` 形式で、`#` から始まる行は
コメントです。`TYPE` によって使うキーが変わります。

| TYPE | 必須 | 説明 |
|---|---|---|
| `github` | `REPO`, `TAG_REGEX` | GitHub Releases とタグを統合して検出。`PRERELEASE=1` で rc も候補にする |
| `kernel` | `SERIES` | kernel.org の `releases.json`。`SERIES=mainline` または `6.18` などの系列 |
| `url` | `URL`, `REGEX` | 一覧ページを正規表現で走査する。キャプチャ 1 つを版として使う |
| `self` | `ARCHIVE` | 自前アーカイブ。`--source` と明示バージョンが必要 |
| `manual` | — | 自動検出しない(同伴更新専用など) |

主なキー:

| キー | 意味 |
|---|---|
| `SERIES` | 版の接頭辞。上流がブランチを維持する場合に固定する |
| `PRERELEASE` | `1` で alpha / beta / rc を候補に含める(既定は除外) |
| `SOURCE_TEMPLATE` | ソース URL のテンプレート。`${VERSION}` `${TAG}` `${MAJOR}` `${MINOR}` `${SERIES}` `${NAME}` が使える |
| `SOURCE1`..`SOURCE16` | 複数ソース用。`SOURCE_TEMPLATE` とは併用不可 |
| `COMPANION` | 同じ版へ更新する同伴レシピ(例: `linux-headers`) |
| `BUILD_REWRITE` | ビルドスクリプト内の旧バージョン文字列を書き換える(既定 `1`) |

### 例

```ini
# testing/desktop/mesa/update.conf
TYPE=url
URL=https://archive.mesa3d.org/
REGEX=mesa-([0-9]+\.[0-9]+\.[0-9]+)\.tar\.xz
SOURCE_TEMPLATE=https://archive.mesa3d.org/mesa-${VERSION}.tar.xz
SERIES=26.3
```

```ini
# testing/core/linux/update.conf
TYPE=kernel
SERIES=7.3
SOURCE_TEMPLATE=https://cdn.kernel.org/pub/linux/kernel/v${MAJOR}.x/linux-${VERSION}.tar.xz
COMPANION=linux-headers
```

```ini
# testing/desktop/tessa/update.conf
TYPE=github
REPO=Keychrom/Tessa
TAG_REGEX=^v?([0-9]+\.[0-9]+\.[0-9]+)$
SOURCE_TEMPLATE=https://github.com/Keychrom/Tessa/archive/refs/tags/v${VERSION}.tar.gz
```

## チャンネルごとの方針

`SERIES` は上流がブランチを維持するパッケージだけに設定します。

- **linux** — stable は LTS 系列(`6.18`)、testing は `7.3`、unstable は
  `mainline` + `PRERELEASE=1`
- **mesa** — stable は `26.2`、testing / unstable は `26.3`。ブランチ内の
  パッチだけを拾う
- **curl / hwdata** — 最新版しか保守されないため `SERIES` を置かず、チャンネル
  ごとに適用時期を選ぶ

`--all-channels` は全チャンネルを検出しますが、適用はチャンネルを指定して
1 つずつ行うのが基本です。unstable → testing → stable の順に昇格させます。

## ビルドスクリプトの書き換え

多くのレシピは `cd "$ZPKG_SRC/foo-$ZPKG_VERSION"` のように環境変数を使いますが、
`cd "$ZPKG_SRC/foo-1.2.3"` と直書きしているものもあります。`bump` は旧バージョン
文字列を境界付きで置換し、`1.0` が `1.0.1` の一部を壊さないようにします。

書き換えできないハードコードを検出した場合はエラーで停止します。
`BUILD_REWRITE=0` または `--no-build-rewrite` で無効化できます。

`revision` は上流バージョンが変わった時点で削除します(チャンネル固有の改訂は
新しい版に引き継がない)。保持する場合は `--keep-revision` を付けます。

## CI と PR

`--check --json --exit-code` は更新があるとき終了コード 2 を返します。
`zignos-recipes` の `bump-check.yml` は毎日 `--check` を実行し、結果を
ジョブサマリと artifact に残します。GitHub ホステッドランナーではパッケージの
ビルドは行いません。

`--build` と `--pr` はビルド環境で実行してください。`--commit` は
`bump/<pkg>-<version>` ブランチにコミットし、`--pr --yes` はそのブランチを
push します。

### PR 用の git 作業ツリー

`--commit` / `--pr` はレシピツリーの `.git` と `origin` を使います。
`zpkg sync --git` は取得のために git を使いますが、インストール先には
`.zpkg-git` という commit 記録だけを残し、`.git` は置きません。そのため
`/usr/share/zignos/recipes` のような同期済みツリーでは `--pr` を実行できません。

PR を作るときは、GitHub から作業用に clone し、`--tree` で指定します。

```sh
git clone https://github.com/studio-nosa-tech/zignos-recipes /var/tmp/zignos-recipes
git -C /var/tmp/zignos-recipes status --short

zpkg bump --tree /var/tmp/zignos-recipes \
  --all-packages --all-channels --apply --build --pr --yes
```

- `/usr/share/zignos/recipes` はシステムが使うレシピツリー
- `/var/tmp/zignos-recipes` は PR 用の作業ツリー
- PR が merge されたら `zpkg sync --git` でシステム側を更新する

`zpkg sync --git` は commit が変わらないとツリーを置き換えません。失敗した
`--pr` の後に更新が残っている場合は、ツリーを退避してから再同期してください。

```sh
mv /usr/share/zignos/recipes /usr/share/zignos/recipes.bak
zpkg sync --git
rm -rf /usr/share/zignos/recipes.bak
```

### GitHub CLI がある場合 / ない場合

`--pr --yes` はブランチを push したうえで PR を作ります。PR の作り方は
`gh` の有無で変わります。

**GitHub CLI が入っている場合**

`gh` が PATH にあれば、push 後に `gh pr create` を実行して PR を作成します。
PR の本文にはチャンネル・パッケージ・ビルド結果が入ります。`gh` が失敗した
場合(未ログイン、権限不足など)は、ブランチは push 済みのまま compare URL を
表示します。

**入っていない場合**

ブランチの push までは行い、GitHub の compare URL を表示します。URL を開いて
Web UI から PR を作成してください。stage3 には既定で `gh` は入っていません。

**推奨: `github-cli` を入れてログインしてから実行する**

`zpkg install github-cli` で `gh` を導入し、一度 `gh auth login` で認証して
から `--pr --yes` を実行してください。PR 作成まで自動化でき、失敗時も原因が
分かりやすくなります。認証状態は `gh auth status` で確認できます。

```sh
zpkg install github-cli
gh auth login
zpkg bump --all-packages --channel testing --apply --build --pr --yes
```

`gh auth login` はブラウザまたはトークンで GitHub にログインします。CI では
`GH_TOKEN` / `GITHUB_TOKEN` を利用できます。

`--commit` が作るコミットは未署名です。`main` へ直接 push する場合は
`zignos-recipes` の `scripts/sign-recipes.sh` で署名してから push してください。
`--pr` のブランチは未署名のままで構いません(マージ後にメンテナが署名します)。

## 制限

- 自動推論できない上流(メタパッケージ、複数ソース、コミット固定、独自形式の
  タグなど)は `manual`。明示バージョンなら適用でき、`update.conf` で検出に参加できる
- GitHub API のレート制限(未認証 60 回/時)。CI では `GITHUB_TOKEN` を使う
- 上流の署名検証は行わない。取得したソースの SHA-256 を記録するだけ
- 依存関係の変更(soname 変更など)は検出しない。`--build` と実機確認で補う
- 自動マージはしない
