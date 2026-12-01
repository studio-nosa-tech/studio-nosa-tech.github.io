---
title: インストール FAQ
description: ZIGNOS のインストールでよくある質問。Live ISO の GUI/TUI インストーラ、stage3、Secure Boot、WiFi、root パスワード。
---

## ZIGNOS のインストーラ ISO はありますか?

はい。**Live 2026.11.29 (Alpha)** の ISO を
[ダウンロードページ](/download/#live)で公開しています。
KDE Plasma 6 デスクトップと **GUI インストーラ (Qt6/QML)** を含み、
BIOS / UEFI の USB から起動できます。オフラインインストールは
Testing + KDE Plasma 6 をそのままディスクへコピーします。
オンラインインストールは準備中です。

Live のアプリケーションメニューには、従来の TUI インストーラ
(`zignos-installer`)もフォールバックとして残しています。

## stage3 tarball はどこから入手しますか?

[ダウンロードページ](/download/)(GitHub Releases)から取得できます。
現在の stage3 は **r22 / 64 パッケージ / 約 1066 MiB** です。
開発者は `zignos-build/make-stage3.sh` でも生成できます。ファイル名・サイズ・
SHA-256 は[現在のリリース](/releases/current/)と `/releases.json` に記録されます。

## Live と stage3 のどちらを使えばいいですか?

- **Live ISO** — 最短で KDE Plasma デスクトップまで到達したい。ネットワーク
  なしでインストールしたい。GUI でディスク・ユーザー・地域を設定したい
- **stage3** — 最小 CLI から自分で組み立てたい。チャンネル・ディスク構成・
  パッケージを自由に選びたい。サーバー用途や学習向け

詳しい比較は[実機インストール](/docs/install/)の冒頭にあります。

## Secure Boot を有効にしたままインストールできますか?

できません。GRUB とカーネルは署名されていないため、ファームウェア設定で
Secure Boot を無効にしてください。Live ISO も stage3 も同じです。

## BIOS と UEFI のどちらでも入れられますか?

はい。Live ISO は BIOS / UEFI の USB 起動に対応しています。stage3 の手動
インストールでは、UEFI は GPT + ESP(FAT32)、BIOS は MBR を使います。
ディスクのレイアウトは[インストールガイド](/docs/install/)の表を参照してください。

## GUI インストーラが起動しません

デスクトップの「Install ZIGNOS」アイコン、またはターミナルで
`sudo zignos-installer-gui` を実行してください。GUI が使えない場合は、
アプリケーションメニューから **Install ZIGNOS (TUI)** を起動するか、
ターミナルで `sudo zignos-installer` を実行します。

## root のパスワードが分かりません

Live セッションの `live` ユーザーは `live` / `live` でログインできます。
stage3 の root はロックされているため、chroot に入って `passwd` で設定します。
インストール後にログインできない場合は、Live ISO または SystemRescue から
root パーティションをマウントして `chroot` し、`passwd` を実行してください。

## WiFi が使えません

WiFi にはファームウェアと `wpa_supplicant` が必要です。NetworkManager を使う場合は
`zpkg install networkmanager-wifi` でまとめて導入できます。有線専用なら
`zpkg install networkmanager` だけでも構いません。詳細は
[インストールガイド](/docs/install/)の WiFi 節を参照してください。

## 起動時に GRUB のメニューが出ません

UEFI では ESP の `/EFI/ZIGNOS/grubx64.efi`、BIOS ではディスクの MBR に GRUB が
入っている必要があります。`grub-install` の対象と `grub.cfg` の
`/boot/vmlinuz-...` を確認してください。UEFI の NVRAM 登録が必要な場合は
`efibootmgr` を使います。

## インストール後にネットワークへつながりません

`ip addr` で NIC を確認し、DHCP を使う場合は `dhcpcd` を有効にします。
NetworkManager を使う場合は `rc-update add networkmanager default` を実行し、
`nmcli` または `nmtui` で接続します。Live からインストールしたシステムは
NetworkManager が入っています。
