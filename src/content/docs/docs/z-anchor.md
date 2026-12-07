---
title: Project Z-Anchor — 純粋関数型アーキテクチャ(構想)
description: ZIGNOS を「Functional Source-Based Linux」へ移行する Project Z-Anchor の構想。宣言型レシピ、Bootstrap、不変ストア、明示的な依存、ハッシュ管理、世代切替。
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

**ZIGNOS SOLVER は ZPKG から独立**します。ソルバは「何を、どの順で、どの入力で
ビルドするか」だけを決め、ZPKG は取得・導入・問い合わせに集中します。

## パッケージを関数として定義する

```yaml
name: zlib
version: "1.3.2"

source:
  url: "https://example.org/zlib-1.3.2.tar.gz"
  hash: "sha256:SOURCE_HASH"

build:
  system: cmake
  purity: strict         # strict (Level 1/2) / relaxed (Level 3)
  compiler: gcc
  configure:
    - "-DCMAKE_BUILD_TYPE=Release"
    - "-DBUILD_SHARED_LIBS=ON"

platforms:
  build: x86_64-linux    # ビルドを実行するマシン
  host: x86_64-linux     # 生成物が動作するマシン
  target: x86_64-linux   # コード生成の対象(ツールチェーンのみ)

dependencies:
  build: []              # ビルドマシン上で実行するツール
  host: []               # 生成物の動作環境に必要な依存
  target: []             # コード生成の対象環境(ツールチェーンのみ)
  runtime: []            # 実行時に必要な依存

outputs:
  runtime:
    paths:
      - lib/libz.so*
  development:
    paths:
      - include/**
      - lib/pkgconfig/**
      - lib/cmake/**
  static:
    paths:
      - lib/libz.a
  documentation:
    paths:
      - share/doc/**

environment:
  network: false
  writable_paths:
    - build
```

`outputs` で bin / lib / dev / doc を分け、実行時に不要なものを世代へ入れません。
例外は `build.system: custom` として隔離スクリプトを併記します。

### ビルドの純粋性レベル

custom ビルドを認めても、任意のスクリプトを野放しにはしません。`date` や `uname`、
`env`、`curl` のような非決定的な処理が成果物に入ると、宣言的なモデルが壊れます。
ネットワークを無効にするだけでは不十分です。

| レベル | 名称 | 内容 |
|---|---|---|
| Level 1 | Declarative | CMake、Meson、Autotools などの標準バックエンドを利用する(標準) |
| Level 2 | Restricted Custom | 任意スクリプトを使えるが、入力・出力・環境・ネットワークを厳格に制限する(許可) |
| Level 3 | Impure | 非決定的な操作を許可する(非推奨)。成果物は通常の純粋ビルドキャッシュに登録できない |

Level 2 は入力・出力・環境・ネットワークを制限し、ホストの `/usr` `/etc`
`/proc` `/sys` を見せません。ホストのカーネル情報などに依存する処理が必要なら
Level 3 とし、成果物はローカル専用にします。レシピには `purity: strict` /
`purity: relaxed` の区分を設けます。**純粋でないビルドを純粋なビルドとして
扱わない**ことが重要です。

### 出力の定義

`outputs` を名前だけのリストにすると、どのファイルがどの出力に属するか決まりません。
zlib なら `libz.so` / `libz.so.1`(共有)、`libz.a`(静的)、ヘッダー、pkg-config、
CMake 設定、ドキュメントがあります。そこで outputs を**独立した成果物**として
パスで定義します。

```yaml
outputs:
  runtime:
    paths:
      - lib/libz.so*
  development:
    paths:
      - include/**
      - lib/pkgconfig/**
      - lib/cmake/**
  static:
    paths:
      - lib/libz.a
  documentation:
    paths:
      - share/doc/**
```

各出力は**それぞれ依存関係を持ちます**。runtime 出力は runtime 依存だけを引き、
development 出力は開発用の依存を引く、という出力単位の依存が必要です。

### パッケージバリアント

USE フラグ相当の機能をパッケージ名の組合せで表すとレシピが複雑になります。
Mesa の Vulkan / OpenGL / LLVM / GPU ドライバのように構成が変わるものを、
**パッケージバリアント**として第一級の概念にします。

```yaml
options:
  vulkan:
    default: true
  llvm:
    default: true
  gallium:
    default: true
```

