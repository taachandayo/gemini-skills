# 出典と導入メモ

- 元リポジトリ: https://github.com/hugohe3/ppt-master （Hugo He 作）の `skills/ppt-master`
- 取り込んだ版: コミット 63a03673d5c3c928e7f52983a2c8ec65bac30002（2026-11-20、SKILL.md の metadata version は 6.10.0）。clone 元は ~/workspace/skills-inbox/ppt-master（sparse checkout で skills/ppt-master のみ）
- ライセンス: MIT（LICENSE、SKILL.md metadata にも明記）
- Muse への導入日: 2026-11-20（本人の指示。きっかけは Qiita 記事 https://qiita.com/nuco_d/items/b279477cbcdbe5921abd の3スキル紹介で、同日先に手順だけを取り込んだ local/slide-interview.md の実装側として導入）
- 配置先: ~/workspace/custom-skills/ppt-master/（SKILL.md・scripts・templates・references は無改変。追加は skill.yaml／SOURCE.md／CLAUDE_NOTES.md のみ）。サイズ約78MB（templates のアイコン・チャート型が大半）
- Muse 用の変更点:
  - 依存は専用 venv（~/.venvs/ppt-master/）に requirements.txt の主要分を入れた（python-pptx 1.0.2／skia-pathops 0.9.2／uharfbuzz／PyMuPDF／XlsxWriter／Pillow／numpy／PyYAML／mammoth／markdownify／ebooklib／nbconvert／openpyxl／requests／beautifulsoup4／flask／edge-tts）。入れていないもの：curl_cffi（WeChat等の TLS 回避用・任意）、google-genai（画像生成の Gemini バックエンド用・任意）、OCR 系（rapidocr／onnxruntime、上流でも既定オフ）
  - 環境固有の実行方法は CLAUDE_NOTES.md に分離
- 監査メモ（2026-11-20 静的レビュー）: 中核パイプライン（方針策定→SVG生成→finalize→svg_to_pptx→品質チェック）はローカル処理のみ。外部通信は任意ツールの側に限定される：画像生成 image_gen／image_backends（14以上の外部プロバイダ、要 API キー、.env 管理）、画像検索 image_search（Pexels／Pixabay／Openverse／Wikimedia）、latex_render（codecogs／quicklatex の Web サービス）、web_to_md（本人が渡した URL の取得）、notes_to_audio（edge-tts＝Microsoft の TTS サービス）。confirm_ui／spec_review／svg_editor は localhost サーバー。subprocess は ffmpeg・pandoc 等のローカル変換呼び出し
- 実働検証（2026-11-20）: 手書き SVG 2枚＋最小 spec_lock.md のプロジェクトで、finalize_svg.py → svg_quality_checker.py（品質ゲート通過が書き出し条件）→ svg_to_pptx.py が exports/test.pptx を生成し postflight 通過。生成物を pptx スキル側で検証（validate 全通過、slide_text で全テキスト抽出、サムネイルで描画一致を確認）。生成物は /tmp/pptm-test/
- 導入時の事故メモ：最初の venv 作成＋pip install が中断を挟んで巻き戻り、空の venv だけが残った（22:13 の再作成痕跡で検出）。前景で入れ直して import 確認まで済ませた。なお skia-pathops の import 名は `pathops`（検証スクリプト側の表記ミスで一度失敗に見えた）
- 更新方法: ~/workspace/skills-inbox/ppt-master で git pull（sparse のまま）し、差分を確認してから配置先へ反映する（skill.yaml／SOURCE.md／CLAUDE_NOTES.md は上書きしない）
