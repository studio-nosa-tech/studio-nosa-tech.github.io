---
title: Project Z-Anchor — 純粋関数型アーキテクチャ(構想)
description: ZIGNOS を「入力からシステム全体を再構成できるディストリ」へ移行する Project Z-Anchor の構想。宣言型レシピ、不変ストア、明示的な依存、ハッシュ管理、世代切替。
---

:::caution[検討中]
このページは **2026-12-07 時点の計画**です。実装は未着手で、レシピ言語と
設定言語はまだ決まっていません。現行の ZIGNOS(2026.12.06)は従来どおり
zpkg でパッケージを管理します。
:::

ZIGNOS を、パッケージを `/usr` へ書き込むディストリから、
**入力からシステム全体を再構成できるディストリ**へ移行する構想です。
この構想を **Project Z-Anchor** と呼びます。

## 基本設計思想

| 原則 | 設計 |
|---|---|
| ビルド | 原則としてソースからビルド |
| 純粋性 | ビルドは宣言された入力のみに依存 |
| 再現性 | 同一入力から同一成果物を目指す |
| パッケージ | 不変・ハッシュベース |
| 依存関係 | 完全に明示 |
| システム管理 | 宣言的 |
| 更新 | 世代単位でアトミックに切り替え |
| ロールバック | 旧世代を保持 |
| ビルド環境 | サンドボックスで隔離 |

ビルドは関数として扱います。

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

## アーキテクチャ

```
ZIGNOS SYSTEM           Declarative Operating System Configuration
        │
        ├── ZPKG          Functional Package Manager
        ├── ZIGNOS MENU   Package Definitions & Repository
        ├── ZIGNOS BUILD  Build Execution Engine
        └── ZIGNOS SOLVER Dependency & Build Graph
        │
        ▼
ZIGNOS STORE            Content-addressed Immutable Package Store
        │
        ▼
ZIGNOS GENERATIONS      System Profiles / Atomic Switching / Rollback
        │
        ▼
ZIGNOS LINUX SYSTEM     Kernel / Init / Services / Applications
```

| コンポーネント | 役割 |
|---|---|
| ZIGNOS SYSTEM | OS 全体の宣言的設定 |
| ZPKG | パッケージ管理のフロントエンド |
| ZIGNOS MENU | パッケージ定義・レシピ管理 |
| ZIGNOS BUILD | サンドボックスビルド |
| ZIGNOS SOLVER | 依存関係解決・ビルドグラフ生成 |
| ZIGNOS STORE | 不変パッケージの保存(コンテンツアドレス) |
| ZIGNOS GENERATIONS | システム世代管理 |
| ZIGNOS LINUX SYSTEM | カーネル・init・サービス・アプリケーション |

とくに **ZIGNOS SOLVER を ZPKG から独立**させます。ソルバは「何を、どの順で、
どの入力でビルドするか」だけを決め、ZPKG は取得・導入・問い合わせに集中します。

## パッケージを関数として定義する

パッケージは命令型のシェルスクリプトではなく、**宣言型のレシピ**で定義します。
zlib の例:

```yaml
name: zlib
version: "1.3.2"

source:
  url: "https://example.org/zlib-1.3.2.tar.gz"
  hash: "sha256:SOURCE_HASH"

build:
  system: cmake
  compiler: gcc
  configure:
    - "-DCMAKE_BUILD_TYPE=Release"
    - "-DBUILD_SHARED_LIBS=ON"

dependencies:
  build: []
  host: []
  runtime: []

outputs:
  - bin
  - lib
  - dev
  - doc

environment:
  network: false
  writable_paths:
    - build
```

`outputs` で bin / lib / dev / doc を分け、実行時に不要なものを世代へ入れません。
例外的な処理が必要なパッケージは `build.system: custom` として、
隔離されたスクリプトを併記します。

### レシピ言語の候補

| 言語 | 長所 | 短所 |
|---|---|---|
| Guile Scheme | Lisp 系、マクロ、関数型設計 | 学習コスト |
| Nix Language | Nix の実績がある | Nix との設計類似性 |
| Dhall | 型付き・設定向き・安全性 | 複雑な処理には不向き |
| 独自 DSL | ZIGNOS に最適化できる | 開発コストが高い |

