---
title: Project Z-Anchor — 純粋関数型アーキテクチャ(構想)
description: ZIGNOS を「Functional Source-Based Linux」へ移行する Project Z-Anchor の構想。宣言型レシピ、Bootstrap、不変ストア、明示的な依存、ハッシュ管理、世代切替。
---

:::caution[検討中]
このページは **2026-12-07 時点の計画**です。実装は未着手です。init は Finit、
レシピ言語は Nix 風の独自 DSL に決定しましたが、設定言語はまだ決まっていません。
現行の ZIGNOS(2026.12.06)は従来どおり zpkg でパッケージを管理します。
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

```nix
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:SOURCE_HASH";
  };

  build = {
    system = "cmake";
    purity = "strict";       # strict (Level 1/2) / relaxed (Level 3)
    compiler = "gcc";
    flags = [
      "-DCMAKE_BUILD_TYPE=Release"
      "-DBUILD_SHARED_LIBS=ON"
    ];
  };

  platforms = {
    build = "x86_64-linux";
    host = "x86_64-linux";
    target = "x86_64-linux"; # ツールチェーンのみ
  };

  dependencies = {
    nativeBuildInputs = [ "cmake" "ninja" ];
    buildInputs = [ "glibc" ];
    runtime = [ "glibc" ];
  };

  outputs = {
    runtime = { paths = [ "lib/libz.so*" ]; };
    development = {
      paths = [ "include/**" "lib/pkgconfig/**" "lib/cmake/**" ];
    };
    static = { paths = [ "lib/libz.a" ]; };
    documentation = { paths = [ "share/doc/**" ]; };
  };

  environment = {
    network = false;
    writablePaths = [ "build" ];
  };
}
```

`outputs` で bin / lib / dev / doc を分け、実行時に不要なものを世代へ入れません。
例外は `build.system = "custom"` として隔離スクリプトを併記します。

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

ソースからビルドすると全出力が生成されますが、キャッシュ・GC・導入は出力単位で
扱えます。`outputsToInstall` でパッケージ名だけを指定したときの既定出力を決め、
実行ファイルは最初の出力(`bin`)に置く **binaries-first** を原則にします。
ビルド入力としては `development` 出力を優先し、複数の出力をまとめたい場合は
`symlinkJoin` 相当を使います。

以下の YAML 風の断片は構造を説明するためのもので、実際のレシピは Nix 風 DSL で
書きます。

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
| Declarative Recipe | Z-Anchor 標準(Nix 風 DSL) |
| Restricted Custom Recipe | 特殊なビルド処理 |

Legacy Recipe は **純粋ビルド保証の対象外**とし、移行期間を設けてパッケージごとに
宣言型へ移します。既存の Shell レシピを、新方式の純粋性が保証されているかのように
扱わないことが重要です。

### レシピ言語: Nix を参考にした独自 DSL

レシピ言語は **Nix を参考にした独自 DSL** を採用します(2026-12-07 決定)。
Nix 言語そのものではなく、YAML / TOML でもありません。設定言語は別途検討します。

Nix の属性集合・関数・`let`・条件・文字列補間・リスト・マージの表現力を借りつつ、
レシピ専用の小さな言語にします。

- 値: `null`、`bool`、`int`、`string`、`path`、`list`、`attrset`、`function`
- 式: 属性集合、リスト、`let ... in`、`if ... then ... else`、関数適用、
  `inherit`、`//`(浅いマージ)、`++`(リスト連結)、`import`
- 組み込み: `map`、`filter`、`concatMap`、`length`、`toString` など純粋なものだけ
- 評価時の IO は禁止。ネットワーク・プロセス実行・環境変数・現在時刻は使えない。
  ソースは `source` 宣言で取得する
- グローバルな fixpoint は禁止。属性の相互参照は静的に検査する
- 依存はパッケージ名と制約の文字列で書き、SOLVER が解決する。Nix のように
  パッケージ集合全体を評価しない

```
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:...";
  };

  build = {
    system = "cmake";
    flags = [ "-DBUILD_SHARED_LIBS=ON" ];
  };

  dependencies = {
    nativeBuildInputs = [ "cmake" "ninja" ];
    buildInputs = [ "glibc" ];
    runtime = [ "glibc" ];
  };

  options = { shared = true; };
  purity = "strict";
}
```

`package { ... }` はスキーマで検証し、必須フィールドの欠落をソース位置付きで
エラーにします。上書きは `//` と関数で明示的に行い、NixOS のモジュール fixpoint の
ような暗黙のマージはしません。

| 項目 | Nix Language | ZIGNOS DSL |
|---|---|---|
| パッケージ集合 | Nixpkgs 全体を評価 | レシピツリーと SOLVER |
| モジュール | fixpoint | 採用しない |
| IO | `fetchTarball` など | 評価時 IO なし |
| 型 | 動的 | レシピスキーマで検証 |
| エラー | トレース | ソース位置付き |

