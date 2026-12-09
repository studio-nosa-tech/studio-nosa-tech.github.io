---
title: 制限・未実装
description: ZIGNOS 2026.12.06 時点の既知の制限。配布、Secure Boot、暗号化、実機 GPU、署名、Live インストーラの現状。
---

ZIGNOS は 2026.12.06 に **stage3 r23** を公開しました。以下は 2026-12-06 時点の既知の制限です。

## 配布

- stage3 は [ダウンロード](/download/)(GitHub Releases)から取得できます
- **Live ISO** を [ダウンロード](/download/#live)で公開しています。KDE Plasma 6 と
  GUI インストーラ (Qt6/QML) を含み、BIOS / UEFI の USB から起動できます
- Live のインストールは **オフライン**(Testing + KDE Plasma 6 のコピー)と
  **オンライン**(stable stage3 + 選択パッケージのソースビルド)に対応しています
- オンラインは stable のみです。testing / unstable はインストール後に
  `zpkg sync` → `zpkg channel` → `zpkg upgrade` で切り替えます
- 公開 binpkg リポジトリは運用していません。オンラインの Plasma などは
  ソースビルドのため時間がかかります

## セキュリティ

- **Secure Boot 非対応**。GRUB とカーネルは署名されていません
- 公式署名鍵はまだ運用しておらず、配布物は未署名です
- **LUKS / TPM 非対応**。公式インストール手順は暗号化なしです

## ハードウェア

- 対応アーキテクチャは **x86_64 のみ**
- QEMU の virtio-gpu / qxl で Live とインストール先の Plasma を確認しています。
  実機 GPU での Plasma / SDDM / PLM の目視確認は継続中です
- AMD / NVIDIA GPU での実機動作確認は未実施です。NVIDIA は nouveau のみで、
  プロプライエタリドライバは公式リポジトリに含まれません
- eMMC / NVMe へのインストールに対応しましたが、KVM / 実機でのフルインストール
  検証は残っています
- WiFi は `linux-firmware` と `wpa_supplicant` が必要です。検証済みの一部
  チップ以外は実機確認が残っています
- Xwayland の GLX は有効ですが、実機 GPU での確認は残っています

## ソフトウェア

- stage3 は CLI のみで、エディタ / SSH / DHCP / WiFi / man は含まれません
- Live ISO には KDE Plasma 6、KDE アプリ、NetworkManager、PipeWire、
  fcitx5 + Mozc、Flatpak、GPU ドライバが含まれます
- デスクトップの日本語 UI 翻訳は未対応です(Noto CJK / IPAex フォントによる
  表示は対応)
- systemd は使いません。systemd 依存のソフトウェアはそのままでは動かない場合があります
- PipeWire の Bluetooth / RTKit 連携は未導入です
- Live のログインは SDDM、オフラインで入れたシステムは
  Plasma Login Manager、オンラインの stable は SDDM です。
  SDDM と PLM は同時に有効化できません
- オンラインはソースビルドです。Plasma まで入れると 8〜15 時間・20〜30 GB
  かかる場合があります。最小構成は 30〜60 分です
- オンラインの WiFi は Live 内の WiFi ファームウェアを使います。実機での
  チップ対応検証は継続中です
- オンラインのソフトウェア選択は KDE Plasma / KDE アプリ / Tessa /
  Flatpak / 日本語入力 / SSH / NetworkManager + WiFi の組み合わせです

## 運用

- セット全体を1トランザクションでロールバックする機能はありません。
  インストール失敗はパッケージ単位で戻します
- `zpkg sync` はツリー全体を置き換えます。1チャンネルだけを更新する
  コマンドはありません
- `zpkg orphans` は world からの実行時依存 closure を全 slot で計算します。依存アトムは名前・スロット・provides 名で照合し、バージョン制約は満たしている前提です
- stage3 r23 の同梱 zpkg は 0.6.7 です。現在のレシピツリーの zpkg も
  0.6.7 なので、`zpkg sync` と `zpkg upgrade` で更新してください

最新の状況は [ロードマップ](/docs/roadmap/) と [ニュース](/news/) を参照してください。
