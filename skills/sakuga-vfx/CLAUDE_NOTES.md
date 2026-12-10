# CLAUDE_NOTES（Muse 側の適応メモ。原典 SKILL.md は無改変）

## うちでの主用途
- **切り抜き動画のエンディング演出が主**、Web／スペースの UI は副。エンディングの作り方は references/clip-ending.md を正本にする。
- 既存のエンディング試作（~/workspace/video-clip/outro-proto/、PIL 描画・5秒・縦横両対応）の「控えめ方針」は維持する：常時アニメーションは置かず、効果は着地・登場のヒット点だけ。Sakuga はそのヒット点の質を上げるための道具（本物のバネ＋スクワッシュ、煙、効果音文字、インパクトフレーム）。

## この VM での実行方法
- look.mjs（フレームシート確認）は CHROME 環境変数に同梱のシムを指して実行する：
  `CHROME=$HOME/workspace/custom-skills/sakuga-vfx/bin/chrome-nosandbox.sh node look.mjs <url> --select <sel> --act "..." --times ...`
  シムは Playwright の chrome-headless-shell に --no-sandbox を付けるだけのもの（この VM は root 実行でサンドボックスが使えないため）。/opt/meta-chromium/chrome では DevTools の /json が取れず失敗した（2026-11-17 実測）。
- ページは `python3 -m http.server` 等でローカル配信してから読む。

## 守ること
- 原典ファイル（SKILL.md、core.js、components/）は編集しない。見た目の変更は --sk-* 変数（パレット）で行う、という原典の流儀に従う。
- 効果音文字は1反応に1つまで、効果はヒットの瞬間だけ、という原典 §1・§3 のルールはエンディングでもそのまま使う。
- toggle の液体モーフはコード生成ではなく描画済みフレーム画像（frames.webp、43フレーム）である点に注意。新しいモーフ系を作る時は原典 §3 の通り「参照からフレームを描く」が正解で、コードで液体を模す方向には行かない。
