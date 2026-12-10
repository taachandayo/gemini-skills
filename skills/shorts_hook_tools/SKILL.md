---
name: shorts_hook_tools
description: フック採点（hookscore.py）と秒割り（beats.py）の2ツール。YouTubeショートの台本フックを5項目で採点して順位付けし、台本の行ごとの所要秒数と開始時刻を見積もる。切り抜き動画の冒頭（フック）候補の採点にも流用する。台本やフック案の順位付け・秒見積もりが必要なときに使う。
---

# shorts_hook_tools — フック採点と秒割り

Instagram運用スキル集（日本語版）から、プラットフォーム非依存のテキスト測定ツール2本だけを取り出したもの。どちらもローカル動作・外部通信なし・ファイル書き込みなし（読んで標準出力に出すだけ）。

## 使い方

```bash
cd ~/workspace/custom-skills/shorts_hook_tools
python3 hookscore.py hooks.txt              # フック案（1行1案）を採点して順位付け
python3 beats.py script.txt --target 30     # 台本（1行1カット）の秒割り表を作る
python3 beats.py script.txt --measured 42   # 実測秒数から自分の話速（かな/秒）を出す→次回 --cps に渡す
```

- hookscore.py：フックを5項目（具体性・長さ・相手に向く・前に置く等）で採点し、最弱項目と「致命的」な問題（挨拶・前置き・注目のお願い・絵文字など）を指摘する。50点未満は「まだフックになっていない」扱い
- beats.py：行ごとの秒数と開始時刻を出し、3秒超のフック、長すぎる1カット、具体性のない行の連続、締めのループ欠如を警告する

## 限界（大事）

- **当たり外れは予測できない**。作者自身の検証でも、明らかに下手なフックの見分けはできる（AUC 0.91相当）が、同ジャンル内でのヒット予測は AUC 0.47 で不可能と明記されている。用途は「弱い案を落とす・順位を付ける・秒を測る」まで
- 採点基準は Instagram リール／ショート動画向けに作られている。長尺切り抜きの冒頭採点に使う場合は、点数を絶対評価でなく候補同士の相対比較として読む

## 実測（2026-12-01）

- README 掲載例で再現確認済み：hookscore 4例（71.8／65.4／7.8／0.0）が掲載値と完全一致、beats の秒割り表（101字・約13.3秒、各行 3.2／3.0／2.4／1.8／2.8秒）も完全一致。実行時間は各0.1秒前後
- 監査記録と試行記録：~/workspace/instagram-skill-trial/AUDIT.md ／ TRIAL.md

## SOURCE

- リポジトリ：https://github.com/Alman-creator-uslog/instagram-agent-skill-ja（日本語版：あるまん）
- 原典（英語版）：Jake Schincariol
- ライセンス：MIT（LICENSE 同梱）
- 導入経緯：2026-11-30 本人指示で hookscore.py／beats.py の2本のみ検品・試し導入。clone 取得時のセキュリティ警告は本人が承知のうえで配置・実測を実施（2026-12-01）。対象3ファイル（hookscore.py／beats.py／jp.py）は全文静的監査で全項目クリーン
