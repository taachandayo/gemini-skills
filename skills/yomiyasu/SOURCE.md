# 出典と導入メモ

- 元リポジトリ: https://github.com/nanaism/yomiyasu （nanaism 作。開発元は ALGO ARTIS）
- 取り込んだ版: v3.0.0（タグ v3.0.0、タグオブジェクト e49a4b5／コミット 7b212ff、2026-11-11）。clone 元は ~/workspace/skills-inbox/yomiyasu（リポジトリ内の skills/yomiyasu/ がスキル本体）。前版 v2.5.0 からの差し替えは 2026-11-13 に実施し、旧版は ~/workspace/backups/yomiyasu.bak-v2.5.0-20261113 に保管
- ライセンス: MIT（LICENSE、Copyright (c) 2026 nanaism）。references/lists/ 等の Unicode データ由来部分は UNICODE-LICENSE.txt が別途同梱されている
- Muse への導入日: 2026-11-08
- Muse 用の変更点: SKILL.md 本体は無改変。スキルメタデータは skill.yaml に分けた。Muse 固有の読み替え（パスの解決、発動条件の運用）は CLAUDE_NOTES.md に分離してある。.codex-plugin/plugin.json（Codex 向け定義）は Muse では使わないため取り込んでいない
- 導入の背景: 利用者の指示（2026-11-08）で、長文・レビュー・ラジオ原稿を作成するときに参照して文を整えるための常駐スキルとして導入
