# この環境での使い方（CLAUDE_NOTES）

- 役割：本業の報告・提案・学会などのスライド／PowerPoint 資料を作る時の正本スキル。手順は SKILL.md の工程表どおり（rules.py で工程ごとに規約を引き、new_deck.py の部品で組み、check 系で FAIL 0 にしてから snapshot.py で PDF 目視）。
- **Jinba 言及はオフ**：`local/slide-rules.local.md` の L1 が正本。テーマが AI 活用でも `references/jinba-context.md` は読まない・適用しない。
- **Python の使い分け**：check_deck.py / new_deck.py / rules.py / check_all.py / snapshot.py はシステム python3（標準ライブラリのみ）で動く。python-pptx が要るもの（measure_deck.py、deck_pptx.py、html_to_pptx.py、tests/test_house_pptx.py）は専用 venv `~/.venvs/consulting-pptx/bin/python` で実行する。
- **ブラウザ**：Chromium headless shell は導入済み。ただしこの VM は root 実行のため素の shell は `--no-sandbox` が無くて exit 1 になる。snapshot.py / html_to_pptx.py / check_layout 系を実行するときは必ず `CHROME_PATH=~/workspace/custom-skills/consulting-pptx-skill/local/bin/chrome-nosandbox.sh` を付ける（2026-11-10 実測で PDF 化・PPTX 変換とも成功確認済み）。check_layout.mjs は node_modules の playwright を使うので、このフォルダで実行する。
- **フォント**：この VM には日本語フォントが入っていない場合があり、PDF の見た目が本番（Yu Gothic / Yu Mincho）とずれることがある。文字の折り返し・はみ出しの最終確認は PPTX 変換後に PowerPoint 側でも行う前提で伝える。
- 成果物の置き場：作ったデッキ（HTML／PDF／PPTX）はスキルフォルダ内に置かず、依頼のワークスペース（ゴール配下や ~/workspace/your_files/ 等）へ出す。
- **作る前のヒアリング（2026-11-20 本人指示）**：スライドを作り始める前に `local/slide-interview.md` の Stage 1 を本人に聞き、Stage 2 の案を選んでもらってから着手する。推測で作り始めない。pptx スキルで作る場合も同じ手順を先に踏む。