オプションの値も **Derivation ID に含めます**。同じ Mesa でもオプション構成が
違えば別の Derivation です。既存の CDCL SAT をそのまま使えるかは、SAT が解ける
こととソースビルドに必要な全依存情報を表現できることが別問題であるため、検証が
必要です。

### レシピタイプの互換性

現行 zpkg は build スクリプトを Shell とする方針で、Z-Anchor の宣言型レシピとは
ビルドの責任範囲が違います。

```
Recipe (legacy):   build (Shell) → Configure / Compile / Install
Recipe (Z-Anchor): Declarative Definition → Derivation → Build Plan → Executor
```

既存レシピを一気に廃止せず、3 種類を並行サポートします。

| レシピタイプ | 用途 |
|---|---|
| Legacy Recipe | 現行 Shell レシピ |
| Declarative Recipe | Z-Anchor 標準 |
| Restricted Custom Recipe | 特殊なビルド処理 |

Legacy Recipe は **純粋ビルド保証の対象外**とし、移行期間を設けてパッケージごとに
宣言型へ移します。既存の Shell レシピを、新方式の純粋性が保証されているかのように
扱わないことが重要です。

### レシピ言語の候補

| 言語 | 長所 | 短所 |
|---|---|---|
| Guile Scheme | Lisp 系、マクロ、関数型設計 | 学習コスト |
| Nix Language | Nix の実績がある | Nix との設計類似性 |
| Dhall | 型付き・設定向き・安全性 | 複雑な処理には不向き |
| 独自 DSL | ZIGNOS に最適化できる | 開発コストが高い |

## プラットフォームと依存関係

**プラットフォームの役割**と**依存関係の種類**を分けて扱います。Build / Host /
Runtime という依存の分類と、Build / Host / Target というプラットフォームの区別を
混同しないことが重要です。

### プラットフォームの役割

| 用語 | 意味 |
|---|---|
| Build | ビルドを実行するマシン |
| Host | 生成されたプログラムが動作するマシン |
| Target | 生成されたプログラムがコードを生成する対象(コンパイラなど) |

AMD64 Linux 上で ARM64 向けの**クロスコンパイラ**をビルドする場合:

- Build: x86_64-linux
- Host: x86_64-linux
- Target: aarch64-linux

AMD64 Linux 上で ARM64 向けの**アプリケーション**をクロスコンパイルする場合:

- Build: x86_64-linux
- Host: aarch64-linux
- Target: 通常は関係しない

### 依存関係の 4 種類

| 依存タイプ | 説明 |
|---|---|
| Build Dependency | ビルドマシン上で実行するツール |
| Host Dependency | 生成物の動作環境に必要な依存 |
| Target Dependency | コンパイラなどが生成するコードの対象環境に必要な依存 |
| Runtime Dependency | 実行時に必要な依存 |

Target Dependency は、コンパイラやツールチェーンなど **Target を持つパッケージでのみ**
使います。Build / Host / Target は依存関係の種類ではなくプラットフォームの役割なので、
内部データモデルではプラットフォームを別フィールドとして持ち、各依存を種類でタグ付けします。

### 依存関係の分類と循環

ソースベースでは循環依存が珍しくありません。A が B をビルドに必要とし、B が A を
ビルドに必要とする場合、単純なトポロジカルソートは成立しません。依存関係を次のように
分類します。

- 通常依存
- ブートストラップ依存(一時的な Bootstrap 出力で解く)
- 循環依存
- 任意依存(オプションで有効になる)
- 実行時のみの依存

循環が発生した場合に、どのパッケージを一時的な Bootstrap 出力で解決するかを定義します。
Bootstrap 出力は通常のストア成果物とは区別し、純粋キャッシュには登録しません。

## ABI プロファイル

ソースベースでは ABI 管理が重要です。glibc と musl、GCC と Clang、C++ ABI、
CPU アーキテクチャ、命令セット、32/64bit、shared/static、LTO、PIE、hardening
設定でパッケージの互換性が変わります。ZIGNOS は libc の選択肢を目指す可能性が
あるため、ABI は必須の概念です。

```yaml
abi:
  architecture: x86_64
  libc: glibc
  libc_version: "2.x"
  compiler_abi: gcc
  cxx_abi: libstdc++
  endianness: little
```

バージョン文字列だけでは不十分なので、実際の ABI 互換性とビルド構成を管理する
**ABI 識別子**を用意し、Derivation ID に含めます。

## ストアとハッシュ

