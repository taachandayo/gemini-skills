# 出典と導入メモ

- 元リポジトリ: https://github.com/anthropics/skills （Anthropic 公式の Agent Skills 集）の `skills/pptx`
- 取り込んだ版: コミット 1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064（2026-11-15 取得）。clone 元は ~/workspace/skills-inbox/anthropics-skills（sparse checkout で skills/pptx のみ）
- ライセンス: Apache 2.0（LICENSE.txt。リポジトリ README の document skills の扱いに準ずる）
- Muse への導入日: 2026-11-15（本人の指示。きっかけは X ポスト https://x.com/okapi_fukugyo/status/2121777911409877374 の紹介）
- 配置先: ~/workspace/custom-skills/pptx/（SKILL.md と scripts/ は無改変。追加したのは skill.yaml／SOURCE.md／CLAUDE_NOTES.md と node_modules・package.json）
- Muse 用の変更点:
  - 依存をこの環境用に用意した：Node 側はスキルフォルダ内へ `npm install`（pptxgenjs／react／react-dom／react-icons／sharp）。Python 側は専用 venv（~/.venvs/pptx/）に python-pptx 1.0.2＋defusedxml＋Pillow（PEP 668 のためシステム Python には入れない）
  - 環境固有の実行方法（venv の python でスクリプトを回す等）は CLAUDE_NOTES.md に分離
- 監査メモ（2026-11-15 静的レビュー）: scripts/ に外部通信なし（urllib はパース用途のみ）。subprocess は LibreOffice（soffice）の変換呼び出しだけ。office/soffice.py はサンドボックス環境向けに、LibreOffice 起動用のローカル socket シム（C ソースを一時フォルダでコンパイルし LD_PRELOAD する）を内蔵している。これは外部通信ではなく、この VM のような制限環境で soffice を動かすための原典どおりの仕組み
- 実働検証（2026-11-15）: pptxgenjs でテーマ＋レイアウト＋ネイティブ棒グラフ＋ノート付き2枚デッキを生成 → apply_theme.js でテーマ適用 → office/validate.py が「All validations PASSED」→ slide_text.py でタイトル・ノート・チャートデータの表まで抽出 → thumbnail.py でサムネイルグリッド（test-thumbs.jpg）生成まで一気通貫で確認。生成物は /tmp/pptx-test/test-deck.pptx
- 更新方法: ~/workspace/skills-inbox/anthropics-skills で git pull（sparse のまま）し、差分を確認してから配置先へ反映する（skill.yaml／SOURCE.md／CLAUDE_NOTES.md／node_modules は上書きしない）
