# この環境での使い方（CLAUDE_NOTES）

- 役割：スペースやWebページを作る・作り直す時のデザイン指針として、SKILL.md と references/ を読んで適用する。「AIが作ったっぽさ」を抑えるための床（floor）ルールと、テーマ・構成の引き出しが本体。
- **実行しないもの**：scripts/install.mjs と install-hook.mjs は Claude Code の設定（~/.claude/settings.json）にフックを入れるためのもので、この環境では実行しない。lint-hook.mjs も同様。
- **使わないもの**：scripts/imagegen.mjs は Together AI の APIキーが必要。利用者がキー提供や利用を承認するまで使わない。
- scripts/ の残り（sloplint 等）は参照資料として保持し、必要になった時に個別に検討する。
- 既存デザインへの適用は、本人が Hallmark を名指しした時だけ（SKILL.md 本来の規則どおり）。
