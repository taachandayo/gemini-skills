# 出典と導入メモ

- 元リポジトリ: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill （Next Level Builder の Claude Code 向けスキル集合体）の `.claude/skills/ui-ux-pro-max`
- 取り込んだ版: コミット e59ff376a41f7ca47b7541ad5c116495cbade3ee（2026-11-17 取得）。clone 元は ~/workspace/skills-inbox/ui-ux-pro-max-skill
- ライセンス: MIT（リポジトリ直下の LICENSE、Copyright 2024 Next Level Builder。配置先にも LICENSE として同梱）
- Muse への導入日: 2026-11-17（本人の指示。きっかけはデザイン系リポジトリの X ポスト2件＝20選 https://x.com/anstapnever/status/2122306232631652691 と11選 https://x.com/e1genqq/status/2122435244028542995 の両方に載っていた唯一のスキル形式で、本人が検品のうえ導入を選択）
- 配置先: ~/workspace/custom-skills/ui-ux-pro-max/（中核スキル1件のみ。兄弟スキル banner-design／brand／design／design-system／slides／ui-styling は導入していない）
  - 配置した本体（49ファイル。SKILL.md・スクリプト・references・data は clone 元とバイト一致を確認済み、LICENSE は repo 直下のもの）: SKILL.md、LICENSE、data/（39ファイル）、references/（2ファイル）、scripts/ の本体 Python 6本（core.py／design_system.py／preview.py／reasoning_contract.py／search.py／validate_data.py）
  - 配置しなかったもの: scripts/tests/ 一式（上流のテスト30ファイル）。検品対象には含めたが、うち1件（test_catalog_refresh.py）は中核スキルの外の保守スクリプトを参照するもので、実行しないテストを常設する理由もないため除外した
  - 追加したのは skill.yaml／SOURCE.md／CLAUDE_NOTES.md の3ファイルのみ
- 監査メモ（2026-11-17 静的レビュー、検品フェーズではスクリプトを実行していない）:
  - 検品対象は中核スキル全78ファイル（SKILL.md 243行、references 2件、data の CSV／JSON、scripts の Python 6本＋テスト群）。`.cjs`／`.js`／`.sh` は無し
  - 本体スクリプトは Python 標準ライブラリのみ。外部通信なし（urllib は URL パース用途のみ）、subprocess／eval／exec なし、認証情報の収集なし（環境変数の読み取りは COLORTERM のみ）
  - 書き込みは `--persist`／`--preview` 指定時にユーザー指定の出力先へ design-system/<project>/ や preview.html を作る設計どおりのものだけ（原子的書き込み、既存ファイルは --force なしで上書きしない）。~/.claude 等の設定書き換えなし。validate_data.py は読み取り専用
  - 最新コミットの UberLLM ロゴプロバイダは兄弟スキル design 側の機能で、中核スキルには外部プロバイダ連携なし（中核側の "uber" ヒットはフォント作者名・アイコン名等のデータ内文字列のみ）
  - テスト群の subprocess は自スキルのスクリプトを起動する通常のテストハーネス。test_catalog_refresh.py が参照する repo ルートのカタログ更新スクリプト（refresh-google-fonts.py 等、GOOGLE_FONTS_API_KEY を使う live 取得）は中核スキルの外の保守機能で、この配置には含まれない
  - SKILL.md が呼び出すのは自前の scripts/search.py のみで、兄弟スキルへの必須参照なし
- 更新方法: ~/workspace/skills-inbox/ui-ux-pro-max-skill で git pull し、差分と再検品を確認してから配置先へ反映する（skill.yaml／SOURCE.md／CLAUDE_NOTES.md は上書きしない）