## 依存関係の 3 分類

| 種類 | 用途 | 例 |
|---|---|---|
| Build | ビルド時のみ必要 | CMake、Ninja |
| Host | ビルド対象環境で実行するツール | コード生成ツール |
| Runtime | 実行時に必要 | zlib、OpenSSL |

クロスコンパイルを考慮し、**Build / Host / Target Platform** も区別します。

## ストアとハッシュ

```
/
├── boot/zignos/
├── zignos/
│   ├── store/<hash>-zlib-1.x/
│   ├── profiles/{system,user,generations}/
│   ├── sources/
│   ├── build/
│   └── gc-roots/
├── etc/zignos/system.scm
└── var/{log,lib}/
```

ハッシュはソースだけでなく、レシピ・依存・ツールチェーン・ビルドフラグ・
プラットフォームを含めます。

```
H = Hash(Source, Recipe, Dependencies, Toolchain, BuildFlags, Platform)
```

厳密には **Derivation ID**(何を使ってビルドするか)と **Output Hash**
(実際に生成された成果物)を分けて管理し、ストアパスは Output Hash から決めます。
これで「異なる環境で同じ入力から同じ成果物が得られたか」を検証できます。

## 既存パッケージを変更しない

Mesa を更新する場合、既存の Mesa を置き換えるのではなく、

1. 新しい Mesa をビルドする
2. 新しいストアに配置する
3. 新しいシステム世代を構築する
4. システムプロファイルを切り替える

という流れにします。旧 Mesa は古い世代が参照している限り残ります。
更新失敗時の復旧が容易で、複数バージョンの共存もできます。

## 依存関係グラフ

すべてのパッケージを依存関係グラフとして表現し、ビルド順序を自動決定します。

```
ZIGNOS Desktop
├── GTK
│   └── GLib
├── Wayland
│   └── libdrm
│       └── libpciaccess
└── Mesa
    ├── libdrm
    └── LLVM
```

依存関係に変更がなければ既存のビルド結果を再利用します。GTK のバージョンだけを
変えた場合、GLib や libdrm の成果物は再利用され、ビルド時間を大幅に削減できます。

## ロードマップ

| 段階 | 内容 |
|---|---|
| M0 | コンポーネント分割とレシピ形式の設計確定 |
| M1 | ストア + ハッシュ + サンドボックスの PoC。2 回ビルドして同一 Output Hash |
| M2 | ソルバの独立。既存 SAT を ZIGNOS SOLVER として切り出し、再利用を出力 |
| M3 | 宣言型レシピへの移行(代表 20 レシピ) |
| M4 | glibc / gcc / binutils をストアでブートストラップ |
| M5 | カーネル + OpenRC + eudev で起動する最小システム。世代切替とロールバック |
| M6 | 宣言的サービスと `/etc` 生成 |
| M7 | Qt / KF6 / Plasma をストア化し、Live ISO を世代から生成 |
| M8 | 全レシピの移行、バイナリキャッシュ、GC、署名 |

M5 までで「動く純粋関数型 ZIGNOS」が見える想定です。全体は一人・片手間で
1〜2 年規模の作業になります。

## 検討中の論点

- **レシピ言語**(Guile Scheme / Nix Language / Dhall / 独自 DSL)と**設定言語**
- Derivation ID と Output Hash の併用方法(グラフ計算と early cutoff)
- ソルバと ZPKG の API 境界
- 標準ビルドシステムで表現できないパッケージの custom ビルドの範囲
- `/etc` の生成物とパッケージが置くファイルの衝突をどう扱うか
- ユーザープロファイル、リモートビルダー、キャッシュの信頼モデル

## 現行との関係

移行は一気に切り替えません。現行の zpkg・レシピ・サンドボックス・SAT リゾルバは
土台として再利用し、新方式は別コマンド・別ツリーで並行開発します。
2026.12.06 のリリースは移行完了まで従来どおり利用できます。

関連: [ビルド環境の隔離](/docs/build-sandbox/) ·
[再現可能ビルド](/docs/reproducibility/) ·
[zpkg 設計](/docs/design-pkg/) ·
[ロードマップ](/docs/roadmap/)
