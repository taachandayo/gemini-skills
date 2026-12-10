---
name: youtube-research
description: YouTubeリサーチ（キーワード検索で伸びている動画の数字取り、チャンネルの新着チェック、字幕・音声からの文字起こし）を、APIキーなしの無料ツールだけで行う。数字は登録者比で並べ替え、「テーマの力で伸びている動画」を見つけるのが眼目。
---

# YouTube リサーチスキル

SOURCE: @taki_auto の X ポスト（https://x.com/i/status/2122842378390397033、2026-11-18）と
添付画像4枚の指示書をもとに、2026-11-20 にこの環境向けへ実装したもの。
原典の名前は youtube_research。ローカル規約（Notion バックアップの都合でハイフン名）に合わせ
youtube-research とする。

## できること

- キーワードで伸びている動画を探し、数字を CSV にまとめる
- チャンネルの新着15本と再生数をまとめて見る
- 動画の文字起こしを、要点と目次つきドキュメントにまとめる
- 字幕がない動画も、音声から文字にする
- 伸びた動画のコメント欄を掘り、視聴者の反応・質問・言葉づかいを集める（手順5）
- API の鍵は使わない。全部無料のツールで動く

## 使う4つのツール

1. **yt-dlp**：探す・1本ずつ正確な数字を取る
2. **YouTube RSS**：チャンネルの新着15本と再生数
3. **youtube-transcript-api**：字幕から文字起こし
4. **faster-whisper**：字幕がない動画を音声から文字に

補助スクリプト `scripts/yt_research.py`（検索／チャンネル／字幕）と
`scripts/whisper_transcribe.py`（音声文字起こし）、
`scripts/comment_mining.py`（コメント欄の掘り起こし）が実作業を担う。

## 守ること（原典の規律、そのまま採用）

- ログイン・コメント・高評価・チャンネル登録はしない
- 1本ごとに2〜3秒あける。1回の調査は20本まで
- 失敗したら1回だけやり直す。だめなら「取れなかった」と書いて次へ
- 数字は取れたものだけ書く。推測で埋めない
- 成果物（表・ドキュメント）は毎回新しく作る。既存のファイルは開かない・書き換えない・共有しない
- 他人の字幕や文字起こしは自分の調べもの用。どこにも転載しない
- YouTube に止められた表示が出たら、その日は調査をやめる

## 手順1：キーワードで探して数字を取る

```bash
~/workspace/.venvs-yt/bin/python ~/workspace/custom-skills/youtube-research/scripts/yt_research.py search "<キーワード>" --n 20 -o result.csv
```

- 検索上位の動画IDを取り、1本ずつ正確な数字（タイトル／チャンネル／再生数／高評価／登録者数／公開日）を取る
- 2つの数字を計算して足す：**登録者比 ＝ 再生数 ÷ 登録者数**、**高評価率 ＝ 高評価 ÷ 再生数**
- **登録者比の高い順**に並べ替えて CSV に書く
- 検索結果の一覧に出る再生数は丸めた数字なので信じない。正確な数字は1本ずつ取る
- 登録者が少ないのに再生数が多い動画 ＝ テーマの力で伸びている動画。ここを一番上に

チャンネルの動画一覧は、チャンネルの URL の後ろに `/videos`、ショートは `/shorts` を付けて
同じスクリプトの search に URL で渡せる（`--url` オプション）。

## 手順2：チャンネルの新着（RSS）

```bash
~/workspace/.venvs-yt/bin/python ~/workspace/custom-skills/youtube-research/scripts/yt_research.py channel "<動画URL または チャンネルURL>"
```

- チャンネルIDは、そのチャンネルの動画1本から取る
- フィード（https://www.youtube.com/feeds/videos.xml?channel_id=…）の entry ごとに
  題名と media:statistics の views（再生数）を読む
- 取れるのは新着15本まで。それより前や人気順は手順1で取る

## 手順3：字幕から文字起こし