```
/zignos/
├── store/<hash>-zlib-1.x/
├── profiles/{system,user,generations}/
├── sources/
├── build/
└── gc-roots/
```

ハッシュは 4 つに分けます。

| ID | 対象 |
|---|---|
| Source Hash | ソースアーカイブ・パッチ |
| Recipe Hash | レシピと評価結果 |
| Derivation ID | すべてのビルド入力の識別 |
| Output Hash | 実際の成果物の内容 |

`Derivation ID` は、ソース・レシピ・依存・ツールチェーン(コンパイラ、リンカ、
libc の**ストアパス**であり、バージョン文字列ではない)・ビルドフラグ・
プラットフォーム・環境変数・評価器のバージョンを入力にします。同じ GCC 15 でも
ビルド構成が違えば出力が変わるため、ツールチェーンの Output Hash を含めます。

**出力に影響しうるものはすべて入力に含め、影響してはいけないものは固定する**のが
境界の規則です。並列ビルド数、壁時計時刻、ホスト名、ロケール、TZ、umask、
ファイルシステムの挙動は固定します。`-march=native` は禁止し、CPU 機能が必要なら
明示的な入力にします。

### 循環参照と登録

Output Hash からストアパスを決める場合、出力に自分の最終ストアパスが埋め込まれると
循環します(Output Hash → ストアパス → ビルド → 成果物 → Output Hash)。

そのため、ビルドは最終ストアパスではなく**一時的な作業領域**
(`/zignos/build/<derivation-id>/`)で行います。出力を正規化(ビルドパスの除去、
`SOURCE_DATE_EPOCH` の固定、決定的なメタデータ)し、Output Hash を計算してから
ストアへ登録します。自分自身のパスを埋め込む成果物はプレースホルダを使ってビルドし、
登録時に最終パスへ書き換えます。

**Output Hash はビルド前には確定しません。Derivation ID と Output Hash を
混同しないこと。** Derivation ID はビルドグラフ・キャッシュ照合・証明書に、
Output Hash はストアパスと内容の検証に使います。

## 既存パッケージを変更しない

Mesa を更新する場合も、既存を置き換えずに

1. 新しい Mesa をビルドする
2. 新しいストアに配置する
3. 新しいシステム世代を構築する
4. システムプロファイルを切り替える

とします。旧 Mesa は古い世代が参照している限り残り、復旧が容易で
複数バージョンの共存もできます。

## 依存関係グラフ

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

## キャッシュ戦略

ソースベースであることと、毎回ソースからビルドすることは別です。

```
ZPKG → ZIGNOS SOLVER → Derivation ID
                              │
                              ▼
                        Local Cache
                     ├── Found   → Verify → Use
                     └── Missing → Remote Cache
                                   ├── Found   → Verify → Use
                                   └── Missing → Source Build
                                                 → Output Hash → Store
```

標準方針:

- ソースビルドを基本とする
- 信頼できるキャッシュがあれば利用可能
- キャッシュを無効化して完全なソースビルドも可能
- キャッシュの成果物は必ず検証する
- **デフォルトは現行と同じでキャッシュは無効**
- 第三者がビルドした成果物は署名とビルド証明書を確認する

## ビルドシステムの設計

ビルド中にホスト OS を勝手に参照できないようにします。

| 項目 | 方針 |
|---|---|
| ネットワーク | 原則無効 |
| ホストの /usr | アクセス禁止 |
| ホストの /etc | アクセス禁止 |
| ソース | 読み取り専用 |
| ビルド領域 | 書き込み可能 |
| 出力領域 | 専用領域 |
| 環境変数 | 明示的に定義 |
| 時刻 | 固定可能な仕組みを用意 |
| 並列ビルド | 依存関係に基づいて管理 |

namespaces、mount namespace、seccomp、cgroups などを組み合わせて実装します。
ただし namespaces だけで完全なセキュリティ境界にはならないため、
信頼できないレシピには追加の隔離と権限分離が必要です。

```
zignos-build/
├── engine/{scheduler,sandbox,executor,reproducibility}/
├── backends/{meson,cmake,autotools,cargo,custom}/
├── toolchains/
└── tests/
```

CMake や Meson を個別に実装するのではなく、それらを**制御する側**に徹します。
重要なのは、各ビルドシステムの内部処理を信用するのではなく、実行環境と入力を
ZIGNOS 側で管理することです。

### Build Root

