# 出典と導入メモ

- 元リポジトリ: https://github.com/finktheartist/sakuga-vfx （作者 Justin Finkelman、X: @crtvTeknologist）
- 取り込んだ版: コミット c3dabb173928a3ad2372183103caf2e6f50953d0（2026-11-15）。clone 元は ~/workspace/skills-inbox/sakuga-vfx
- ライセンス: MIT（LICENSE を同梱）
- Muse への導入日: 2026-11-17（利用者の指示による。「切り抜きのエンディングに使いたいからスキルにして」）
- 導入の背景: Xポスト（@crtvTeknologist、2122088829565698218）「Open sourced the Sakuga Set: twelve UI controls that react like anime」を実物確認し、利用者がスキル化を指示
- Muse 用の変更点: 原典 SKILL.md・core.js・コンポーネント各ファイルは無改変で配置。Muse 固有の適応（エンディング用途・描画経路・Chrome シム）は CLAUDE_NOTES.md と references/clip-ending.md に分離。リポジトリの tools/（build/test/shot）と gallery は取り込んでいない（inbox 側に残置）
- 取り込み内容: SKILL.md、core.js、look.mjs、starter.html、components/（button・checkbox・input・progress・radio・rating・slider・tabs・toast・toggle・tooltip の各 .js＋README、toggle の frames.webp）、art/words/（効果音文字の webp 6種）
- 検品結果（2026-11-17）: 外部通信は localhost の Chrome DevTools 接続のみ（look.mjs）。eval・Cookie・ストレージ読み取りなし。外部 URL は作者とリポジトリへのリンクだけ。依存ライブラリなし（素の JS＋Canvas）
- 前提の実測（2026-11-17）: look.mjs のフレームシート生成がこの VM で動作確認済み（要 CHROME 環境変数で bin/chrome-nosandbox.sh を指すこと。root 実行のため --no-sandbox が必須）。starter.html の like-button で6フレーム取得・スクリプトエラーなし・効果（ポンの文字＋バースト＋煙）が読めることを目視確認
