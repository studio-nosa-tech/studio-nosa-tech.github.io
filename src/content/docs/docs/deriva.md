---
title: DERIVA — Derivation-based Functional System
description: ZIGNOS を入力から再構成する DERIVA (Derivation-based Functional System) の設計と現在の実装状況。不変ストア、SAT 解決、サンドボックスビルド、世代ブート、永続ルート、自己ホストツールチェーン。
---

:::caution[ZIGNOS から分離されました（2026-12-10）]
このプロジェクトは ZIGNOS から離れた別のプロダクトとなりました。そのため、今後このページでは更新されません。
:::

**DERIVA**（Derivation-based Functional System）は、ZIGNOS を
「`/usr` にパッケージを書き込むディストリ」から
**入力からシステム全体を再構成できるディストリ**へ移行するプロジェクトでした。
旧称は Project Z-Anchor です。

以下は分離時点（2026-12-09）の記録です。

:::note[分離時点の状態（2026-12-09）]
設計だけでなく、実際にビルド・起動・世代切替・GC まで動作していました。
一方で、完全な空ストアからの再現性（`--repeat 2`）とデスクトップは未完成でした。
:::

## 基本原則

| 原則 | 実装 |
|---|---|
| ビルド | 原則としてソースからビルド |
| 純粋性 | 宣言された入力だけに依存 |
| 再現性 | 同一入力から同一 Output Hash を目指す |
| パッケージ | 不変・ハッシュベース |
| 依存関係 | SAT で明示的に解決 |
| システム管理 | `operating-system` による宣言的設定 |
| 更新 | 世代単位でアトミックに切替 |
| ロールバック | 旧世代を保持 |
| ビルド環境 | bubblewrap + ビルド用ユーザーで隔離 |

```
Recipe → Derivation → Build Plan → Build Root → Store → Generation → Boot
```

## コンポーネント

| コンポーネント | リポジトリ | 役割 |
|---|---|---|
| SYSTEM | `ZIGNOS-SYSTEM` | `operating-system` の評価、`/etc`・ユーザー・サービス生成、activation |
| ZPKG | `zpkg-ANCHOR` | CLI、ビルド投入、システム操作 |
| MENU | `ZIGNOS-MENU-ANCHOR` | Nix 風 DSL、レシピ評価、Canonical JSON |
| BUILD | `ZIGNOS-BUILD-ANCHOR` | sandbox、ビルドデーモン、ELF fixup、ソース取得 |
| SOLVER | `ZIGNOS-SOLVER` | CDCL SAT、複数バージョン、unsat core |
| STORE | `ZIGNOS-STORE` | 不変ストア、TreeHash、参照、GC |
| GENERATIONS | `ZIGNOS-GENERATIONS` | 世代レコード、switch / rollback |
| LINUX SYSTEM | `ZIGNOS-LINUX-SYSTEM` | カーネル、Finit、GRUB、QEMU、ルートイメージ |

SOLVER は ZPKG から独立しています。

## 現在の実装状況

### 完了

- **M0–M2**: DSL、ストア、sandbox、SAT ソルバ
- **M4a/M4b**: m4 / bison / flex / bc / binutils、glibc、GCC stage1/2、native GCC、final toolchain
- **M5**: Finit + eudev 起動、Linux 6.18.66、GRUB BIOS/UEFI、世代ブート、永続 rw ルート、virtio/NVMe/AHCI
- **M6（部分）**: サービス差分、`initctl` 計画・適用、`switch`/`test` への統合、live initctl の QEMU 検証
- **M8（部分）**: mark-and-sweep GC、`gc-roots`、source keep、`--repeat` の基盤

### 実測済み

- 空ストアから 19 ノードの通しビルド（m4 → bison/flex → binutils → GCC stage1 → glibc pass1 → GCC stage2 → glibc pass2 → native GCC → final toolchain）に成功
- `gcc-final` は `/toolchain` 参照ゼロ、hosted hello 実行成功
- glibc 2.44 は pass1/pass2/glibc3 で同一 Output Hash を確認
- QEMU で BIOS/UEFI の GRUB → カーネル → initramfs → `switch_root` → Finit → サービス → poweroff
- 同一ディスクの再起動で `/var` の boot counter が 1 → 2 に永続化
- 起動中の Finit に `initctl restart` を適用（`ZANCHOR-INITCTL: ok`）

### 未完成

- GCC stage2 の `--repeat 2` が `g++-mapper-server` の `.strtab` 非決定性で停止中
- 完全な final toolchain の再現性確認
- モジュール / depmod / firmware
- デスクトップ（Qt / KF6 / Plasma）と Live ISO の世代生成
- 自動ブート失敗ロールバック

## レシピ DSL

レシピは Nix を参考にした独自 DSL で、正格評価・関数・`let`・`import`・
文字列補間・属性集合を持ちます。評価時の IO は禁止し、ソースは `source` 宣言で
取得します。設定言語はレシピ DSL のコアを再利用します。

```nix
package {
  name = "zlib";
  version = "1.3.2";
  source = { url = "..."; hash = "sha256:..."; };
  build = { system = "cmake"; purity = "strict"; };
  dependencies = { buildInputs = [ "glibc" ]; };
  outputs = { out = { paths = [ "**" ]; }; };
}
```

## ストアと世代

- ストアは入力アドレス方式で、`.zignos-meta` に Derivation ID・Output Hash・
  References を保持
- 既存パスへの再登録は Output Hash を比較し、不一致なら拒否
- 世代は `system-N` として保持し、GRUB 設定に kernel/initrd と
  `ZANCHOR-BOOT-GENERATION` を書き出す
- GC は世代・`gc-roots`・明示 keep を root に mark-and-sweep

## 起動と運用

```text
GRUB → bzImage → initramfs → switch_root → Finit
     → udev/coldplug → サービス → poweroff/login
```

永続ルートは ext4 rw。`/boot/zignos/generation-N` に世代ごとの kernel/initrd を
置き、`/zignos/store` と `/zignos/profiles` を保持します。

## 次のマイルストーン

1. GCC mapper の決定性修正と `--repeat 2` 完全通過
2. モジュール / depmod / firmware と実機ストレージ
3. M6 のサービス差分・ユーザー管理・`/etc/static` の完成
4. 宣言型レシピ移行（代表レシピ）
5. Qt / KF6 / Plasma と世代からの Live ISO
6. GC・署名・バイナリキャッシュ・システムテスト

詳細な設計は [設計資料](https://github.com/studio-nosa-tech/zignos/blob/main/docs/design-functional.md)
を参照してください。
