# 出典と導入メモ

- 元リポジトリ: https://github.com/carnot-tech/jinba-consulting-pptx-skill （carnot-tech / Carnot AI 作）
- 取り込んだ版: コミット 60affb5ea3fe4356465f0d56ad852d83329b7c56（2026-11-08、タグ catalog-2026-11）。clone 元は ~/workspace/skills-inbox/jinba-consulting-pptx-skill（リポジトリのルートがスキル本体）
- ライセンス: MIT（LICENSE）。ただし「Carnot」「Jinba」等の商標は MIT に含まれない（TRADEMARK.md）。この環境では下記のとおり Jinba 言及自体をオフにしている
- Muse への導入日: 2026-11-10（本人の指示。「Jinba言及はオフで」）
- 配置先: ~/workspace/custom-skills/consulting-pptx-skill/（SKILL.md 本体は無改変）
- Muse 用の変更点:
  - `local/slide-rules.local.md` に L1「Jinba に触れない」を追加（本体規約より優先される正規のローカル機構を使用）
  - スキルメタデータは skill.yaml に分けた。環境固有の読み替えは CLAUDE_NOTES.md に分離
  - PPTX 変換・既存資料の計測に要る python-pptx 1.0.2 は専用 venv（~/.venvs/consulting-pptx/）に入れた（PEP 668 のためシステム Python には入れない）
  - PDF化・レイアウト検査用の Chromium headless shell は `npm run setup` で導入済み（Playwright 経由、~/.cache/ms-playwright/）。この VM は root 実行で `--no-sandbox` が要るため、`local/bin/chrome-nosandbox.sh` ラッパーを追加し、実行時は CHROME_PATH で指定する（使い方は CLAUDE_NOTES.md）
- 監査メモ（2026-11-10 静的レビュー）: scripts/ の外部通信はなし。ネットワークアクセスは lib_cdp.mjs の localhost（127.0.0.1）CDP 接続のみ。subprocess の呼び出しは Chrome headless の PDF 印刷・pdftoppm・ffmpeg（動画ポスター抽出）・node html_dump のローカル処理だけ。利用者データを外部へ送る処理なし
- 更新方法: ~/workspace/skills-inbox/jinba-consulting-pptx-skill で git pull し、差分を確認してから配置先へ反映する（local/ は上書きしない）。上流は週1回程度の更新を推奨している
