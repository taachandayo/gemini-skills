---
name: app-store-compliance
description: App Store / Google Play へ提出する前のコンプライアンス監査プレイブック（審査落ちパターンの検出、プライバシー申告と実装の一致、同意モーダル等の確認）。アプリをストアに提出・公開する話が出た時に使う。Run a pre-submission compliance audit before uploading a mobile app to the Apple App Store or Google Play.
---

# app-store-compliance（入口）

このフォルダ自体がプレイブックの ROOT。本体の手順は次の2件にあり、使う前に該当する方を読むこと：

- 全体監査：`skills/app-store-compliance/SKILL.md`（提出前の総合監査と重大度順の修正計画）
- コマンド版：`skills/app-store-audit/SKILL.md`（プロジェクトパスを指定して回す版）

参照データは `data/`（rejection-patterns.json 等）、解説は `docs/` と `references/`、補助ツールは `scripts/` にある。パスはすべてこのフォルダ（ROOT）からの相対で解決する。

## うちでの使用条件（2026-11-30 監査の条件付き合格に基づく）

1. **インストーラ類は使用禁止**：install.sh / install_harness.py 等は配置から除外済みで、このフォルダに存在しない。導入・更新は手作業コピーのみ
2. **フック連携は使わない**：プラグイン登録はしない。plugin.json の PreToolUse 宣言は不活性なコピーのまま置いてあるだけで、有効化しない
3. **スクリプトは未実行・未実測**：実際にスクリプトを実作業で使う前に、合成素材で1回実測してから使うこと（うちの標準手順）
4. pull-metadata は本人のストア認証を使う前提のツール。認証情報はリポジトリ側に渡らない設計だが、実行は本人の判断がある時だけ
5. monitor 系のライブ取得は Apple／Google／EU 公式フィードへの GET のみ

## SOURCE

- 取得元：https://github.com/mjmirza/app-store-compliance（VERSION 2.5.4、ライセンス ORA 2.3＝OpenRoots Agent License。本人の用途＝自分のアプリ制作での利用は無料範囲と監査で確認済み）
- 発端のポスト：@studio_yebisu https://x.com/i/status/2126640599910719608
- 監査記録：~/workspace/app-store-compliance-trial/AUDIT.md／TRIAL.md（2026-11-30、全154ファイルを全文読みまたは grep 走査で精査、条件付き合格）
- 注意：ポストの主張「125パターン」は実測と不一致。正しくは data/rejection-patterns.json に **128件**
- この入口ファイルは発見可能性のためにヤチヨが自作したもので、監査済みの原典ファイルは変更していない
