---
name: claude-ds-delegate
description: "Delegate a self-contained subtask to the DeepSeek harness (claude-ds: Claude Code driven by DeepSeek models, running in this workspace) and verify the result before reporting. Use when the user says 「DeepSeekに投げて」「claude-dsで回して」「下請けに出して」, or when a bounded, checkable subtask (draft code, boilerplate, bulk text transformation, a second implementation to compare) is worth running on the cheaper DeepSeek lane. Muse stays the supervisor: brief, dispatch, inspect （検品）, report."
---

# claude-ds 下請け運用（DeepSeek delegation）

Muse が親玉・監督役、claude-ds（Claude Code × DeepSeek）が下請け。
このスキルは「投げっぱなし」ではなく、**ブリーフ → 実行 → 検品 → 報告**
までを1セットとして固定する。

## 呼び分け（いつ呼ぶか）— 2026-11-13 本人指示「必要な時のみ」

**既定は自力。**下請けは常時使うものではなく、下のどちらかの時だけ：

1. **本人が名指しした時**（「DeepSeekに投げて」「claude-dsで回して」等）
   → 即、下請けに出す
2. **名指しが無くても、下の「向いている」条件を全部満たし、明確に得な時**
   → 実行前に「DeepSeek に投げますか」と一声かける。勝手に常用しない

**向いている仕事**（委任の条件）
- 自己完結していて、成果物の正しさを Muse が検品できる
- 量で効く：定型コード、ボイラープレート、大量の変換・整形、下書きの量産
- 比較が効く：自分の案とは別実装・別案を並べて比べたい（セカンドオピニオン）
- 並行が効く：独立した下調べやドラフトを裏で回す間に本体を進められる

**自力でやる仕事**（委任しない条件。1つでも当てはまれば自力）
- 検品できない（正しさを確かめる手段が無い）
- 文脈依存が強い（会話の流れ、本人の好みや過去の決定に依存し、
  ブリーフに書き切れない）— 下請けはこの会話を見られない
- 秘密情報・個人情報を含む素材を扱う
- 小さい仕事（ブリーフを書く手間より自力が速い）
- 外部送信・購入・削除など実害に届く操作（そもそも委任禁止）

使った時は、報告で「DeepSeek が作り、私が検品した」と分かる形にする。

## 前提（実行前に確認）

- ラッパー：`~/workspace/bin/claude-ds`（素の `claude` には触らない）
- `claude` 本体は PATH に素では無い。先に通す：
  `export PATH=$HOME/workspace/bin/.path:$PATH`
  （シムの実体は mightycode-win/testbench の Claude Code 2.1.319）
- APIキーは `~/.config/claude-ds/key`（mode 600）か環境変数
  `DEEPSEEK_API_KEY` から読まれる。**キー値を表示・転記しない**
- 残高不足だと `API Error: 402 Insufficient Balance` が返る。その時は
  作業を止め、チャージ先 https://platform.deepseek.com/top_up を案内する

## 実行パターン

作業ディレクトリを決めて（使い捨ては /tmp、成果物は ~/workspace 配下）、
用途で2形を使い分ける。

**A. テキストだけ（生成・要約・Q&A）**

```bash
timeout 300 ~/workspace/bin/claude-ds -p "<自己完結した依頼文>" --tools "" < /dev/null
```

**B. ファイル作業（コード生成・編集）**

```bash
cd <作業dir>
timeout 600 ~/workspace/bin/claude-ds -p "<自己完結した依頼文>" \
  --tools "Bash,Read,Write,Edit" --permission-mode acceptEdits < /dev/null
```

既知の挙動（2026-11-13 実演で確認）：
- ファイルの**作成・編集は通る**が、スクリプト**実行系の Bash は承認待ちで
  止まる**ことがある。実行と検証は委任せず、戻ってきた成果物を
  Muse 自身が実行・テストして検品する前提でブリーフを書く
- 出力冒頭の `[claude-code:unrecognized_model] {...}` は想定内の警告。
  報告に混ぜない
