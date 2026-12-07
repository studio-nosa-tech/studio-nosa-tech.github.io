---
title: Project Z-Anchor — 純粋関数型アーキテクチャ(構想)
description: ZIGNOS を「入力からシステム全体を再構成できるディストリ」へ移行する Project Z-Anchor の構想。不変ストア、明示的な依存、ハッシュ管理、世代切替。
---

:::caution[検討中]
このページは **2026-12-07 時点の計画**です。実装は未着手で、設定言語を含む
主要な選択肢はまだ決まっていません。現行の ZIGNOS(2026.12.06)は従来どおり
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

とくに重要なのは、ビルドを関数として扱うことです。

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

同じ入力に対して同じ出力を返すことが「純粋性」であり、出力をハッシュで
識別することが「不変ストア」であり、出力の集合を世代として切り替えることが
「アトミックな更新」になります。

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

### ZIGNOS SOLVER を独立させる

現在の zpkg はパッケージの取得とインストールを中心にしています。
Project Z-Anchor では、**依存関係の解決とビルドグラフの生成を独立した
コンポーネント**にします。

- ソルバは「何を、どの順で、どの入力でビルドするか」だけを決める
- ZPKG はその結果を受けて取得・導入・問い合わせを担当する
- これにより ZPKG 自体を比較的小さく保てる

既存の SAT リゾルバ(`internal/sat`)は、このソルバの土台として再利用します。

## ストアと世代

```
/z/store/<hash>-hello-2.12/          # パッケージ(読み取り専用・コンテンツアドレス)
/z/store/<hash>-hello-2.12.drv.json  # 入力の完全な記録
/z/var/generations/7 -> /z/store/<hash>-system
/z/var/current -> generations/7
/run/current-system -> /z/var/current
/etc -> /run/current-system/etc      # 生成物。手編集しない
```

`zignos switch` は新しい世代をビルドして切り替え、失敗すれば 1 つ前の世代へ
戻します。GRUB にも世代ごとのエントリが並ぶので、起動時に選べます。

## ロードマップ

| 段階 | 内容 |
|---|---|
| M0 | コンポーネント分割の設計確定(ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS) |
| M1 | ストア + 派生ハッシュ + サンドボックスの PoC。2 回ビルドして同一ハッシュを実証 |
| M2 | ソルバの独立。既存 SAT を ZIGNOS SOLVER として切り出し、ビルドグラフを出力 |
| M3 | glibc / gcc / binutils をストアでブートストラップ |
| M4 | カーネル + OpenRC + eudev で起動する最小システム。世代切替とロールバック |
| M5 | 宣言的サービスと `/etc` 生成 |
| M6 | Qt / KF6 / Plasma をストア化し、Live ISO を世代から生成 |
| M7 | 全レシピの入力宣言化、バイナリキャッシュ、GC、署名 |

M4 までで「動く純粋関数型 ZIGNOS」が見える想定です。全体は一人・片手間で
1〜2 年規模の作業になります。

## 検討中の論点

- **設定言語**: TOML + モジュール / Scheme / Nix 互換 DSL を比較中
- コンテンツアドレスと入力アドレスの併用方法(グラフ計算と early cutoff)
- ソルバと ZPKG の API 境界
- クロスビルドと `nativeBuildInputs` の分離をどこまでやるか
- `/etc` の生成物とパッケージが置くファイルの衝突をどう扱うか
- ユーザープロファイル(Nix の `nix-env` 相当)を入れるか
- リモートビルダーとキャッシュの信頼モデル

## 現行との関係

移行は一気に切り替えません。現行の zpkg・レシピ・サンドボックス・SAT リゾルバは
土台として再利用し、新方式は別コマンド・別ツリーで並行開発します。
2026.12.06 のリリースは移行完了まで従来どおり利用できます。

関連: [ビルド環境の隔離](/docs/build-sandbox/) ·
[再現可能ビルド](/docs/reproducibility/) ·
[zpkg 設計](/docs/design-pkg/) ·
[ロードマップ](/docs/roadmap/)
