# Muse での読み替え（yomiyasu）

原典 SKILL.md を Muse のカスタムスキルとして使うための読み替えメモ。本文のルールは SKILL.md が正。

- パス: SKILL.md 内の `${CLAUDE_SKILL_DIR}` は、このフォルダの絶対パス `~/workspace/custom-skills/yomiyasu` に読み替える。検査コマンドは次の形になる。
  - `python3 ~/workspace/custom-skills/yomiyasu/scripts/yomiyasu_check.py run --source 原文.md --final 最終稿.md --stance=説明 --fact-gaps`
  - `python3 ~/workspace/custom-skills/yomiyasu/scripts/yomiyasu_check.py verify --final 最終稿.md`
  - lint 単体: `python3 ~/workspace/custom-skills/yomiyasu/scripts/yomiyasu_lint.py [--doc-type 種類] ファイル`
- 発動条件の運用: 原典は「名前を出して頼まれたときだけ」としているが、利用者の常駐指示（MEMORY.md「文章の推敲」2026-11-08）により、**長文・レビュー・ラジオ原稿を作成するときは、名前指しがあったものとして SKILL.md のルールで文を整える**。短い返信や作業報告、コード・設定の更新には使わない。
- ラジオ原稿のときは `--doc-type script`（台詞・脚本）を指定できる。レビューや技術記事は `--doc-type article`。
- スクリプトは Python 標準ライブラリのみで動く（追加の依存なし）。scripts/markdown_visibility.py は lint/check の相方なので、scripts/ から動かさない。
- v3.0.0 の入力パス制限（2026-11-13 追記）: check／lint／diff に渡す原文・最終稿は、**そのフォルダを作業フォルダにして相対パスで渡す**（または `--stdin`）。作業フォルダ外や `.` で始まる階層（隠しフォルダ配下など）にあるファイルを絶対パスで渡すと、読まずに終了コード2で止まる。
- 補遺（2026-11-24 追記）: 推敲の仕上げ点検として、同フォルダの `SUPPLEMENT.md`（nihongo／natural-japanese との比較試行で取り込んだ10項目）も併せて当てる。競合したら SKILL.md 本体が勝つ。経緯は ~/workspace/proofreading-compare/TRIAL.md。