現行サンドボックスはインストール済みシステムを読み取り専用で見せますが、宣言して
いない依存(ホストの OpenSSL など)を偶然参照できてしまいます。Z-Anchor のビルド環境
には**専用の Build Root** を作り、SOLVER が決めた依存だけを入れます。

```
Build Root
├── bin/      sh, gcc, make, cmake
├── lib/      declared dependencies
├── include/  declared headers
├── source/   read-only
├── build/    writable
└── output/   dedicated output
```

### 現行サンドボックスとの差分

| 現行仕様 | Z-Anchor で必要な仕様 |
|---|---|
| インストール済みシステム全体を参照 | 宣言された依存だけを参照 |
| ネットワーク既定許可 | ネットワーク既定拒否 |
| bwrap が使えない場合に直接実行可能 | Strict モードでは必ず失敗 |
| リソース制限未実装 | CPU・メモリ・ディスク制限 |
| 一部フックは隔離対象外 | フックも管理されたビルド/導入工程に分離 |

### 再現性検証の 3 レベル

現行の `--repro-check` は同一マシンで 2 回ビルドし、Manifest を比較します。
Manifest 一致とアーカイブのバイト一致を区別している点は正しい設計判断ですが、
「複数の独立した環境でビルドし、成果物の一致を検証する」とは別の段階です。

同一マシンでの 2 回ビルドは、同じコンパイラの不具合、同じホストカーネル、同じ CPU、
同じビルドツール、同じシステムライブラリという環境由来の問題を共有します。
Manifest 比較だけでは所有者、権限、xattr、ACL、ハードリンク、ファイルケイパビリティ
などの属性をすべて検証できるとは限りません。

| レベル | 内容 |
|---|---|
| Level 1 Local Rebuild | 同一環境で 2 回ビルドし、差分を検出する(基本) |
| Level 2 Independent Rebuild | 別のマシン・別のビルド環境で同じ Derivation を実行する(重要) |
| Level 3 Bootstrap Verification | ツールチェーンの自己ビルド過程を独立して検証する(長期目標) |

比較対象は、正規化済みファイルツリーのハッシュ、ファイル内容、パーミッション、
所有者・グループ、シンボリックリンク、ハードリンク、xattr・ケイパビリティ、
アーカイブ形式を含めた成果物のハッシュです。「再現可能ビルド」と呼ぶ以上、
何が一致すれば成功なのかを明文化します。

## 宣言的システム管理

OS 全体を設定ファイルで定義します(概念的な疑似コード)。

```scheme
(operating-system
  (host-name "zignos-machine")

  (kernel
    (package "linux")
    (version "6.x"))

  (bootloader
    (type "grub"))

  (init
    (type "openrc"))

  (users
    (user
      (name "suiren")
      (groups '("wheel" "video" "audio"))))

  (packages
    '("zsh" "git" "vim" "mesa" "firefox"))

  (services
    '("sshd" "network-manager" "dbus")))
```

この設定から ZIGNOS SYSTEM が必要なパッケージとサービスを解決し、
システム全体を生成します。

## 世代管理

```
Generation 1: Kernel 6.x / Mesa 24.x / Firefox 140
Generation 2: Kernel 6.x / Mesa 25.x / Firefox 140
Generation 3: Kernel 6.x / Mesa 25.x / Firefox 145
```

```sh
sudo zpkg system rollback     # 前の世代へ戻す
sudo zpkg system switch 2     # 特定の世代へ切り替える
```

カーネル、initramfs、ブートローダー設定も世代と対応させます。

### 原子的切り替えの仕様

`/zignos/profiles/system` の symlink 更新だけならユーザー空間の切り替えは簡単ですが、
新しいカーネルと initramfs、ブートローダー設定が絡むと、更新途中の電源断で
新しいカーネルと古いシステム設定が混在しえます。最低限、次の順序を仕様とします。

1. 世代マニフェストを先に完成させる(全成果物とハッシュの一覧)
2. すべての成果物を検証する(Output Hash)
3. ブート可能な状態を確認する(カーネル・initramfs・モジュール・firmware)
4. ブートローダー設定を一時ファイルに生成する
5. 最後にアクティブ世代を切り替える
6. 失敗時は前の世代を維持する
7. 次回起動に失敗した場合の復旧方法を用意する(前世代エントリ、ESP バックアップ、Live からの復旧)

