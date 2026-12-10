# 出典と導入メモ

- 元リポジトリ: https://github.com/anthropics/skills （Anthropic 公式の Agent Skills 集）の `skills/canvas-design`
- 取り込んだ版: コミット 1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064（2026-11-17 取得。pptx と同じ clone 元 ~/workspace/skills-inbox/anthropics-skills の sparse checkout に skills/canvas-design を追加）
- ライセンス: Apache 2.0（LICENSE.txt）。同梱フォントは各 OFL ライセンス（canvas-fonts/*-OFL.txt）
- Muse への導入日: 2026-11-17（本人の指示。きっかけは X ポスト https://x.com/anstapnever/status/2122306232631652691 のデザイン系リポジトリ20選で、うち新規能力になるものとして本人が選択）
- 配置先: ~/workspace/custom-skills/canvas-design/（SKILL.md・LICENSE.txt・canvas-fonts/ は無改変。追加したのは skill.yaml／SOURCE.md／CLAUDE_NOTES.md のみ）
- 監査メモ（2026-11-17 静的レビュー）: 実行コードなし。構成は SKILL.md（129行、指示文のみ）＋フォントファイル（TTF）とそのライセンス文だけ。外部通信・認証情報の収集・自動実行の指示なし。注意点は1つ：SKILL.md 110行目に「必要なフォントはダウンロードして使え」という一般指示がある。運用では同梱フォントを優先し、追加ダウンロードは Google Fonts 等の公式配布元からのみとする（CLAUDE_NOTES.md に明記）
- 更新方法: ~/workspace/skills-inbox/anthropics-skills で git pull（sparse のまま）し、差分を確認してから配置先へ反映する（skill.yaml／SOURCE.md／CLAUDE_NOTES.md は上書きしない）