パーサと評価器は Go で実装する第一候補です。`zpkg eval`、`zpkg fmt`、`zpkg lint`
を用意し、既存の Shell レシピは Legacy として並行サポートします。正確な文法は
M0 で確定します。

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

### 依存関係の 9 種類

依存 `d` を「d が実行されるプラットフォーム」と「d がコードを生成する対象」の
2 軸で分類します。`*` はコードを生成しないライブラリ・ツールです。

| 型 | d の host | d の target | 例 |
|---|---|---|---|
| `build→*` | build | なし | ビルド用ネイティブツール(cmake) |
| `build→build` | build | build | ビルド用の初期コンパイラ |
| `build→host` | build | host | クロスコンパイラ |
| `build→target` | build | target | target 用ランタイムを生成するツール |
| `host→*` | host | なし | host 用ライブラリ(glibc、zlib) |
| `host→host` | host | host | コンパイラのマクロ処理用ライブラリ |
| `host→target` | host | target | アセンブラ |
| `target→*` | target | なし | target 用ランタイムライブラリ |
| `target→target` | target | target | target 用 JIT |

通常のレシピでは、次の別名を使います。

| フィールド | 型 | 意味 |
|---|---|---|
| `nativeBuildInputs` | `build→host` | ビルド時に実行するツール |
| `buildInputs` | `host→*` | 生成物にリンクするライブラリ |
| `depsBuildBuild` / `depsBuildTarget` | `build→build` / `build→target` | ツールチェーン用 |
| `depsHostHost` / `depsTargetTarget` | `host→host` / `target→target` | 特殊なツールチェーン用 |
| `runtime` | `host→*` / `target→*` | 実行時依存 |

Target を扱う依存は、コンパイラやツールチェーンなど **Target を持つパッケージでのみ**
使います。新しいレシピは宣言漏れをビルド時にエラーにする `strictDeps` を既定にし、
Legacy レシピは移行のために緩めます。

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
| Source Hash | ソースアーカイブ・パッチ(固定出力) |
| Recipe Hash | レシピと評価結果 |
| Derivation ID | すべてのビルド入力の識別 |
| Output Hash | 実際の成果物の内容(検証・証明書用) |

`Derivation ID` は、ソース・レシピ・依存・ツールチェーン(コンパイラ、リンカ、
libc の**ストアパス**であり、バージョン文字列ではない)・ビルドフラグ・
プラットフォーム・環境変数・評価器のバージョンを入力にします。同じ GCC 15 でも
ビルド構成が違えば出力が変わるため、ツールチェーンのストアパスを含めます。

**出力に影響しうるものはすべて入力に含め、影響してはいけないものは固定する**のが
境界の規則です。並列ビルド数、壁時計時刻、ホスト名、ロケール、TZ、umask、
ファイルシステムの挙動は固定します。`-march=native` は禁止し、CPU 機能が必要なら
明示的な入力にします。

### アドレス方式

ストアパスの決め方は 3 つに分けます。

| 方式 | ストアパス | 用途 |
|---|---|---|
| Fixed-output | Source Hash(正規化アーカイブ) | ソース取得 |
| Input-addressed(既定) | `Hash(Derivation ID, output name)` | 通常のビルド |
| Content-addressed(任意) | Output Hash | 重複排除・早期切断 |

**既定は入力アドレス方式**です。ストアパスがビルド前に確定するため、成果物が
自分のパスを埋め込んでも循環せず、プレースホルダの書き換えが不要になります。
キャッシュ照合は Derivation ID で行い、Output Hash で内容を検証します。

内容アドレス方式は、Output Hash からストアパスを決めます。同一内容が同一パスに
なり、重複排除と早期切断が可能ですが、自己参照の書き換えが必要です。テキストと
して発見できる自己参照だけを扱い、JAR や zip、バイナリブロブなど非テキストの
自己参照を含むパッケージは入力アドレス方式にフォールバックします。レシピで
`addressing: content` を指定した場合だけ有効にします。

**Output Hash は常に記録します。** 入力アドレス方式でも、メタデータ・ビルド証明書・
キャッシュ検証・`zpkg verify` で使います。Output Hash はビルド前には確定しません。
Derivation ID と混同しないこと。

### 参照の記録

ビルド後の成果物を走査し、含まれるストアパスを **Reference Set** として記録します。
実行時クロージャは Output と Reference Set から計算します。ELF の `DT_NEEDED`
だけでなく、スクリプト・設定ファイル・バイナリ内の文字列も走査します。参照の記録は
GC の到達可能性と、キャッシュ取り込み時の整合性検査に使います。

