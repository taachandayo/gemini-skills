# CLAUDE_NOTES（この環境での実行メモ）

## 実行環境

- SKILL_DIR は ~/workspace/custom-skills/bestpaper-writing。原典 SKILL.md のワークフロー（Step 0〜8）に従い、パスはこの絶対パスで展開する
- チェッカー系スクリプトは **システム python3** で実行する（標準ライブラリのみ、venv 不要）。2026-12-03 実走確認済み（各 0.1秒前後）
  - `python3 scripts/check_draft.py <file...>`：AI腔・定型句・ダッシュ・範例の写し表現を検出。`--max-words` 指定可
  - `python3 scripts/style_metrics.py <file...>`：入力は `# Abstract`／`# Introduction` 見出し付き .md か、.tex のセクションファイル。見出しなしの .md は無出力になる（仕様）。コーパス統計（受賞論文55本）との百分位で文体を数値化
  - `python3 scripts/check_figures.py <main.tex>`：図キャプションの長さ・初出・参照を検査
  - `python3 scripts/find_exemplars.py <move>`：範例の moves／段落／句型を引く（**範例の文を新しい論文へ複写しない**。著作権は原著者、教学引用のみ）
  - `python3 scripts/intake_to_brief.py <intake.json> --out brief.md --bib refs.bib`：スキーマは `bestpaper-intake/v1`（meta／required／enhancers／support／methodexp）。必須欠落時は exit 2 で [MISSING] を明示する
- **install.sh は使わない**（導入は手動コピー済み。install.sh 内の rm -rf を実行しない）
- evals/ は上流の評価用（score_outputs.py が subprocess で check_draft.py を呼ぶ）。通常利用では呼ばない
- assets/intake_form.html は中国語 UI のローカル専用フォーム（localStorage＋JSON 書き出しのみ、外部通信なし）。本人に渡すときはその旨を添える
- assets/figures/plot_style.py のみ matplotlib 依存。図を描くときに必要になったら導入を検討する

## うちでの位置づけ

- 本人が 2026-11-25 に「論文を作る時はこれ参考にして」と指定した参考スキル。核として取り入れるのは次の型：
  - 数字・引用を捏造しない。無いものは [TODO] で欠落を具体化する
  - 主張と証拠の対応付け（claim map／claim-calibration：主張の強さを証拠に合わせる）
  - 具体的な先行研究を名指ししてから、理由つきの gap → 方法 → 見出し数字（1〜2個）の順で書く
  - 定型句・空の修飾・自賛形容詞はチェッカーで落とす
- 文章の推敲そのものは yomiyasu が正本。こちらは「論文の論証構造と英語ドラフトの型」担当で、役割を分ける

## 医療・リハビリ系への読み替え注意（監査メモの移行見立て）

- **そのまま持ち込まないもの**：
  - コーパス統計の数値基準（英文20〜24語／文、分詞節尾の比率、ダッシュ全面禁止など）は CVPR／ICCV／NeurIPS 受賞論文由来で、和文・医療誌には直接当てはまらない。style_metrics の百分位は英語ドラフトの参考値としてだけ使う
  - 「Abstract／Introduction に limitations を入れない」著者方針は、構造化抄録・倫理・限界の記載を求める医療系誌や CONSORT／STROBE 等の報告ガイドラインと衝突するため適用しない
  - 論文タイプ L1〜L8、Figure 1 の型、template/CVPR2027 は ML／CV 固有。そのまま使わない
- **移せるもの**：捏造しない／[TODO] で欠落を具体化、claim-evidence map、具体的な先行研究→理由つき gap、見出し数字を絞る、主張の強さの校正、定型句チェックの発想
- 臨床研究の報告形式は投稿先のガイドライン（CONSORT／STROBE 等）が常に優先。このスキルと矛盾したらガイドラインを取る
