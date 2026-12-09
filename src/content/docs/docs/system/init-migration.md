---
title: OpenRC → Finit 移行計画
description: ZIGNOS の init / サービス管理を OpenRC から Finit へ移行する検討中の計画。現状の依存、サービス対応、互換コマンド、フェーズ、受け入れ条件。
---

:::caution[検討中（2026-12-10）]
現行の **stable / testing は OpenRC** のままです。この計画は **unstable での検証を
前提とした検討案**で、内容は変更される可能性があります。stable を途中で
差し替える予定はありません。
:::

## 目的

PID 1 とサービス管理を OpenRC から **Finit** へ置き換えることを検討しています。
ねらいは次のとおりです。

- 宣言的なサービス定義（`finit.conf` / `finit.d/*.conf`）に統一する
- shell 製 init スクリプトと runlevel の symlink 群を減らす
- 軽量・高速起動・監視（supervision）を標準で持つ
- 最小イメージでもデスクトップでも同じ仕組みを使う

「必要なものだけを持つ」「中身を説明できる」という ZIGNOS の原則に合いますが、
init はシステムの土台なので、検証と移行手順を重視します。

## 現状の OpenRC 依存

- `/sbin/init` → `/usr/sbin/openrc-init`
- 基本サービス（`initscripts/init.d/`、14）:
  chronyd, console, console-vga, crond, dbus, dhcpcd, elogind, mdev,
  nftables, polkit, root-rw, sshd, udev, wpa_supplicant
- パッケージ固有（4）: sddm, plasmalogin, upower, networkmanager
- OpenRC 本体、`rc-update` / `rc-service` / `rc-status`、`openrc-shutdown`
  （`zignos-power` が使用）

合計 **18 サービス**。移行対象はこの範囲に集中しています。

## Finit 側の設計

### 配置と有効化

- パッケージは `/etc/finit.d/available/<service>.conf` を出す（無効状態）
- `rc-update add` 相当で `/etc/finit.d/<service>.conf` に symlink し、
  `initctl reload` で反映
- 既定で有効なサービス（udev / console / root-rw など）は `initscripts` が
  最初から symlink を張る
- runlevel は stanza の `[S]` / `[2]` で表現する。`S` は sysinit、
  `2` は通常起動。ログイン用（sddm / plasmalogin）は `2` の後半に置く

### サービス対応表（案）

| OpenRC | Finit | runlevel | 備考 |
|---|---|---|---|
| udev | `service` | S | `udevd --resolve-names=never`、coldplug は `task` |
| root-rw | `task` | S | initramfs が ro mount した root を remount rw |
| console / console-vga | getty 設定 | S/2 | ttyS0 / tty1 |
| dbus | `service` | 2 | `dbus-daemon --system --nofork` |
| elogind | `service` | 2 | dbus の後 |
| polkit | `service` | 2 | dbus の後 |
| NetworkManager | `service` | 2 | dbus / polkit の後 |
| wpa_supplicant | `service` | 2 | opt-in |
| dhcpcd | `service` | 2 | opt-in |
| sshd | `service` | 2 | opt-in |
| chronyd | `service` | 2 | opt-in |
| crond | `service` | 2 | opt-in |
| nftables | `task` | 2 | ルール適用は一回 |
| upower | `service` | 2 | dbus の後 |
| sddm | `service` | 2 | dbus / elogind / polkit の後 |
| plasmalogin | `service` | 2 | 同上 |
| mdev | `service` | S | フォールバック。既定は無効 |

依存順序は runlevel と条件で表現し、足りない箇所だけ待機タスクを使います。

### 互換コマンド

`initscripts` に薄いラッパーを同梱します。

- `rc-service <svc> start|stop|restart|status` → `initctl`
- `rc-update add|del <svc> <runlevel>` → `finit.d/available` と `finit.d` の
  symlink 操作 + `initctl reload`
- `rc-status` → `initctl status` の一覧整形
- `zignos-power` → `initctl poweroff` / `initctl reboot`
- `openrc-shutdown` は使わない

`#!/sbin/openrc-run` のスクリプトは、必要な前処理だけを小さな wrapper に
切り出し、本体は Finit の `service` から直接起動します。

## フェーズ

### Phase 0: 最小起動（unstable）
- `finit` レシピと `finit-services`（udev / root-rw / console）
- 互換ラッパー（`rc-service` / `rc-update` / `rc-status`）
- QEMU で「GRUB → kernel → initramfs → switch_root → finit → udev →
  root rw → console」を確認
- 起動時間とログを OpenRC 版と比較

### Phase 1: ベースサービス
- dhcpcd / sshd / chronyd / crond / nftables の start/stop/restart/status
- enable/disable と再起動後の永続性
- `zignos-power` の poweroff / reboot
- 異常終了時の supervision

### Phase 2: デスクトップ
- dbus / elogind / polkit / NetworkManager / upower
- SDDM / plasmalogin / Plasma ログイン
- 日本語入力、音声（PipeWire は XDG autostart のまま）
- ロック画面、電源メニュー、再起動 / シャットダウン

### Phase 3: 配布物
- stage3 / Live ISO / インストーラ（TUI / GUI）
- ドキュメント（サービス有効化、緊急時の復旧）
- リリースノートと既知の制限

### Phase 4: 既存機の移行
- 既定化する場合は **次期メジャー**で。既存機は**再インストールを推奨**
- 希望者向けに移行ツールを任意で提供
- 移行前のバックアップと OpenRC に戻す手順を文書化

## 受け入れ条件

- BIOS / UEFI、stage3 / Live / インストール先で起動する
- 18 サービスの start / stop / restart / status と enable / disable が
  OpenRC 版と同等に動く
- 再起動後も有効化状態が維持される
- Plasma ログイン、ネットワーク、SSH、電源操作が動く
- 起動時間とメモリ使用量が OpenRC 版より悪化しない
- 失敗時に OpenRC へ戻せる（イメージまたは手順）

## リスクと対策

| リスク | 対策 |
|---|---|
| Finit の reload / restart 挙動 | サービス定義を不変に保ち、変更は明示的な再起動として扱う |
| 依存順序の表現不足 | runlevel・条件・待機タスクで表現し、起動ログで検証 |
| `rc-*` 互換の抜け | ラッパーのテストと移行表を用意 |
| デスクトップ回帰 | unstable で Phase 2 を先行検証。大きければ stable は OpenRC のまま |
| 既存機の移行失敗 | 再インストール推奨。移行ツールは任意・バックアップ前提 |
| Finit の成熟度 | QEMU / 実機で長期検証し、Phase 2 後に判断 |

## 現時点の扱い

- 配布中の ZIGNOS は **OpenRC** です。この計画はまだ適用されていません
- 進捗と判断は [ロードマップ](/docs/roadmap/) とニュースで案内します
- サービス管理の現行手順は [サービス (OpenRC)](/docs/system/services/) を参照してください
