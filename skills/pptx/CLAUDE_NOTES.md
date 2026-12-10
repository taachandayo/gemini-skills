# CLAUDE_NOTES（この環境での実行メモ）

原典 SKILL.md は Claude 公式サンドボックス前提で「pptxgenjs はプリインストール」と書いているが、この環境では以下のとおり読み替える。

## 実行環境

- Python スクリプト（scripts/ 配下）は **~/.venvs/pptx/bin/python** で実行する（python-pptx 1.0.2／defusedxml／Pillow 入り）。システム python3 では依存が足りない
- Node 側はスキルフォルダ（~/workspace/custom-skills/pptx/）に node_modules を入れてある。生成スクリプトはこのフォルダを基点に `require('pptxgenjs')` が解決できる場所へ置くか、絶対パスで require する
- LibreOffice は /usr/bin/soffice に実在する。変換は原典どおり scripts/office/soffice.py の run_soffice 経由で呼ぶ（この VM では socket シムが効いて動作確認済み）
- サムネイル・検証・抽出の実働確認は 2026-11-15 に完了（詳細は SOURCE.md）

## consulting-pptx-skill との使い分け

- 新規デッキの「設計」（結論タイトル等のコンサル規約、65型パーツ、機械チェック）と PDF 仕上げ → **consulting-pptx-skill**
- 既存 .pptx の編集・テンプレート流用・中身の読み取り、PPTX ネイティブな編集可能デッキの生成 → **この pptx スキル**
- 迷ったら：入力に既存の .pptx／.potx がある、または成果物が「PowerPoint でそのまま直せること」が要件なら pptx 側
- **新規作成の前にはヒアリングを先に踏む（2026-11-20 本人指示）**：このスキルの §7 のデザイン定番レシピ（格子カード／大きな数字／色丸アイコン）は「Claudeっぽさ」の発生源として外部記事（Qiita、nuco_d）でも名指しされている。新規デッキを作るときは consulting-pptx-skill の `local/slide-interview.md`（Stage 1 ヒアリング→Stage 2 案の選択→仕様固定）を通してから生成に入る

## 注意

- SKILL.md 本体は無改変で運用する。環境都合の読み替えはこのファイルにだけ書く
- apply_theme.js の jszip は pptxgenjs 配下から解決する原典実装のまま（動作確認済み）
