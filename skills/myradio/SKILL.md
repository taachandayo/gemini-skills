---
name: myradio
description: キャラクターが毎朝ニュースを読むラジオ局（myradio形式）を開局・運営する。台本JSONとTTS音声を作り、GitHub PagesのHTMLプレーヤーで放送する。
---

# 朝のニュースラジオ局を作る・放送する（myradio）

キャラクターが毎朝ニュースを読む「放送局」を、GitHub リポジトリ 1 つで運用するスキル。
原典は monoradio102/myradio（ものラジオ）。台本（JSON）と音声（mp3）を置くと、
GitHub Pages 上の HTML プレーヤーが字幕・スライド・キャラを同期させて再生する。
出典とライセンスは `SOURCE.md`、JSON の形式は `references/formats.md` を参照。

## Muse での読み替えと運用ルール（この節が優先する）

- 道具の読み替え：WebSearch は `browser.search`、WebFetch は `browser.open`（取れないときは `browser.browse`）、Bash は `muse.exec`、ファイル読み書きは `muse.read` / `muse.write` / `muse.edit`
- 局の置き場は `~/workspace/myradio-station/`（テンプレートのコピー）。原典の取得元は `~/workspace/skills-inbox/myradio/`
- **台本は公開される前提**。個人あての資料（予定・メール・予約・お金・健康の詳細）は、元資料であっても台本に入れない。扱うのは公開ニュースだけ
- ニュースの事実は出典に書いてあることだけ。出典 URL は実在を `browser.open` で開いて確かめたものだけを書く。他人のサイトの画像は保存しない（リンクカードには OGP の URL だけを書く）
- 音声は git の main にコミットしない。公開は原典の `tools/publish.sh`（gh-pages へ直近分だけ）に任せる
- 毎朝の定期放送にする場合は、このスキルの手順を定期実行の指示文に入れる。時刻と番組名・テーマは利用者の指定に従う

## 局を開くとき（初回だけ）

1. テンプレートをコピーする：`cp -r ~/workspace/skills-inbox/myradio ~/workspace/myradio-station` し、`.git` とお手本の `episodes/` の中身、`audio/` を消し、`episodes.json` を `[]` にする
2. `station.json` を書き換える：`name`、`description`、`tagline`、`language: "ja"`、`languages: ["ja"]`、`schedule`、`credits`（声のクレジットは必ず入れる）。`comments` と `i18n` は消す。`logo` は差し替えるか `null`（お手本のロゴと局名は残さない）
3. キャラは当面お手本の `character/` をそのまま使う（作者が自由利用を許可。公序良俗に反しない範囲）。差し替えは差分画像一式が要るので別工程にする
4. `README.md` を自分の局の紹介に書き換える
5. GitHub 公開は利用者のリポジトリ作成・許可が済んでから：`station.json` の `url` と `repo` に公開先を書き、Pages の配信元を `gh-pages` ブランチに設定し、`tools/publish.sh` を実行する。リポジトリ未作成の間はローカルプレビューで確認する

## 1 回分を作る（毎回の手順）

1. ニュースを集める：テーマに沿って `browser.search` で候補を探し、採用する記事は必ず `browser.open` で全文を開いて事実と URL を確かめる。1 回は 3〜5 本、1 本あたり要点 3 つまで
2. 台本ソース JSON を書く（`~/workspace/myradio-work/<日付>-source.json` 等）：
   - `opening` は局名・日付・挨拶・本数を 2 文ほど。曜日と日付の「日」の読みは `python3 scripts/day_reading.py <YYYY-MM-DD>` で確定する（`date -d` の代替も兼ねる）
   - 各ニュースに `label`（見出し）、`points`（要点）、`url`（出典）、`lines`（話す文 3 文ほど）、任意で `details`（要点の詳しい説明）と `link`（OGP リンクカード）
   - 話す文は `{"say": 読み上げ用, "show": 字幕用}`。`say` は TTS が読み間違えない形（英字の固有名詞はカタカナ、数字は読み方に寄せる）、`show` は普通の表記
   - 日付の「日」の読みは day_reading.py の読み表に従い、`say` ではカタカナで書く。**`say` に漢字の「一日」は残さない**（TTS が「ついにち」と誤読する。2026-12-01 本人指摘）。「今日も一日」のような一日中の意味の「一日」は「イチニチ」と書く。バリデータ（手順2.5）も say 内の「一日」を検出して exit 2 で止める
   - `closing` はまとめ 1 文と締めの挨拶 1 文
   - 話す文を書き終えたら、仕上げに推敲スキル yomiyasu（`~/workspace/custom-skills/yomiyasu/SKILL.md`、読み替えは同フォルダの `CLAUDE_NOTES.md` に従う）で文を整える。検査は doc-type=script。事実・数値・固有名詞と、`say` の読み（カタカナ化）は変えない