### 動的リンクとストアパス

実行ファイルは、必要とするライブラリの**絶対ストアパス**を参照します。例えば
アプリケーションが `/zignos/store/abc123-openssl/lib/libssl.so` を参照している
場合、OpenSSL を更新しても新しいストアパスが増えるだけで、古いパスは残ります。
ABI 互換の範囲では、ライブラリ更新のたびにアプリケーションを再ビルドする必要は
ありません。

ELF の依存関係は最初から設計対象にします。

- Build Root 内で `DT_NEEDED` をすべて解決できなければ**ビルド時に失敗**させる
- RPATH/RUNPATH を依存ライブラリのストア `lib` に設定する
- PT_INTERP と shebang をストアの interpreter に書き換える
- 実行時の依存クロージャを ELF の参照から計算し、世代に含める

`dlopen()` で読み込むもの(Qt プラグイン、GStreamer プラグイン、KDE の KService /
KCM、GIO モジュール、NSS、PAM)は `DT_NEEDED` に現れません。プラグインを提供する
パッケージと読み込むパッケージの関係をレシピで明示し、ラッパーが
`QT_PLUGIN_PATH` などの環境変数をストアパスで固定します。KDE Plasma では
この統合が欠けると、ビルドは通ってもスクリーンキャストや日本語入力が動かない、
といった形で表面化します。

ビルドの fixup 段階では、`DT_NEEDED` がすべて RUNPATH から解決でき、実ファイルが
存在することを検証します。外部由来のバイナリは自動的に patchelf し、shebang を
ストアの interpreter に書き換えます。デバッグ情報は別出力に分離し、出力に含まれる
ストアパスを走査して、許可されない参照がないか確認します。

### GC の安全性

`zpkg gc` が消してよいストアパスは、**GC ルートからの到達可能性**だけで決めます。
参照カウントはクラッシュ時に不整合になり、循環参照を回収できません。

| GC ルート | 内容 |
|---|---|
| 現在のシステム世代 | アクティブな世代マニフェスト |
| 以前のシステム世代 | 保持する世代(既定は直前 N 世代) |
| ユーザープロファイル | ユーザーごとの参照 |
| ビルド中・導入中の成果物 | 進行中のプランとトランザクション |
| 手動保持 | 明示的に残したストアパス |
| リモートビルダー参照 | 配布中・配布予定の成果物 |
| 実行中のプロセス | 実行中バイナリが参照するストアパス |

既定は dry-run で、削除は `zpkg gc --delete` の明示操作です。GC はビルド・更新と
ロックで排他し、ロックが取れない場合は更新を待たせず GC を中止します。mark 開始時に
ルート一覧をスナップショットし、GC 中に増えたルートを取りこぼしません。

`--free-space`(指定容量が空くまで削除)、`--delete-generations`(古い世代の削除)、
`--list-busy`(実行中プロセスの参照)、`--verify=contents,repair`(内容の検証と修復)、
`zpkg store optimise`(同一内容のハードリンク化)、`zpkg store diff-closures`
(世代間の差分)も用意します。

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

## 署名とビルド証明書

署名は「何を」「誰が」「何から」保証するのかを分けて扱います。1 つの署名で全部を
保証しようとすると、検証できない情報モデルになります。

| 対象 | 検証するもの | 何を保証するか |
|---|---|---|
| レシピ | リポジトリ署名 | レシピが改ざんされていない |
| ソース | ソースハッシュ | 宣言したソースである |
| ビルド計画 | Derivation ID | どの入力・依存・ツールチェーンでビルドするか |
| 成果物 | Output Hash | 内容が記録と一致する |
| ビルド証明書 | ビルダー署名 | 誰がどの環境でビルドしたか |
| キャッシュ | 配布元の署名 | 配布物が改ざんされていない |

**署名があるからといって、ビルドが安全・正しいとは限りません。** 署名が確認できる
のは「誰が作ったか」「改ざんされていないか」で、成果物が宣言された入力から生成
されたことまでは保証しません。後者には独立ビルドによる検証か、検証可能なビルド
証明書が必要です。鍵の失効・期限切れ・ローテーション・侵害時の復旧手順も運用として
決めます。

キャッシュの移送には、ファイル種別・内容・symlink を決定的な順序で並べた
`zignos-archive` を使います。所有者・パーミッションは別メタデータに分離し、
内容ハッシュとツリーハッシュを分けます。メタデータにはストアパス、Derivation ID、
Output Hash、Reference Set、サイズ、署名を含めます。署名は Ed25519 で、
`1;<store-path>;<output-hash>;<size>;<references>` を署名対象にします。
`require-sigs = true` を既定にし、信頼した鍵で検証します。Fixed-output(ソース)は
内容ハッシュで検証できるため署名を省略できます。`zpkg key`、`zpkg archive`、
`zpkg copy`、`zpkg publish` を用意します。

