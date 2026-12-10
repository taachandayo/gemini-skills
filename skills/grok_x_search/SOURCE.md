# 出典と導入メモ

- 元リポジトリ: https://github.com/kgmkm/muse-grok-x-search （作者 @maru230815 の公開スキル）
- 取り込んだ版: コミット 9a6166074ff9b884c43c68a1a09bf6d3d3d35b00（2026-11-03）。clone 元は ~/workspace/skills-inbox/muse-grok-x-search
- ライセンス: MIT（LICENSE を同梱）
- Muse への導入日: 2026-11-14（利用者の指示による。「スキルだけ先に入れて、認証は後で」）
- Muse 用の変更点: SKILL.md と skill.yaml は無改変で配置。Muse 固有の読み替えは CLAUDE_NOTES.md に分離。リポジトリの README と docs/（規約調査・SearXNG 検証）は取り込んでいない（inbox 側に残置）
- 導入の背景: Xポスト（@maru230815、2121405549455737222）で紹介されたものを実物確認し、利用者がスキルとしての導入を指示
- 検品結果（2026-11-14）: 実行コードなし（SKILL.md と skill.yaml とドキュメントのみ）。外部送信や秘密情報の読み取りを指示する記述なし。認証情報（~/.grok/auth.json）を読まない・表示しないことが原典 SKILL.md 自体に明記されている
- 前提の実測（2026-11-14）: Grok Build CLI 1.0.70 が ~/.grok/bin/grok に導入済み。`grok models` の結果は「You are not authenticated.」＝未ログイン。認証が済むまで検索は実行できない
