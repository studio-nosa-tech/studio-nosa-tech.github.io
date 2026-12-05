---
title: 歴史
description: KISS Linux のパッケージマネージャを参考にした LFS 向け zpkg から、ZIGNOS が独自のディストリビューションになるまでの歩み。
---

ZIGNOS は、最初からディストリビューションだったわけではありません。出発点は、
Linux From Scratch のビルドを扱うための小さなパッケージマネージャでした。

## LFS のためのパッケージマネージャ

Linux From Scratch の手順でシステムを組むと、同じビルドを何度も手で繰り返す
ことになります。これをパッケージマネージャに任せられないか、というのが最初の
動機でした。参考にしたのは KISS Linux の `kiss` です。

- レシピはディレクトリとシェルスクリプト
- 特別な DSL を持たない
- 余計な抽象化をしない
- 単一バイナリで完結する

この KISS 的な最小構成が **zpkg** の原型になりました。最初の `zpkg v0` は、
まさに LFS のビルドを扱うための道具でした。

## zpkg v0 からベースシステムへ

2026-11-15 前後、`zpkg v0` が動き、LFS 13.1-systemd の手順をなぞる cross
bootstrap に組み込まれます。

- stage0/1 の cross ツールチェーン
- chroot 後の zpkg による最終システム構築
- ベースシステムの全レシピ化
- kernel + initramfs + rootfs の起動イメージ
- OpenRC の導入

ここで systemd を使わない構成が確定し、ZIGNOS は「LFS のためのツール」から
「自分のディストリビューション」へ舵を切ります。installer による自己インストール、
dhcpcd と SSH、doas、seed 方式もこの時期に揃いました。

## ディストリビューションとして自立

次の段階で、zpkg はただのビルドツールではなくなります。

- DB schema 2、world、`zpkg upgrade`
- USE フラグ、`package.use`、IUSE
- レシピフック、トランザクション
- slots、binpkg、`zpkg sync`
- `base.list` によるベース定義
- `/usr` の完全な zpkg 管理

initramfs、UEFI、GRUB、stage3 もこの流れで整い、2026-11-17 に最初の alpha
**2026.11.17-alpha** を公開しました。

## パッケージマネージャの進化

配布を始めると、zpkg に必要なものが増えていきます。

- 依存解決(バージョン制約、provides、conflicts、USE 制約)
- Ed25519 署名と検証
- bubblewrap によるビルド隔離
- 再現可能ビルド、provenance、SPDX SBOM
- stable / testing / unstable の3チャンネル
- `release.json` によるリリース情報の一元化
- SAT ベースの依存解決(zpkg 0.4.0)
- ZIGNOS MENU オーバーレイ(0.5.0)
- `zpkg bump` による上流バージョン追従(0.6.x)

KISS から出発した小さなパッケージマネージャは、独自の依存解決・署名・再現性・
配布チャンネルを持つところまで来ました。

## デスクトップと配布

2026-11-20 以降は、ZIGNOS を「起動するだけのシステム」から「使えるデスクトップ」に
していく時期です。

- KDE Plasma 6 / Wayland
- Qt 6、KF6、KWin
- PipeWire / WirePlumber、UDisks2、NetworkManager
- SDDM と Plasma Login Manager
- Spectacle、kio-extras、KDE アプリ
- Tessa(Zig/wlroots)、Flatpak、日本語入力
- Live ISO、TUI インストーラ、Qt6/QML の GUI インストーラ
- オフラインコピーとオンラインインストール
- BIOS / UEFI、eMMC / NVMe

2026-11-24 に正式版 **2026.11.24**、2026-11-29 に GUI インストーラ付きの
**Live 2026.11.29** と stage3 r22 を公開しました。

## 現在地

今の ZIGNOS は、次のような状態です。

- zpkg **0.6.7**
- stable / testing / unstable の3チャンネル
- stage3 と Live ISO の両方で配布
- Plasma 6 デスクトップと GUI インストーラ
- レシピは 1,300 以上
- サイト、フォーラム、Discord

そして 2026-12-05、原則の頂点に **「過度なシンプルは逆効果である」** を置きました。

最初は KISS の最小主義から始まりました。けれど、シンプルさのために選択肢を奪い、
内部を見えなくすると、壊れたときに自分で直せなくなります。ZIGNOS が目指している
のは「何もないこと」ではなく、**複雑さを理解して自分で管理できること**です。

最初の「LFS のビルドを楽にする道具」から、ここまで来ました。
