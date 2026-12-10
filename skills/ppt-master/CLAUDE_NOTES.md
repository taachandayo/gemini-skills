# CLAUDE_NOTES（この環境での実行メモ）

## 実行環境

- SKILL_DIR は ~/workspace/custom-skills/ppt-master。原典 SKILL.md の「Mandatory Load Order」に従い、パスは常にこの絶対パスで展開する（CWD 前提で動かさない）
- Python スクリプトは **~/.venvs/ppt-master/bin/python** で実行する。システム python3 では依存が足りない
- 書き出しの関門（原典仕様どおり）：プロジェクトに spec_lock.md が必須で、svg_to_pptx.py の前に svg_quality_checker.py の final レポート通過が要る。テンプレートは templates/scaffolds/spec_lock.md
- 画像生成（image_gen）・画像検索・LaTeX の Web レンダリング・edge-tts ナレーションは外部サービスを使う任意機能。API キーはスキル内の .env で管理する設計だが **未設定**。使うときは本人の指示とキー登録が先

## 他スキルとの使い分け

- **ppt-master**：新規デッキをヒアリングから作る本命（出力はネイティブ編集可能な PPTX）
- **consulting-pptx-skill**：コンサル規約での設計と PDF 仕上げ、HTML デッキ
- **pptx（Anthropic 公式）**：既存 .pptx の編集・テンプレ流用・読み取り

## ヒアリングの進め方（本人指定）

- 話の流れの聞き方は **frontend-slides 式**：最初に Purpose／Length／Content／Density の4問を一括で聞き、Density の答えで話の組み立てを決め、見本を見せて選んでもらう。正本は consulting-pptx-skill の `local/slide-interview.md`
- ppt-master 側の Stage 1（Eight Confirmations）・Stage 2 と矛盾させず、4問で足りない項目（聞き手・核メッセージ・必須／禁止要素）だけを補足で聞く
