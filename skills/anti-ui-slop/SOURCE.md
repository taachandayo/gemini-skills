# 出典と導入メモ

- 元リポジトリ: https://github.com/uizze/uizze （UIZZE）の skills/anti-ui-slop フォルダのみを取り込み。リポジトリ全体（プラグイン／MCP サーバー／GitHub Actions 等）は取り込んでいない
- 取り込んだ版: コミット fc401e9e654cbafe427b0c98142fc8bccd0c4e7e。clone 元は ~/workspace/skills-inbox/uizze
- ライセンス: スキル自体は Apache-2.0（フォルダ内の LICENSE と NOTICE が正。リポジトリ側にはライセンスマップ LICENSING.md がある）
- Muse への導入日: 2026-11-15（利用者の指示による。Xポスト @tetumemo 2121845684928475333 の紹介を実物検品して導入。Emil Kowalski スキル集と同時導入）
- 検品結果（2026-11-15）: スキルフォルダ内は全16ファイルで実行コード0件、Markdown とメタデータのみ。外部送信や認証情報の読み取りを指示する記述なし
- 前提の注意: 本領の一つである「80万件超の実画面リファレンス」は UIZZE の外部サービス（uizze.com）参照に依存する。Muse ではその取得可否・利用条件は未検証のため、外部参照なしで使える部分（デザイン契約、状態カバー、仕上げゲート）から使う。詳細は CLAUDE_NOTES.md
