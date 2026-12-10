# Muse 用の読み替えメモ（ui-ux-pro-max）

- 使い分け（最重要）: デザインの方向決定は hallmark が正本で優先。ui-ux-pro-max はスタイル・配色・フォントペアリング・製品別パレット・UXガイドラインの「データベース参照用」。候補や数値（コントラスト比、タッチサイズ等）を引くために使い、方向づけで hallmark と競合したら hallmark に従う。スライドは consulting-pptx-skill／pptx、静的な1枚ものは canvas-design、動きは Emil 系スキルが担当。
- 実行方法: SKILL.md 内のパス `${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/...` は、この環境では `~/workspace/custom-skills/ui-ux-pro-max/scripts/...` に読み替える。実行は `python3 ~/workspace/custom-skills/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain>`（--design-system／--stack 等も同様）。依存は Python 3 標準ライブラリのみで、追加インストール不要。
- `--persist` は指定したプロジェクト配下に design-system/<project>/MASTER.md 等を作る。既存の MASTER.md は --force なしでは上書きされない仕様だが、実行前に存在確認してから使う。
- 上流の scripts/tests/ は配置していない（検品のみ実施。必要な場合は clone 元 ~/workspace/skills-inbox/ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max/scripts/tests/ を参照）。