ESP(EFI System Partition)は通常の Linux ストアと同じようには扱えません。
ESP の更新はファイルシステムの原子性を前提にせず、バックアップと復旧可能な手順を
設計します。

## ZIGNOS MENU

ZIGNOS-RECIPES を発展させ、OS のビルドに必要なすべての定義を管理する
パッケージ定義リポジトリにします。

```
zignos-menu/
├── core/{system,kernel,toolchain}/
├── libraries/{glibc,zlib,openssl,llvm}/
├── development/{gcc,cmake,meson}/
├── graphics/{mesa,vulkan-loader}/
├── desktop/{kde,gnome,xfce}/
├── applications/
├── services/
├── toolchains/
└── manifests/{minimal,desktop,development}.scm
```

## チャンネル

stable / testing / unstable は維持します。ただし、単なるバージョンの分類ではなく
**特定のレシピ集合を指す不変スナップショット**にします。

| チャンネル | 用途 |
|---|---|
| stable | 検証済みレシピ |
| testing | 次期 stable 候補 |
| unstable | 開発中のレシピ |

更新時は Git コミットやマニフェストのハッシュを記録し、過去の環境を同じ
レシピ集合から再構築できるようにします。

## コマンド

| コマンド | 機能 |
|---|---|
| `zpkg build` | パッケージをビルド |
| `zpkg install` | パッケージをシステムに追加 |
| `zpkg remove` | パッケージを構成から除外 |
| `zpkg sync` | MENU の定義を取得 |
| `zpkg upgrade` | システム全体を更新 |
| `zpkg search` | パッケージ検索 |
| `zpkg info` | パッケージ情報 |
| `zpkg dependencies` | 依存関係表示 |
| `zpkg graph` | ビルドグラフ表示 |
| `zpkg verify` | 成果物の検証 |
| `zpkg store` | ストア管理 |
| `zpkg gc` | 不要な成果物の削除 |
| `zpkg system rebuild` | システム再構築 |
| `zpkg system generations` | 世代一覧 |
| `zpkg system rollback` | ロールバック |

`sudo zpkg install firefox` の内部処理:

1. MENU からレシピを取得
2. ソースとハッシュを検証
3. 依存関係を再帰的に解決
4. ビルドグラフを生成
5. 既存ストアとキャッシュを確認
6. 不足しているパッケージをビルド
7. 新しいシステム世代を生成
8. 検証後に世代を切り替え

開発者向け:

```sh
zpkg build firefox --from-source
zpkg build firefox --no-cache
zpkg graph firefox
zpkg explain firefox
zpkg verify firefox
```

## Init / Kernel / Bootloader と世代

カーネル更新はカーネル本体だけでは終わりません。次の一式を **1 つのシステム世代**
として管理します。

- Linux Kernel
- Kernel Modules
- Initramfs
- Firmware
- Bootloader Configuration
- Root Filesystem Configuration

init もパッケージとして管理し、サービス設定は宣言的に扱います。init を特定の
実装に固定せず、起動順序や状態管理の違いはサービス定義レイヤーで吸収します。

init の候補としては、現行の **OpenRC** に加えて **Finit** も検討しています。
Finit は MIT ライセンスの小さな PID 1 で、サービス監督、runlevel、条件による
順序制御、cgroup v2、readiness 通知を備え、デスクトップ用途での採用実績も
あります。ZIGNOS ではサービス定義レイヤーが OpenRC と Finit の両方を生成できる
形にし、elogind・D-Bus・eudev は引き続きパッケージとして使います。

## Bootstrap

GCC をソースからビルドするには、C コンパイラ、C++ コンパイラ、Binutils、GMP、
MPFR、MPC、libc、Linux カーネルヘッダが必要です。では、最初の libc や Binutils、
C コンパイラは何でビルドするのか。単に Stage 1〜3 と並べるだけでは循環依存は
解決できません。**依存関係を明示した Bootstrap DAG** が必要です。

```
Trusted Bootstrap Environment
        ├── Bootstrap Binutils
        ├── Bootstrap Headers
        └── Bootstrap Compiler
                │
   Bootstrap Binutils + Bootstrap Headers
                │
                ▼
        Bootstrap libc
                │
                ▼
        Native GCC
                │
                ▼
        Native Binutils
                │
                ▼
        Rebuilt libc
                │
                ▼
        Final Toolchain
                │
                ▼
        Full ZIGNOS Build
```

