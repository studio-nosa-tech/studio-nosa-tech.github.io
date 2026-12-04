---
title: ZIGNOS と他のディストリビューションとの比較
description: ZIGNOS を Arch Linux、Gentoo、Debian、Fedora、Alpine、NixOS などと、パッケージ管理・init・リリースモデル・対象ユーザーの観点で比較します。
---

このページは、ZIGNOS がどのようなディストリビューションで、どんな用途に向くのかを
判断するための概要です。[ArchWiki の「Arch と他のディストリビューションの比較」](https://wiki.archlinux.jp/index.php/Arch_%E3%81%A8%E4%BB%96%E3%81%AE%E3%83%87%E3%82%A3%E3%82%B9%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%AF%94%E8%BC%83)
を参考に、ZIGNOS の視点で整理しました。

> **最初に**: ディストリビューションの比較は、実際に触ってみるのが一番確実です。
> このページは機能の優劣を決めるものではなく、設計の違いを知るための要約です。
> 他のディストリビューションの仕様は変わります。最新の情報は各プロジェクトの
> 公式ドキュメントを確認してください。

## ZIGNOS の立ち位置

ZIGNOS は、ツールチェーンから最小ベース、デスクトップまでを
**ゼロから組み立てるソースベースの Linux ディストリビューション**です。
Gentoo の派生ではなく、Portage や ebuild は使いません。

- パッケージ管理は独自の **zpkg**。レシピ、SAT ベースの依存解決、スロット、
  USE フラグ、VIDEO_CARDS、binpkg キャッシュ、トランザクションとロールバックを持つ
- init は **OpenRC**。systemd は使わず、eudev と elogind を組み合わせる
- 公式に用意しているデスクトップは **KDE Plasma 6 (Wayland)**。Wayland コンポジタとして **Tessa** もある
- **x86_64** のみ。BIOS / UEFI の両方で起動できる
- **stable / testing / unstable** の3チャンネルを持つローリングリリース
- プロジェクトはまだ若く、パッケージ数・コミュニティ・実績は大規模ディストリビューションより小さい

## 一覧で見る違い

| ディストリビューション | 基本 | パッケージ管理 | init | リリース | 主な特徴 |
|---|---|---|---|---|---|
| **ZIGNOS** | ソースベース（binpkg キャッシュ併用） | zpkg | OpenRC | ローリング（3チャンネル） | 独自レシピ、KDE Plasma 6、OpenRC、x86_64 |
| Arch Linux | バイナリ | pacman + AUR | systemd | ローリング | 最小構成、ArchWiki、x86_64 |
| Gentoo | ソースベース | Portage | OpenRC または systemd | ローリング | USE フラグ、多数アーキテクチャ、巨大なレシピ群 |
| Linux From Scratch | ソースベース | なし（手動手順） | 任意 | 固定手順 | 学習用。パッケージマネージャを持たない |
| Debian | バイナリ | apt / dpkg | systemd | 固定（stable）＋ testing / unstable | 大規模、長期サポート、多数アーキテクチャ |
| Fedora | バイナリ | dnf / RPM | systemd | 約6か月ごと | 新しい技術、SELinux、上流に近い |
| openSUSE Tumbleweed | バイナリ | zypper / RPM | systemd | ローリング | YaST、Btrfs スナップショット |
| Ubuntu | バイナリ | apt / dpkg | systemd | 6か月ごと / LTS | 初心者向け、巨大なエコシステム |
| Linux Mint | バイナリ | apt / dpkg | systemd | Ubuntu / LTS ベース | デスクトップ中心、初心者向け |
| Alpine Linux | バイナリ | apk | OpenRC | stable / edge | musl、BusyBox、軽量、コンテナ |
| Void Linux | バイナリ | XBPS | runit | ローリング | 軽量、シンプル、glibc / musl |
| NixOS | 宣言型 | Nix | systemd | stable / unstable | 再現性、世代管理、ロールバック |

ZIGNOS は「ソースから作る」点では Gentoo や LFS に近く、「ローリングで
バイナリも使える」点では Arch や Void に近い立場です。ただし、init・
パッケージマネージャ・対応アーキテクチャ・デスクトップの選択は独自です。

## ソースベース: Gentoo と LFS

### Gentoo

Gentoo は Portage と USE フラグを使う、成熟したソースベースの
ディストリビューションです。OpenRC と systemd のどちらも選べ、多数の
アーキテクチャと巨大なレシピ群を持ちます。ビルド時間と引き換えに、
きめ細かなビルド設定ができます。

ZIGNOS との違い:

- ZIGNOS は Gentoo ベースではなく、独自のブートストラップと zpkg を使う
- ZIGNOS は **OpenRC 固定**。systemd は選べない
- ZIGNOS はレシピ数が少なく、公式デスクトップは KDE Plasma 6 が中心。
  Wayland コンポジタの Tessa もある
- その代わり、依存解決・binpkg・トランザクション・署名・来歴を zpkg に統合している

### Linux From Scratch (LFS)

LFS は「Linux を自分で組み立てる」ための書籍と手順で、一般的な
ディストリビューションのようにパッケージマネージャで運用するものではありません。
ZIGNOS はベースシステムの構築手順に LFS の考え方を参考にしていますが、
その上に zpkg・レシピ・チャンネル・リリース管理を載せ、継続的に運用できる
ディストリビューションにしています。

## ローリングリリース: Arch、Tumbleweed、Void

### Arch Linux

Arch は x86_64 向けのバイナリローリングディストリビューションです。
pacman と AUR、最小構成、ArchWiki で知られ、自分でシステムを組み立てる
文化があります。公式リポジトリと AUR の組み合わせは非常に大きく、
最新のソフトウェアをバイナリで得やすいのが強みです。

ZIGNOS との違い:

- ZIGNOS はソースビルドが基本。binpkg キャッシュは使えるが、Arch のような
  大規模な公式バイナリリポジトリと AUR はない
- ZIGNOS は OpenRC。Arch は systemd
- ZIGNOS はレシピと USE / VIDEO_CARDS を自分で調整できる。Arch は
  パッケージ済みバイナリを中心に使う
- ZIGNOS の方がプロジェクトとしては小さく、パッケージの網羅性は低い

### openSUSE Tumbleweed

Tumbleweed は zypper と RPM を使うバイナリローリングディストリビューションで、
YaST による管理と Btrfs スナップショットが特徴です。ZIGNOS のような
ソースベースではなく、GUI 管理ツールとスナップショットを重視する場合に
向きます。

### Void Linux

Void は XBPS と runit を使う、軽量なバイナリローリングディストリビューションです。
glibc と musl の両方を用意し、シンプルさを重視します。ZIGNOS は OpenRC と
zpkg を使い、KDE Plasma 6 を含むデスクトップを公式に用意する点が異なります。

## 固定リリース: Debian、Fedora、Ubuntu、Mint

Debian、Fedora、Ubuntu、Linux Mint は、定期的なリリースサイクルを持つ
バイナリディストリビューションです。ZIGNOS は固定の「バージョン番号付き
リリース」ではなく、3つのチャンネルを昇格させるローリングモデルです。

- **Debian** — 安定性と巨大なパッケージ群、長期サポート。ZIGNOS より
  パッケージの網羅性が高く、systemd 前提のソフトウェアも多い
- **Fedora** — 新しい上流技術を早く取り入れ、SELinux を標準で使う。
  約6か月ごとのリリース
- **Ubuntu** — Debian を基盤に、初心者向けの導入と LTS を提供。
  ZIGNOS よりデスクトップの選択肢と商用サポートが広い
- **Linux Mint** — Ubuntu / Debian を基盤にしたデスクトップ重視の選択肢

ZIGNOS の stable は LTS 的なカーネルとデスクトップを中心にしつつ、
testing / unstable で次の版を検証します。固定リリースのように
「この版は何年間サポートされる」という保証はありません。

## 軽量・コンテナ: Alpine

Alpine は musl libc と BusyBox、apk、OpenRC を使う軽量ディストリビューションで、
コンテナイメージとしても広く使われています。ZIGNOS は glibc と GNU ツールチェーン、
zpkg を使い、デスクトップを含むシステムを想定しています。コンテナの
ベースイメージとしての小ささでは Alpine に分があります。

## 宣言型: NixOS

NixOS は Nix 言語でシステム全体を宣言し、世代管理とロールバックを行う
ディストリビューションです。ZIGNOS の zpkg にもトランザクションと
ロールバックはありますが、NixOS のようにシステム構成そのものを
宣言的に再現する設計ではありません。設定の再現性を最優先するなら
NixOS、OpenRC と独自レシピでシステムを組み立てたいなら ZIGNOS です。

## ZIGNOS が向く人

- OpenRC と systemd 以外の init 構成を試したい
- ソースとレシピを読み、USE / VIDEO_CARDS を自分で調整したい
- KDE Plasma 6 を Wayland で使いたい
- 小規模なプロジェクトで、パッケージ管理の内部まで理解したい
- x86_64 のデスクトップ / 開発機で、自分でビルドすることを許容できる

## ZIGNOS が向かない人

- Arch の AUR や Debian の巨大なバイナリリポジトリをそのまま使いたい
- systemd 前提のソフトウェアを多数使う
- x86_64 以外、32-bit、musl を必要とする
- NVIDIA プロプライエタリドライバを公式サポートで使いたい
  （ZIGNOS は公式レシピに含みません）
- インストール後は自動更新だけに任せ、管理をほとんどしたくない
- 商用サポートや大規模コミュニティの実績を必要とする

## 比較の限界

- このページは 2026-12-02 時点の概要です。各ディストリビューションの
  リリースモデル・パッケージ管理・対応アーキテクチャは変わります
- パッケージの品揃えや性能は、用途・ハードウェア・ビルド設定で大きく変わります。
  ベンチマークや優劣の断定ではありません
- ZIGNOS はアルファ段階のプロジェクトです。未実装の機能や制限は
  [制限・未実装](/docs/faq/limitations/) にまとめています
- 他のディストリビューションの詳細は、それぞれの公式ドキュメントを参照してください

## 参考

- [ArchWiki: Arch と他のディストリビューションの比較](https://wiki.archlinux.jp/index.php/Arch_%E3%81%A8%E4%BB%96%E3%81%AE%E3%83%87%E3%82%A3%E3%82%B9%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%AF%94%E8%BC%83)
- [DistroWatch](https://distrowatch.com/)
- [ZIGNOS 概要](/docs/overview/)
- [ZIGNOS の哲学](/docs/philosophy/)
- [ZIGNOS の原則](/docs/principles/)
- [インストール](/docs/install/)