```bash
~/workspace/.venvs-yt/bin/python ~/workspace/custom-skills/youtube-research/scripts/yt_research.py transcript "<動画ID または URL>"
```

- 日本語→英語の順で字幕を取る
- 英語しかない動画は、取ってから日本語に訳し、「元は英語（翻訳）」と明記する
- 字幕が無い・オフの動画は取れない → 手順4へ

## 手順4：字幕なしを音声から文字に（faster-whisper）

```bash
~/.venvs/faster-whisper/bin/python ~/workspace/custom-skills/youtube-research/scripts/whisper_transcribe.py "<動画URL>" --model small --language ja
```

- 音声だけを取り（ffmpeg 使用）、日本語として文字にし、終わったら音声ファイルは消す
- このVMは CPU のみ。実測（small／int8）：60秒の音声に約45秒（モデル読み込み込み）。
  目安として **10分以内の動画はローカル、長いものは Colab／Kaggle の GPU レーン**へ回す
  （音声生成レーンの既存ルールと同じ考え方。transcribe_recordings スキルも参照）

## 手順5：コメント・マイニング（伸びた動画のコメント欄を掘る）

発想は ScrapeCreators の comment-mining スキル（2026-11-24 に本人が採用を決めた分）。
API は使わず、yt-dlp のコメント取得で無料のまま実装する。

```bash
~/workspace/.venvs-yt/bin/python ~/workspace/custom-skills/youtube-research/scripts/comment_mining.py "<動画URL または ID>" --max-comments 200 -o <出力フォルダ>
```

- 手順1で登録者比が高かった動画（＝テーマの力で伸びた動画）に当てるのが基本形
- 出力は動画ごとの CSV（いいね降順：順位／いいね数／投稿者／ピン留め／本文）と、
  件数サマリ（取得件数／時刻言及の件数／質問形の件数、上位5件の表示）
- 読み方（何を掘るか）：
  - **いいね上位**＝視聴者の共感の核。その動画の「刺さったもの」の言語化
  - **時刻入りコメント**（例：「1:57 …」）＝反応ピークの場所の特定。元配信のチャット加速と突き合わせる
  - **質問形のコメント**＝視聴者が知りたがったこと・前提のギャップの在りか
  - **おすすめ・関連作品への言及**＝視聴者の文脈（何と地続きで見られているか）
- 実測（2026-11-24）：コメント約460件の切り抜き動画で、上限120件の取得に約11秒。
  ただし上限件数には返信も数えられるため、トップレベルを100件規模で欲しいときは
  `--max-comments 200〜300` を指定する
- コメントは他人の文章。調べもの用にだけ使い、転載しない（守ることの字幕と同じ扱い）。
  引用が要る場合は出典URLと投稿者名を添える

## 文字起こしドキュメントの形

- 先頭に数字：URL・チャンネル・登録者数・再生数・高評価・公開日・取った日時
- 要点を3つ（短く、自分の言葉で）
- 目次：時刻つきで5〜10個
- 本文：[mm:ss] を付けて、1分ごとに段落にまとめる
- 毎回新しいドキュメントとして保存する

## 成果物の置き場（この環境への適合）

- 既定はローカル：CSV と Markdown を調査ごとのフォルダに新規作成する
- Google スプレッドシート／ドキュメントが要る場合は、コネクタで**新規作成**する。
  既存のファイルは開かない・書き換えない（原典の規律どおり）

## この環境での注意（実測済み、2026-11-20）

- yt-dlp は `~/workspace/.venvs-yt/bin/yt-dlp`（2026.10.26）。このVMの TLS 中継の都合で
  **`--no-check-certificates` が必須**（スクリプトには組み込み済み）
- youtube-transcript-api は同じ venv に導入済み。このVMから字幕取得できることを実測済み
- faster-whisper は `~/.venvs/faster-whisper`（faster-whisper 1.2.1）。
  **PyAV は 12.3.0 に固定**すること（19.x では decode_audio が壊れる。2026-11-20 実測）
- RSS の views は取得時点の数字。日次で変わるので、比較は同日取得同士で
