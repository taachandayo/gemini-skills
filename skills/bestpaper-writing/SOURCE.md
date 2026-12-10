# 出典と導入メモ

- 元リポジトリ: https://github.com/gulucaptain/Best-Paper-Writing-Skill （gulucaptain 作）の `skills/bestpaper-writing`
- 取り込んだ版: コミット f10ba78efb1f9b6c79799acd884e73ef4d4e1145（2026-11-26 "Improve README"、SKILL.md の版表記は v1.2）。clone 元は ~/workspace/skills-inbox/Best-Paper-Writing-Skill
- ライセンス: 原創部分は CC BY 4.0（リポジトリ LICENSE）。スキル本体にはベーススキル由来部分の MIT ライセンス（LICENSE-base-skill、NOTICE.md）が混在。references/exemplars/ の論文短句は原著者の著作権で、教学引用のため複写禁止（新しい論文へ写さないこと）
- Muse への導入日: 2026-12-03（本人の指示。きっかけは X ポスト https://x.com/i/status/2125198372919504938 の紹介で、2026-11-25 に本人が「論文を作る時参考にして」と指定し、同日に帰宅後の導入・試行を決定。2026-12-03 の定期実行で監査→承認待ちとなり、同日 15:22 に本人が明示承認して導入完了）
- 配置先: ~/workspace/custom-skills/bestpaper-writing/（125ファイル・約844K。SKILL.md・scripts・references・assets・evals は無改変。追加は skill.yaml／SOURCE.md／CLAUDE_NOTES.md のみ）。install.sh は使わず手動コピー（install.sh の rm -rf は実行していない）
- 依存: チェッカー系スクリプトは Python 標準ライブラリのみで、システム python3（3.12.3）でそのまま動く（venv 不要）。例外は assets/figures/plot_style.py のみ matplotlib 依存（図の描画用、未導入でも他の機能に影響なし）
- 監査メモ（2026-12-03、2段階）: 第1段は読み取りのみの静的監査（install.sh・SKILL.md・scripts 全文）。第2段は本人の承認後にリポジトリ全体を grep 走査（ネットワーク送信・fetch／XMLHttpRequest・urllib／requests／socket・subprocess・os.system・eval／exec・環境変数読み取り・認証情報らしき文字列・curl／wget・テレメトリ）＋未読の実行系ファイルの全文確認。結果：コードファイル内に URL はゼロ、ネットワーク系 import ゼロ、認証情報の読み取りゼロ。subprocess は evals/score_outputs.py が check_draft.py をローカル実行する箇所のみ（評価専用、通常利用では呼ばれない）。intake_form.html はインラインスクリプトのみで localStorage 保存と Blob ダウンロードだけの完全ローカル動作。記録は ~/workspace/goals/best-paper-writing-skill/hidden_files/AUDIT-2026-12-03.md
- 実働検証（2026-12-03）: ダミー素材（本人のデータ不使用）で全スクリプトを実走。check_draft.py は AI 定型句を盛った悪い摘要で 4 error＋2 note を検出（所要 0.14秒）、型どおりの良い摘要は無指摘（0.12秒）。style_metrics.py は悪い例で participle_tail_ratio 0.857（コーパス p50=0.083）・self_praise 4件など逸脱を数値化（0.08秒）。check_figures.py は1語キャプションに妥当な警告。intake_to_brief.py は正しいスキーマで exit 0、欠落項目は [MISSING]／[TODO] として正直に残る。Mode B（既存摘要の改稿）も試行し、改稿後は 0 error で残 TODO の注記のみ。詳細は ~/workspace/goals/best-paper-writing-skill/hidden_files/TRIAL-2026-12-03.md
- 更新方法: ~/workspace/skills-inbox/Best-Paper-Writing-Skill で git pull し、固定コミット f10ba78 との差分を再監査してから配置先へ反映する（skill.yaml／SOURCE.md／CLAUDE_NOTES.md は上書きしない）