## セキュリティ更新

セキュリティ更新だけを高速に配布するために、**graft** を限定採用します。graft は
依存パッケージを再ビルドせず、既存の成果物が参照するライブラリのストアパスを
修正版へ置き換えます。

- レシピに `replacement` を宣言し、`zpkg upgrade --security` で graft 版を選ぶ
- 既存のストアパスは変更せず、新しい graft 成果物を作る
- 共有ライブラリは同じ SONAME で ABI 互換であることを必須にする
- 適用した graft は世代に記録し、`zpkg system describe` で表示する
- `--no-grafts` で無効化し、純粋な再ビルドを検証できる
- 通常のバージョンアップには使わず、セキュリティ更新に限定する

graft は純粋性を完全には保たないため、再現性の検証では「graft なし」を正とします。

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

### デーモンとビルド用ユーザー

ストアへの書き込みとビルドを**特権デーモン**に集約し、ビルドは専用の
**ビルド用ユーザー**で実行します。ビルドプロセスがストアを直接改ざんしたり、
他のビルドと干渉したりすることを防ぎます。

- ストアは root 所有。ビルド用ユーザーは直接書き込めない
- 同時ビルドごとに別 UID を使う
- ビルドは Build Root だけを見せ、ホストの `/usr` と `/etc` を見せない
- ネットワークは既定で遮断し、Fixed-output(ソース取得)だけ許可する
- 出力はデーモンが検証してからストアへ登録する
- `max-jobs`、`cores`、`max-silent-time`、`timeout` を設定できる
- ビルド中のストアパスは一時ルートとして GC から保護する
- 非特権デーモン + user namespace の rootless モードも用意する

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
  (state-version "2026.12")

  (kernel
    (package linux)
    (arguments '("quiet" "zignos.lang=ja")))

  (bootloader
    (type 'grub)
    (targets '("/boot"))
    (configuration-limit 20))

  (init (type 'finit))

  (users
    (user
      (name "suiren")
      (groups '("wheel" "video" "audio"))))

  (packages
    (cons* zsh git vim mesa firefox
           %base-packages))

  (services
    (cons* (service openssh-service-type
                    (openssh-configuration
                      (port-number 22)))
           %base-services)))
```

この設定から ZIGNOS SYSTEM が必要なパッケージとサービスを解決し、
システム全体を生成します。設定はレコード + サービス拡張で構成し、サービス型は
他のサービス型に設定を提供できます。`%base-services` と `%base-packages` を
用意し、利用者は差分だけを書きます。

`state-version` はパッケージの版ではなく、永続データの形式の版です。サービスは
これを見てデータ移行を行います。世代を戻しても `/var` は戻らないため、移行後的
データの互換性は保証しません。

### /etc の管理

`/etc` を「全部ストアに置く」のでも「全部ユーザーが直接編集する」のでもなく、
3 種類に分けます。宣言的管理と現場の編集が衝突しないための基本モデルです。

| 種類 | 例 | 管理方法 |
|---|---|---|
| Declarative Configuration | hostname、fstab、locale.conf、sshd_config | システム定義から生成する |
| Mutable Configuration | machine-id、SSH ホスト鍵、NetworkManager の接続 | `/etc` に残し、ユーザーが変更する |
| Runtime State | PID、ソケット、ロック、一時ファイル | `/run` や `/var` に置く |

パッケージはストア内に既定ファイルを置き、実際に使う `/etc` のファイルはそこから
生成します。

```
/zignos/store/<hash>-openssh/
└── etc/ssh/sshd_config.default     # パッケージの既定値

/etc/ssh/sshd_config                # 実際に利用する設定
```

同一内容は統合し、異なる場合は宣言を優先して `.default` を残します。判断できない
衝突は暗黙に解決せず、システム評価時のエラーにします。ユーザーが宣言対象のファイルを
編集した場合は差分を **Local Override** として記録し、`zpkg system rebuild` は
黙って上書きせず衝突として一覧表示します。解決は「システム定義へ取り込む」
「`--overwrite` で宣言に戻す」「3-way merge」のいずれかを明示的に選びます。

切り替えは `/etc/static` の間接参照で行います。`/etc/static` を新しい世代の
`etc` ツリーへ原子的に差し替え、宣言ファイルは `/etc/<path>` から
`/etc/static/<path>` への symlink にします。モードや所有者が必要なファイルは
コピーし、`/etc/.clean` で管理します。`/bin/sh` や `/usr/bin/env` などの特殊
ファイルは `special-files` サービスで作ります。

ユーザーとグループは、アカウントの一覧を宣言し、パスワードは可変にします。
`mutable-users = true` では宣言されたアカウントを既存の `/etc/passwd` /
`/etc/group` にマージし、既存のパスワードを変更しません。UID/GID は
`/var/lib/zignos/uid-map` / `gid-map` に記録し、削除・再作成でも同じ ID を
再利用できるようにします。`/etc` 全体を overlayfs で切り替える方式は、上級者向けの
選択肢として用意します。

### /var と永続データ

不変ストアを採用すると、書き換え可能な状態はすべてストアの外に出ます。その受け皿が
`/var` です。

```
/
├── zignos/{store,profiles,sources}/
├── etc/                  # 宣言生成 + 可変設定
├── var/{log,lib,cache,spool}/
├── home/
└── run/
```

ログ、データベース、キャッシュ、サービスの状態、コンテナデータ、パッケージ管理情報、
ユーザーデータは `/var` と `/home` に置き、書き換え可能にします。

**世代のロールバックとアプリケーションデータのロールバックは別問題**です。世代を
戻すと変わるのは OS の成果物だけで、`/var` と `/home` は保持します。新しい世代で
データベースのスキーマ移行が行われた場合、古い世代のサービスがそのデータを読めない
可能性があるため、ロールバック時のデータ互換性は保証しません。移行が必要なサービスは
バックアップと旧世代での復旧手順をパッケージ側で用意します。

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

カーネル、initramfs、ブートローダー設定も世代と対応させます。世代番号は単調増加し、
削除しても再利用しません。ブートローダーには現在と過去の世代を書き、古いエントリは
`configuration-limit`(既定 20)を超えたら削除します。

### 切り替えモード

| モード | ブートローダー | 実行中のシステム | 用途 |
|---|---|---|---|
| `system build` | 変更しない | 変更しない | 成果物だけ作る |
| `system boot` | 次の起動に設定 | 変更しない | 再起動して切り替える |
| `system switch` | 次の起動に設定 | activation + サービス差分 | 今すぐ切り替える |
| `system test` | 変更しない | activation + サービス差分 | 試すだけ |
| `system dry-activate` | 変更しない | 変更内容を表示 | 事前確認 |
| `system rollback` | 前の世代を既定に | 必要なら live 切り替え | 戻す |

`switch` はブートローダーを先に更新し、ストアを同期してから実行中のシステムを
切り替えます。`boot` は実行中のシステムを変更しないため、カーネル更新や失敗が
怖いときに使います。

### サービスの差分適用

`switch` / `test` では、現在のサービス状態と新しい世代のサービス定義を比較し、
必要な操作だけを行います。サービス定義には `reload-if-changed`、
`restart-if-changed`、`stop-if-changed`、`reload-triggers`、`restart-triggers`
を持たせます。

- 追加されたサービスは start、削除されたサービスは stop する
- 定義が同じサービスは触らない
- 依存サービスが再起動されたら、依存側も必要に応じて再起動する
- 起動順序が早いサービスは、通常のサービスより先に再起動する
- 失敗したサービスは一覧表示し、全体の切り替えを失敗扱いにしない

実行順序は、削除・停止 → activation → reload → restart → start です。
`dry-activate` は同じ差分計算だけを行い、実行はしません。Finit では
`initctl status` の JSON を現在状態として読み、`initctl start` / `stop` /
`restart` / `reload` を発行します。`/var` は世代切り替えの対象外なので、
データ移行後は古い世代のサービスが読めない可能性があります。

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

### チャンネルロックと来歴

使用するチャンネルは `channels.lock` に固定します。

```json
{
  "schema": "zignos.channels/1",
  "channels": [
    {
      "name": "stable",
      "url": "https://github.com/studio-nosa-tech/zignos-recipes",
      "commit": "<40-hex>",
      "tree_hash": "<sha256>",
      "introduction": {
        "commit": "<最初の署名済みコミット>",
        "key": "<Ed25519 公開鍵>"
      }
    }
  ]
}
```

- `zpkg sync --lock` はロックに固定されたコミットだけを取得する
- `zpkg system rebuild --from-lock` は同じレシピ集合を再現する
- `zpkg describe` は現在のチャンネル・コミット・ツリーハッシュを表示する
- `zpkg time-machine --lock` は過去のロックでコマンドを実行する
- レシピツリーはコミットごとに署名し、`introduction` の鍵で検証する
- `configuration.scm` と `channels.lock` をシステム成果物に含め、来歴を残す

署名のないチャンネルは開発用としてのみ許可し、システムには使いません。鍵の
ローテーションは、旧鍵で署名した移行コミットで行います。

## コマンド

| コマンド | 機能 |
|---|---|
| `zpkg build` | パッケージをビルド |
| `zpkg install` | パッケージをシステムに追加 |
| `zpkg remove` | パッケージを構成から除外 |
| `zpkg sync` | MENU の定義を取得(`--lock` で固定) |
| `zpkg pull` | レシピと zpkg 自体を更新 |
| `zpkg upgrade` | システム全体を更新 |
| `zpkg search` | パッケージ検索 |
| `zpkg info` | パッケージ情報 |
| `zpkg dependencies` | 依存関係表示 |
| `zpkg graph` | ビルドグラフ表示 |
| `zpkg explain` | 依存・選択理由の説明 |
| `zpkg verify` | 成果物の検証 |
| `zpkg describe` | チャンネル・コミットの表示 |
| `zpkg shell` | 一時的な開発環境 |
| `zpkg profile` | ユーザープロファイルの操作 |
| `zpkg system build` | システム成果物をビルド |
| `zpkg system boot` | 次の起動に設定 |
| `zpkg system switch` | 実行中に切り替え |
| `zpkg system test` | ブートローダーを変えずに試す |
| `zpkg system dry-activate` | 変更内容の表示 |
| `zpkg system rollback` | 前の世代へ戻す |
| `zpkg system generations` | 世代一覧 |
| `zpkg system describe` | 現在の世代の来歴 |
| `zpkg system diff-generations` | 2 世代の差分 |
| `zpkg system vm` / `container` | 検証用の VM・コンテナ |
| `zpkg store` | ストア管理(`verify` / `repair` / `optimise` / `size`) |
| `zpkg gc` | 不要な成果物の削除(`--free-space` など) |
| `zpkg challenge` | 複数キャッシュとローカルビルドの比較 |
| `zpkg test` | QEMU / コンテナでシステムテスト |
| `zpkg pack` / `copy` / `archive` / `publish` | 配布と移送 |
| `zpkg key` | 署名鍵の生成・認証 |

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
zpkg build firefox --no-cache --rounds 2
zpkg build firefox --check
zpkg graph firefox
zpkg explain firefox
zpkg verify firefox
zpkg challenge firefox
zpkg system vm --config ./system.scm
```

### プロファイルと開発環境

ユーザーごとのプロファイルは世代を持ち、`zpkg profile rollback` で戻せます。
`manifest.scm` はパッケージ集合を宣言し、固定には `channels.lock` を併用します。
`zpkg profile export-manifest` で現在のプロファイルから manifest を生成できます。

`zpkg shell` はプロファイルを変更せずに一時環境を作ります。`--pure` で環境変数を
初期化し、`--container` でホストから隔離できます。`ZIGNOS_ENVIRONMENT` に一時
環境のパスを設定し、プロファイルの `etc/profile.d` で `PATH` などを設定します。
`zpkg pack` は依存を含む再配置可能なバンドルを作ります。

## Init / Kernel / Bootloader と世代

カーネル更新はカーネル本体だけでは終わりません。次の一式を **1 つのシステム世代**
として管理します。

- Linux Kernel
- Kernel Modules
- Initramfs
- Firmware
- Bootloader Configuration
- Root Filesystem Configuration

init は **Finit を採用**します(2026-12-07 決定)。OpenRC は見送ります。Finit は
MIT ライセンスの小さな PID 1 で、サービス監督、runlevel、条件による順序制御、
cgroup v2、readiness 通知を備え、デスクトップ用途での採用実績もあります。

ZIGNOS は `/etc/finit.conf` と `/etc/finit.d/*.conf` のブロックをシステム定義から
生成します。`service` はデーモン、`task` / `run` は activation や一度きりの処理、
`tty` は getty に使います。起動順序は `conditions`(`pid/...`, `net/...`,
`service/<name>/ready`)で宣言し、runlevel は S(起動時)、2(マルチユーザー)、
5(グラフィカル)を使います。

サービス差分は `initctl` の status / start / stop / restart / reload で適用します。
`initctl` は JSON の status を返すため、世代間の差分計算に使えます。elogind、
D-Bus、polkit、NetworkManager、SDDM は init に依存しないため、引き続きパッケージ
として導入します。デバイス管理は libudev を利用する Mesa / libinput などのため、
**eudev を維持**します。

現行の 2026.12.06 リリースは OpenRC のまま維持し、Z-Anchor の新システムは Finit で
構築します。移行時は OpenRC のサービススクリプトを Finit ブロックへ変換し、
シリアルコンソールと QEMU で起動を確認します。変換できないサービスは一時的に
`run` ブロックから旧スクリプトを呼び出しますが、恒久的な互換レイヤーにはしません。

サービス定義は**能力(capability)ベース**にします。サービスは監視・readiness・
cgroup・再起動・依存順序などの必要な能力を宣言し、Finit バックエンドがネイティブ
機能で実装します。実装できない能力があれば**システム評価時のエラー**にし、黙って
機能を落としません。能力ベースの抽象化は、将来別の init を追加する場合の境界として
残します。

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

これは Track A(信頼済み seed から始める実用 Bootstrap)の概念図で、実際には
GCC の段階的ビルドや一時的な libc・ヘッダーの構築順序をさらに分解する必要が
あります。最初に対応するツールチェーンは **1 つに絞り**(GCC を想定)、
LLVM/Clang は後から別経路として追加します。

Bootstrap 環境を無制限に信頼せず、出所の記録、ハッシュと署名の検証、ビルド証明書
への記録、独立ビルドによる検証を進めます。

### 二段構え

- **Track A(短期)**: 信頼済みの Bootstrap seed を固定出力として取得し、
  Binutils / Headers / Compiler / libc / GCC を段階的にビルドする。最終ツール
  チェーンが seed を参照していないことを検証する。seed は `bootstrap.lock` に
  ハッシュと出所を記録し、恒久的な信頼対象にしない
- **Track B(長期)**: さらに小さな seed から Mes / Gash を経由するフルソース
  Bootstrap。x86_64 で確立してから ARM64 へ展開する

Track B が完成するまでは Track A を使い、Track A の成果物にも「seed 由来」で
あることを証明書に記録します。どの seed からどの段階を経てツールチェーンが
作られたかを、ビルド証明書の連鎖で辿れるようにします。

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
5. **Modular Architecture** — init は Finit、libc やコンパイラの選択をシステム全体の設計に組み込む

とくに 3 番目を、ZIGNOS の技術的な特徴として打ち出します。

## 追加設計項目

| 項目 | 追加する理由 |
|---|---|
| Build Plan Format | SOLVER と BUILD の API を固定する |
| Store Garbage Collection | 不要なパッケージの安全な削除 |
| /etc Management | 設定ファイルの競合・生成方法を定義 |
| /var と永続データ | 不変ストアの外側で書き換え可能な領域を定義 |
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
        "depsBuildBuild": [],
        "nativeBuildInputs": [],
        "depsBuildTarget": [],
        "depsHostHost": [],
        "buildInputs": [],
        "depsTargetTarget": [],
        "runtime": []
      },
      "addressing": "input",
      "outputs": ["out", "dev"],
      "env": {"SOURCE_DATE_EPOCH": "1700000000"}
    }
  ],
  "edges": [["<id>", "<id>"]],
  "order": ["<id>"],
  "reuse": ["/zignos/store/<hash>-glibc-2.x"],
  "register": "metadata"
}
```

`addressing` は `fixed` / `input` / `content` のいずれかで、既定は `input`。
`register: metadata` は、Output Hash・Reference Set・Derivation ID・証明書を
メタデータに記録することを意味します。

### Cross Compilation

Build / Host / Target をプランに持たせ、`zpkg build --target aarch64-linux` の
ように指定します。QEMU user-mode / binfmt とネイティブビルダーを使い分けます。

GC・`/etc`・`/var`・ビルド証明書の詳細は、それぞれ上の節で扱います。

## P0 設計課題(設計レビュー)

機能の実現可能性より、機能同士を接続したときの整合性を先に固めます。

| # | 課題 | 状態 |
|---|---|---|
| P0-1 | Derivation ID とストアパスの循環・依存モデル | 解決(4 ハッシュと 3 アドレス方式。既定は入力アドレス) |
| P0-2 | Build / Host / Target の定義不足 | 解決(9 分類。クロス設計を採用) |
| P0-3 | ビルドの純粋性と custom スクリプトの矛盾 | 解決(3 レベル) |
| P0-4 | Bootstrap の具体的な依存関係 | 解決(Bootstrap DAG と二段構え) |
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
| P1-8 | /etc の扱いが不足している | 解決(3 分類・/etc/static・mutable users) |
| P1-9 | /var と永続データの扱いがない | 解決(レイアウトとロールバック方針) |
| P1-10 | 動的リンクとストアパスの関係が不明 | 解決(ELF・RUNPATH 検証・dlopen 対応) |
| P1-11 | Store GC の安全性が不足 | 解決(GC ルートと mark-and-sweep) |
| P1-12 | パッケージ署名とビルド証明書の情報モデルが不十分 | 解決(対象別の検証モデルと署名形式) |
| P1-13 | OpenRC と Finit を同じ抽象化で扱えるとは限らない | 解決(Finit を採用、OpenRC は見送り) |

### 先行事例研究で追加した課題

| # | 課題 | 状態 |
|---|---|---|
| P1-14 | ストアのアドレス方式と自己参照の扱い | 解決(fixed / input / content) |
| P1-15 | 依存モデルがクロスコンパイルに不足 | 解決(9 分類) |
| P1-16 | ストアを守るデーモンとビルド用ユーザーがない | 解決(デーモン + ビルド用ユーザー) |
| P1-17 | 起動中の切り替えとサービス差分の仕様がない | 解決(switch / boot / test / dry-activate) |
| P1-18 | チャンネルの固定と来歴の記録がない | 解決(channels.lock と introduction) |
| P1-19 | セキュリティ更新(graft)の扱いがない | 解決(限定採用) |
| P1-20 | Bootstrap の信頼モデルが一択になっている | 解決(二段構え) |
| P1-21 | ユーザー・グループの可変性と ID の安定性 | 解決(mutable users と ID マップ) |
| P1-22 | キャッシュのアーカイブ形式と署名の詳細 | 解決(zignos-archive と Ed25519) |

## 先行事例から学んだ設計

Z-Anchor は、関数型パッケージ管理の先行実装を調査し、実績のある部品を選んで
再構成しています。名前は出さず、設計上の教訓だけをまとめます。

- **ストアのアドレス方式**: 通常のビルドは入力アドレスを既定にし、Output Hash は
  検証用に記録する。内容アドレスは自己参照の制約があるため任意機能にする
- **依存の 9 分類**: ビルド・実行・生成対象の 2 軸で依存を分類し、クロス
  コンパイルとツールチェーンを正しく扱う
- **レシピ言語は Nix 風 DSL**: 属性集合・関数・`let` の表現力を借り、fixpoint と
  評価時 IO を排除する
- **デーモンとビルド用ユーザー**: ストアの所有とビルドを分離し、ビルドがストアを
  直接壊せないようにする
- **`/etc/static` と可変ユーザー**: 宣言ファイルを symlink し、ユーザー情報は
  既存とマージする。UID/GID を安定化する
- **activation とサービス差分**: switch / boot / test / dry-activate を用意し、
  変更されたサービスだけ reload / restart する
- **サービス拡張**: サービス型が他のサービス型に設定を提供する。グローバルな
  fixpoint のマージは使わない
- **init は Finit**: 小さな PID 1 + supervisor、条件による順序、cgroup v2、
  `initctl` の JSON status を採用する
- **チャンネルロックと来歴**: レシピ集合のコミットとハッシュを固定し、設定と
  一緒にシステムへ残す
- **署名付きアーカイブ**: 決定的なアーカイブと Ed25519 署名でキャッシュを配布する
- **graft の限定採用**: セキュリティ更新だけ、依存を再ビルドせず参照を差し替える。
  `--no-grafts` で純粋な再ビルドも検証できる
- **二段構えの Bootstrap**: 信頼済み seed から始め、フルソース Bootstrap を
  長期目標にする
- **独立ビルド検証**: 複数の環境・キャッシュの結果を比較する `challenge` を用意する

一方で、次のものは採用しません。

- グローバルな fixpoint によるモジュールマージ(無限再帰・評価コスト・
  エラーメッセージの複雑さ)
- 内容アドレス方式の既定採用(自己参照の非テキスト表現に弱い)
- graft の常用(純粋性と再現性を損なう)
- `/etc` overlay の既定採用(カーネルとユーザー管理の前提が重い)
- サンドボックスの暗黙のフォールバック(隔離できない場合は失敗させる)

## ロードマップ

| 段階 | 内容 |
|---|---|
| M0 | コンポーネント分割・レシピ形式・CLI の設計確定。アドレス方式と依存 9 分類 |
| M1 | ストア + ハッシュ + サンドボックスの PoC。デーモン + ビルド用ユーザー、2 回ビルドして同一 Output Hash |
| M2 | ソルバの独立。既存 SAT を ZIGNOS SOLVER として切り出し |
| M3 | 宣言型レシピへの移行(代表 20 レシピ) |
| M4 | glibc / gcc / binutils をストアでブートストラップ。seed 参照の検査 |
| M5 | カーネル + Finit + eudev で起動する最小システム。世代切替とロールバック |
| M6 | 宣言的システムと `/etc` 生成。`/etc/static` と mutable users |
| M7 | Qt / KF6 / Plasma をストア化し、Live ISO を世代から生成 |
| M8 | 全レシピ移行、キャッシュ、GC、署名、ビルド証明書、graft、`challenge`、プロファイル、システムテスト |

M5 までで「動く純粋関数型 ZIGNOS」が見える想定です。全体は一人・片手間で
1〜2 年規模の作業になります。

## 検討中の論点

- **設定言語**(レシピ DSL の構文を再利用するかを含む)
- レシピ DSL の正確な文法(セミコロン、リスト区切り、`rec` / `with` の可否)
- ソルバと ZPKG の API 境界
- 標準ビルドシステムで表現できないパッケージの custom ビルドの範囲
- 第三者ビルド証明書の形式と検証方法
- リモートビルダーとキャッシュの信頼モデルの詳細
- graft をどのパッケージに許すかの運用ポリシー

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