- ラッパーは effort=max 固定。ターン数がそのままコストになるので、
  ブリーフは短く具体的に（対象ファイル、完了条件、禁止事項を明記）。
  下請けはこの会話を見られない — 文脈は全部ブリーフに書く

## モデル選択

- 既定：Flash（`deepseek-flash[1m]`）。大抵の下請けはこれで足りる
- 判断が重い仕事だけ Pro：DS版ラッパー
  `~/workspace/superpowers-ds/edition/claude-ds/claude-ds` に
  `--model opus` を付ける（opus階層が `deepseek-v4-pro[1m]` に写る。
  料金は Flash の約4倍・テキストのみ）
- 料金ルール（2026-11-17 本人の恒常指示）：**ハーネス使用はオフピークのみ**。
  ピーク帯（平日 JST 10:00–13:00 / 15:00–19:00 = UTC 01:00–04:00 / 06:00–10:00、
  全価格2倍）は、ラッパー入口の ds-peak-guard.py が機械的に止める（exit 3）。
  止まったら「ピーク帯のため見送り」として報告し、オフピークに回す。
  例外は本人が明示承認した時だけ（CLAUDE_DS_ALLOW_PEAK=1）。中国の祝日は
  安全側にピーク扱い（割引日を逃しても、ピーク料金は払わない側に倒す）

## 委任テンプレート（タスク契約形式、2026-11-15 から試行）

Harness Guide（@0xTrackmind の記事）のタスク契約テンプレートを、claude-ds への委任にも
サブエージェントへの委任にも共通の定型として試行する。bounded 試行：2026-11-15 から
次の委任5回で使い、効き目（成果物の自己申告ズレ・差し戻しの減少）を見て恒常化を判断する。

```
Goal:           （何を達成するか。1行）
Constraints:    （触ってはいけないもの、守る条件、禁止事項）
Deliverable:    （返してほしい成果物の形）
Done when:
  - （完了条件を、検証できる形で箇条書き。全行に証拠が付けられる書き方にする）
Needs approval: （承認が要る操作。無ければ「なし」）
If blocked:     stop, write what you tried, do not guess
                （詰まったら推測で進めず、試したことと詰まった箇所を明示して報告する）
```

要点（記事の指摘どおり）：
- 一番効くのは **Done when**。無いと「少し易しい版の問題を解いて成功と報告される」
- 一番飛ばされやすいのは **If blocked**。止まる指示が無いエージェントは常に推測を優先する
- 検品側は、Done when の各行に証拠が付いているかで見る（次の「検品」節とセット）

試行1回目（2026-11-15）：Harness Guide 原文からの素材抽出をこの形式で委任し、
10項目チェックリスト等の Deliverable が欠けなく返却された（If blocked は発動せず）。

## 検品（必須・省略不可）

- DeepSeek の自己申告（「作りました」「成功しました」）は**主張**であって
  事実ではない。成果物を必ず自分の目で確かめる：ファイルを読む、
  テストやスクリプトを実行する、差分を見る
- 検品で落ちたら、直すのは自分でやるか、差し戻しブリーフでもう1回だけ。
  無限リトライしない
- 報告では「DeepSeek が作り、私が確認した」形で、確認した内容を具体的に
  書く。未確認の部分は未確認と言う

## 委任してはいけないもの

- 秘密情報・個人情報を含む素材（ブリーフはそのまま DeepSeek API に流れる）
- 外部送信・購入・削除など実害に届く操作の下請け実行
  （権限は委任で広がらない。やるなら Muse 自身が本人の承認のもとで）
- 検品できない仕事（正しさを自分で確かめる手段が無いもの）

## 失敗時

- 402 → 残高不足として報告し、チャージリンクを出す。再試行しない
- タイムアウト → 部分成果があればそれを検品してから報告。無ければ失敗として報告
- 応答が壊れている → 1回だけブリーフを絞って再送。それでもダメなら自力でやる