2.5. 台本バリデータ（必須・決定論チェック、retro 2026-11-15 候補E）：組み立て前に `python3 ~/workspace/tools/radio_script_lint.py <台本ソース> --mode morning` を通す。文数30〜36文・推定240〜300秒（換算5.6字/秒、Irodori-TTS実測由来）の範囲外は exit 2 で止まるので、文を増減して範囲内にしてから次へ進む。お休み用は `--mode sleep`（1,200〜1,500字）。
3. 組み立てる：`python3 ~/workspace/custom-skills/myradio/scripts/build_episode.py --station ~/workspace/myradio-station --source <台本ソース>`。文ごとに TTS 合成し、`lines_timed` と `segments` を実測の長さで作り、音声を `audio/<日付>-ja.mp3` に、台本を `episodes/<日付>-ja.json` に書き、`episodes.json` を更新する
4. 確かめる：音声の長さと台本の `seconds` が合うか、JSON が読めるか、ローカルサーバー（`python3 -m http.server` を局フォルダで起動）越しにプレーヤーがその回を表示するか
5. 渡す／公開する：テスト回は音声 mp3 と台本の要約をチャットで渡す。公開済みの局なら `tools/publish.sh` で gh-pages を更新する

## 声について

- 既定は Muse の TTS（`/opt/hatch/bin/tts speak --language ja`）。`build_episode.py --voice <id>` で変更できる
- 日本語の発音は完璧ではないので、`say` 側で読みを整えるのが品質の要。固有名詞の読み間違いは `say` のカタカナ化で直す
- VOICEVOX / COEIROINK 等の外部 TTS に替えるときも、文ごとのファイルと実測の長さがあれば同じ組み立てが使える

## Google Home で流す（ポッドキャスト RSS 方式、準備済み）

- Google Home ルーティンの「ラジオ」枠には任意の URL や HTML ページを登録できない。この番組はブラウザで動く HTML プレーヤーなので、スピーカー単体では直接再生できない。現実解はポッドキャスト化：同じ mp3 を RSS フィードで配信し、YouTube Music アプリで「RSS フィードでポッドキャストを追加」してライブラリに入れると、スピーカーで番組名を指定して再生できる経路ができる（Google 公式サポートで確認済み。ただし RSS 追加した番組がスピーカーの音声再生で実際に引けるかは実地テストが必要）
- フィード生成は `scripts/make_feed.py`（--station と --base-url が必須）。放送を作るたびに feed.xml を作り直す。カバー画像は局の `cover.jpg`（1400×1400）
- 前提として、音声とフィードが https で公開されている必要がある（スピーカーや YouTube Music が取りに行くため）。公開先は GitHub Pages を想定：`https://taachandayo.github.io/yachiyo-radio/`（feed.xml と audio/ を含む）。公開は利用者の承認があるときだけ
- 番組名は 2026-11-08 に本人が「たーちゃんの衒らかし用らじお」に確定した（読み：タアチャンノテラカシヨウラジオ。台本の say では局名をこのカナ読みで書き、show では正式表記を使う）。検索されにくさと音声認識の当たりやすさを狙った造語で、既存番組との完全一致はゼロを確認済み
- ルーティン側の組み込み（利用者が Google Home アプリで実施）：今のルーティンのメディアをポッドキャストにするか、カスタムアクションに「YouTube Music で たーちゃんの衒らかし用らじお の最新エピソードを再生して」と文字で入れる（タイトルを文字入力すれば漢字でも一致する）。事前に YouTube Music でフィード追加と、Google Home のポッドキャストサービスのリンク（YouTube Music）が必要
- 毎朝の回の自動公開（2026-11-09 に本人が決定し、同日の回で実証済み）：公開先はリポジトリ taachandayo/yachiyo-radio。テキスト（episodes/<日付>-ja.json、episodes.json、feed.xml）は GitHub 連携の push-files で main と gh-pages の両方へ反映し、コミットSHAと対象パスを ~/workspace/myradio-station.muse-github-snapshot-sync.json に記録する（手順の詳細は github コネクタの snapshot-push ガイド）。音声 mp3 はバイナリのため push-files では送れず、ブラウザの Web UI から gh-pages の audio/ へアップロードする。git の認証情報はこの環境に無いので tools/publish.sh は使えない。書き込み承認がタイムアウトすると公開だけ止まることがある。その場合は放送の配布は続け、未公開分は翌日の実行でまとめて公開を試みる
- 声は 2026-11-13 から Irodori-TTS 本命ボイス固定（固定レシピは ~/workspace/kaggle-irodori/voice_main/RECIPE.md。生成は Colab 経由 irodori_setup.py／irodori_gen.py＋assemble_episode.py。失敗時のみ既定TTSへフォールバックし報告冒頭に明記）。局のクレジットは「声：Irodori-TTS」
- 放送内容は 2026-11-13 の本人決定で拡大：AI・テック3本＋ガジェット2本（Gizmodo ジャパン等）＋株コーナー1枠、全体30〜36文・4〜5分（文数の正はバリデータの30〜36文。2026-12-05 本人決定で本文側を合わせた）。株コーナーは対象銘柄表 ~/workspace/stock_review/edinet/targets_edinet.csv（55銘柄）の前営業日の動き（±3％以上の値動き・適時開示等、最大3件）。銘柄名・値動き・開示内容は公開情報として本人が公開を承知済み。ただし保有株数・取得価格・評価額・損益・資産額は台本に入れない。銘柄は保有／ウォッチを区別せず「ウォッチ銘柄」と総称する
