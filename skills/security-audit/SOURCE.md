# 出典と導入メモ

- 元リポジトリ: https://github.com/cloudflare/security-audit-skill （Cloudflare 公式）
- 取り込んだ版: コミット c1c8a8c1471069fb0e188eeaff69b8e8db6564a8（2026-09-14、タグなしリポジトリのためコミットで固定）。clone 元は ~/workspace/skills-inbox/security-audit-skill（リポジトリ内の skills/security-audit/ がスキル本体）
- ライセンス: MIT（LICENSE を同梱）
- Muse への導入日: 2026-11-14（利用者の指示による）
- Muse 用の変更点: SKILL.md 本体・参照13件・report-schema.json・検証スクリプト2本（+テスト）は無改変。スキルメタデータは skill.yaml に分けた。Muse 固有の読み替え（発動範囲、検証スクリプトの扱い）は CLAUDE_NOTES.md に分離してある
- 導入の背景: Xポスト（@so_ainsight、2121440495276798005「今週GitHubで急上昇したAIリポジトリ10選」）で紹介されたものを実物確認し、利用者がスキルとしての導入を指示
- 検品結果（2026-11-14）: 同梱スクリプトは検証専用（validate-findings.cjs / validate-coverage-ledger.cjs）。静的確認で require は node:fs・node:path・node:util のみ、ネットワーク送信・子プロセス実行・環境変数読み取りなし。同梱テストは全件パス（findings 34/34、ledger 31/31、Node v24.22.1）