これは概念図で、実際には GCC の段階的ビルドや一時的な libc・ヘッダーの構築順序を
さらに分解する必要があります。最初に対応するツールチェーンは **1 つに絞り**
(GCC を想定)、LLVM/Clang は後から別経路として追加します。

Bootstrap 環境を無制限に信頼せず、出所の記録、ハッシュと署名の検証、ビルド証明書
への記録、独立ビルドによる検証を進めます。

## 純粋性の範囲

「純粋関数型 Linux」でも、OS 全体が副作用なしになるわけではありません。
ファイルの書き込み、ネットワーク、ハードウェアへのアクセス、ユーザー入力、
サービスの起動、時刻の取得は OS として必要です。ZIGNOS の純粋性は次のように
定義します。

| 層 | 性質 | 意味 |
|---|---|---|
| Package Evaluation | Pure | レシピ評価は宣言的・純粋に行う |
| Build Execution | Isolated | 明示された入力のみを使い、外部への副作用を制限 |
| Package Store | Immutable | 一度生成した成果物は変更しない |
| System Configuration | Declarative | システム状態を宣言から生成する |
| Runtime | Imperative | 実行時の副作用は明確な境界の内側で許可 |

ビルドとパッケージ管理の領域を純粋関数型に近づける、という現実的な設計です。

## 差別化の焦点

機能を並べるだけでは独自の価値は生まれません。ZIGNOS は次の 5 点に注力します。

1. **Source-first Architecture** — バイナリ配布に依存せず、ソースからのビルドを第一級の機能にする
2. **Independent Build Engine** — 独自のビルドエンジンを開発する
3. **Reproducible Build Verification** — 複数の独立した環境でビルドし、成果物の一致を検証する
4. **Flexible System Profiles** — 異なるシステム構成を簡単に生成・切り替えできるようにする
5. **Modular Architecture** — init や libc、コンパイラの選択をシステム全体の設計に組み込む

とくに 3 番目を、ZIGNOS の技術的な特徴として打ち出します。

## 追加設計項目

| 項目 | 追加する理由 |
|---|---|
| Build Plan Format | SOLVER と BUILD の API を固定する |
| Store Garbage Collection | 不要なパッケージの安全な削除 |
| /etc Management | 設定ファイルの競合・生成方法を定義 |
| Build Attestation | ビルド環境と成果物の証明 |
| Cross Compilation | ARM64 など別アーキテクチャへの展開 |

### Build Plan Format

SOLVER から BUILD に渡す情報を JSON または CBOR で標準化します(JSON を第一候補、
CBOR はサイズ・速度が必要な場合のオプション)。スキーマ名とバージョン
`zignos.buildplan/1` を含め、正規化シリアライズでプラン自体をハッシュ可能にします。
BUILD はプランと入力だけを消費し、依存解決や取得は行いません。

```json
{
  "schema": "zignos.buildplan/1",
  "platforms": {
    "build": "x86_64-linux",
    "host": "x86_64-linux",
    "target": "x86_64-linux"
  },
  "build_root": "/zignos/build/<derivation-id>",
  "nodes": [
    {
      "id": "<derivation-id>",
      "name": "zlib",
      "version": "1.3.2",
      "inputs": {
        "src": {"url": "https://example.org/zlib-1.3.2.tar.gz", "sha256": "..."}
      },
      "dependencies": {
        "build": [],
        "host": [],
        "target": [],
        "runtime": []
      },
      "outputs": ["out", "dev"],
      "env": {"SOURCE_DATE_EPOCH": "1700000000"}
    }
  ],
  "edges": [["<id>", "<id>"]],
  "order": ["<id>"],
  "reuse": ["/zignos/store/<hash>-glibc-2.x"],
  "register": "output-hash"
}
```

### その他の項目

- **Store Garbage Collection** — 世代・プロファイル・進行中のプランから到達可能な
  ものだけ残す。既定は dry-run、削除は明示、GC ロックで並行ビルドと排他
- **/etc Management** — パッケージ既定はストアに置き、`/etc` は世代から生成。
  同一内容は統合し、異なる場合は宣言を優先して `.default` を残す。切り替えは原子的
- **Build Attestation** — プランハッシュ、Derivation ID、Output Hash、
  ツールチェーン、Bootstrap 環境、サンドボックス設定を署名付きで記録
  (in-toto / SLSA provenance を参考)
- **Cross Compilation** — Build / Host / Target をプランに持たせ、
  `zpkg build --target aarch64-linux` のように指定。QEMU user-mode / binfmt と
  ネイティブビルダーを使い分ける

## P0 設計課題(設計レビュー)

機能の実現可能性より、機能同士を接続したときの整合性を先に固めます。

| # | 課題 | 状態 |
|---|---|---|
| P0-1 | Derivation ID とストアパスの循環・依存モデル | 解決(4 ハッシュと一時領域方式) |
| P0-2 | Build / Host / Target の定義不足 | 解決(プラットフォーム役割と依存種別を分離) |
| P0-3 | ビルドの純粋性と custom スクリプトの矛盾 | 解決(3 レベル) |
| P0-4 | Bootstrap の具体的な依存関係 | 解決(Bootstrap DAG) |
| P0-5 | システム世代の原子的切り替え方法 | 解決(切り替え仕様) |

### P1 設計課題

| # | 課題 | 状態 |
|---|---|---|
| P1-1 | outputs の分割だけではパッケージ構成が完成しない | 解決(出力の定義) |
| P1-2 | ABI とビルドオプションの扱いがない | 解決(ABI プロファイル) |
| P1-3 | USE フラグとの互換性が未定義 | 解決(パッケージバリアント) |
| P1-4 | 循環依存の扱いがない | 解決(依存分類と Bootstrap 出力) |
| P1-5 | 現行レシピの Shell 契約と新レシピ形式の衝突 | 解決(3 タイプの並行サポート) |
| P1-6 | 現行サンドボックスをそのまま継承できない | 解決(Build Root と差分) |
| P1-7 | 現行の再現可能ビルド検証を過大評価しない | 解決(3 レベルと比較対象) |

## ロードマップ

| 段階 | 内容 |
|---|---|
| M0 | コンポーネント分割・レシピ形式・CLI の設計確定 |
| M1 | ストア + ハッシュ + サンドボックスの PoC。2 回ビルドして同一 Output Hash |
| M2 | ソルバの独立。既存 SAT を ZIGNOS SOLVER として切り出し |
| M3 | 宣言型レシピへの移行(代表 20 レシピ) |
| M4 | glibc / gcc / binutils をストアでブートストラップ |
| M5 | カーネル + OpenRC + eudev で起動する最小システム。世代切替とロールバック |
| M6 | 宣言的システムと `/etc` 生成 |
| M7 | Qt / KF6 / Plasma をストア化し、Live ISO を世代から生成 |
| M8 | 全レシピ移行、キャッシュ、GC、署名、ビルド証明書 |

M5 までで「動く純粋関数型 ZIGNOS」が見える想定です。全体は一人・片手間で
1〜2 年規模の作業になります。

## 検討中の論点

- **レシピ言語**(Guile Scheme / Nix Language / Dhall / 独自 DSL)と**設定言語**
- Derivation ID と Output Hash の併用方法(グラフ計算と early cutoff)
- ソルバと ZPKG の API 境界
- 標準ビルドシステムで表現できないパッケージの custom ビルドの範囲
- 第三者ビルド証明書の形式と検証方法
- `/etc` の生成物とパッケージが置くファイルの衝突をどう扱うか
- ユーザープロファイル、リモートビルダー、キャッシュの信頼モデル

## 位置づけ

```
ZIGNOS
Functional Source-Based Linux
Engineered for Performance. Designed for Independence.

Core Technologies
- ZPKG          — Functional Package Manager
- ZIGNOS MENU   — Declarative Package Repository
- ZIGNOS BUILD  — Isolated Build Engine
- ZIGNOS SOLVER — Dependency Resolution Engine
- ZIGNOS STORE  — Immutable Package Storage
- ZIGNOS SYSTEM — Declarative System Configuration

Core Principles
- Pure Functional Package Evaluation
- Source-First Package Building
- Reproducible Builds
- Immutable Package Storage
- Declarative System Management
- Atomic System Generations
```

## 現行との関係

移行は一気に切り替えません。現行の zpkg・レシピ・サンドボックス・SAT リゾルバは
土台として再利用し、新方式は別コマンド・別ツリーで並行開発します。
2026.12.06 のリリースは移行完了まで従来どおり利用できます。

関連: [ビルド環境の隔離](/docs/build-sandbox/) ·
[再現可能ビルド](/docs/reproducibility/) ·
[zpkg 設計](/docs/design-pkg/) ·
[ロードマップ](/docs/roadmap/)
