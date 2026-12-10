---
name: deep_research
description: 調べ物の常用手段。外部情報を引く調べ物・事実確認は、単一事実も含めて原則これで進める。重ならないサブ質問への分解＋サブエージェント並列調査＋一次資料での裏取りで進める段取り。重い調査には上位モード grove-lite（木探索＋対抗監査）がある。
---

# deep_research — 並列ディープリサーチの段取り

原典は Google の Deep Research スキルの段取り（下記 SOURCE）。うちの委任ブリーフ・調査メモ3点書式・検品の仕組みに合わせて書き直した自前版。

**位置づけ（2026-12-04 本人指示で格上げ、2026-12-06 本人指示で強化）**：調べ物の常用手段。外部情報を引く調べ物・事実確認は、単一事実も含めて原則この段取りで進める。「単一事実だから軽いレーンでよい」という格付けはしない（2026-12-06 の Metaグラス Muse置き換え誤断定の教訓。本人が最先端の情報を握っている領域では、資料側の遅れがそのまま誤答になる）。上位モード grove-lite（下記）は、重い調査だけ本人が選んだときに切り替える。

## 使う場面／使わない場面

- 使う：外部情報を引く調べ物・事実確認のすべて。広い調査、多角的な比較検討、複数情報源の突き合わせが要る裏取り、結論がお金・安全・恒常ルールに効く調べ物はもちろん、単一事実の確認も含む
- 使わない：外部情報を引かないものだけ。手元のファイル・記憶・会話内容だけで閉じる確認、単純な計算・換算。その過程で外部の裏取りが必要になった時点から対象になる
- 振り分け：検索語自体が立たない「知らない分野のキャッチアップ」（界隈の用語・中心人物・媒体から掘り起こす調べ）は、専用スキル imozuru（~/workspace/custom-skills/imozuru/）を使う。imozuru で用語と論点が立ったら、個別の裏取りはこの deep_research に戻してよい
- 単一事実のときの縮小形：分解は2〜3角度（肯定側の証拠／否定・未対応側の根拠／鮮度・地域差）に絞り、並列は最大2体、予算は1体あたり検索4〜6回を目安に縮小してよい。ただし「一次資料を実際に開くこと」と「存在する側の証拠を探す角度」は縮小形でも省略しない

## 手順

### 1. 見取り図

- 範囲が本当に曖昧な時だけ、着手前に本人へ範囲を確認する。曖昧でなければ聞かずに進める
- 題材に馴染みがなければ、まず検索1回で全体像（論点・主要な情報源・対立点）を掴んでから分解する

### 2. 分解

- 質問を **重ならない3〜5個のサブ質問** に分解する（遅い・高コストなレーンが混ざる時は2〜3個に絞る）
- サブ質問ごとに、担当する角度・対象期間・情報源の範囲を変える。同じ角度を2体に割り当てない

### 3. 並列委任（予算つき）

- サブエージェントは同一ターンで並列に spawn する。委任は必ず委任ブリーフ定型（~/workspace/improvements/delegation-brief-template.md）の必須欄を全部埋めてから渡す。調査型＝読み取り専用が既定
- **予算をブリーフに明記する：1体あたり検索・ツール実行は8〜12回まで**
- 予算を使い切ったら、それ以上回さず「確認できた分＋残った穴」を返して止まるよう指示する。足りない分をそれっぽく埋めさせない
- ライブブラウザ（ログイン状態・実ページ操作）が要るサブ質問は、一般サブエージェントに渡さず browser.browse へ委任する（一般サブエージェントはライブブラウザを操作できない）
- **Chrome との分割（2026-12-04 本人指示）**：本人の Chrome（デバイスブラウザ）が立ち上げられる時は、ヤチヨ側のレーンと Chrome 側で調査を分割して並列に進める。割り振りの目安は、ログイン状態・実ページの確認・セラーへの問い合わせなど実ブラウザが要る分は Chrome 側、公開情報の横断検索・コネクタ・一次資料の読み取りはヤチヨ側。Chrome 側の委任文には従来どおり「タブのミュート」を含め、購入は本人の GO が前提。Chrome が使えない時はヤチヨ側だけで進め、その旨を報告に書く
- claude-ds へ渡す分はピーク帯ルール（平日 JST 10:00–13:00／15:00–19:00 は使わない）がそのまま効く
- 鮮度が要る X のキーワード検索は Weir レーンを割り当てる

### 4. 一次資料と引用

- 判断を左右する主張は、検索スニペットでなく一次資料（公式文書・論文原本・開示資料・実ページ）で確認させる
- 数字には原文の引用（または生の出力）を付けさせる。引用のない数字は未確認として扱う

### 5. 遅れの切り捨てと追加調査

- 結果は届いた順に読む。大半が終わって1体だけ詰まっていたら、その担当は打ち切って先へ進み、穴として記録する
- 重要な穴が残った場合のみ、追加調査は **1回まで**。対象を絞った追撃にする
- 高リスク／数字中心の報告では、統合前に検証専用のサブエージェントを新規に立てて裏取りさせる

### 6. 統合と報告

- 完了は下請けの自己申告でなく、親側の検品（成果物を開いて確認）で閉じる
- 報告は調査メモ3点書式で残す：①確認したこと（根拠・条件つき）②まだ確認していないこと（情報源が対立する点・欠けたデータは Unresolved として明記）③見直す条件
- 冒頭に結論を2文で置く。長い報告はドキュメント／Space にまとめ、チャットには結論＋リンク＋判断点だけを書く（認知負荷ルール）

## 上位モード grove-lite（2026-12-04 構築）

grove-insight（foxn2000/grove-deep-research、MIT）の木探索スケジューラと対抗監査つき統合工程を、うちの環境で動く形に移植したもの。検品と移植範囲の確定は ~/workspace/grove-trial/AUDIT.md。

### 切り替え条件

- 既定は通常モード（上の手順）。次のときにだけ grove-lite を使う：本人が「grove-lite で」「上位モードで」と選んだとき／結論が大きな判断（高額購入・恒常ルール・安全）に効き、数時間かけてもよい調べ物
- 作業場所は `~/workspace/research/<slug>/`（config.json、brief.md、ledger/、nodes/、synthesis/ を置く）

### 資産の置き場

- スケジューラとチェッカー：`grove/scripts/`（grove.py、digest.py、facts_index.py、footnotes.py、prose_check.py、abstract_check.py、claims_diff.py、cite_check.py）
- 運用マニュアル：`grove/references/`（tree.md＝木探索、explorer.md＝検索役と判定役、synthesis.md＝統合と組み立て、frameworks.md＝理論の地図と予測、writing.md＝報告書、output.md＝成果物、thinking.md＝思索モード）
- 2026-12-04 実走確認済み：init／pick／ingest（外部判定役）／tree／台帳記録、チェッカー4本＋cite_check＋abstract_check＋claims_diff の動作。prose_check の yomiyasu 連携はうちの v3 に合わせて適合済み（パス差し替え＋cwd と相対パス＋一時ファイル名の変更）

### 動かし方（worker=claude の pick／ingest 2段階）

1. 準備：brief.md（根の問い、成功の条件、素朴な問い、機構の仮説）を書き、config.json を置く。既定は `worker: "claude"`、lite は `runs: 30, concurrency: 6`、標準は `runs: 60, concurrency: 6`（同時6体が上限）、`wall_minutes: 120`、`checkpoint_every: 12`。**kind X（実験ノード）は使わない**（ネットワーク付き sandbox で他人のコードを動かす形になるため。必要になったら別途判断）
2. `grove.py init <dir>` → 第1層の問いを steer.jsonl の add で置く（Q と T を混ぜる。T は frameworks.md 5節の形）
3. 探索ループ：`grove.py pick <dir> --n <空き数>` がノードと prompt.md を出す → prompt.md を検索役サブエージェント（subagent.spawn、読み取り専用、背景実行）に渡す → 返却3ファイル（findings.jsonl／answer.md／children.jsonl）が揃ったら `grove.py ingest <dir> <id>` → 判定役プロンプトが出るので、新規文脈のサブエージェントに judge.json を書かせ、もう一度 ingest する。予算の75%で鮮度（F）ノードを足し、最終回は鮮度確認だけの周にする
4. 節目（ckpt）ごとに統合：digest.py で入力を作り、統合役が insights.json／frameworks.json を更新し、本体が未照合の中心事実 3〜5件を原文で照合して `grove.py mark` で記録する
5. 組み立て（synthesis.md 3節の lite 形）：証拠の束 → 論の設計（問いの連鎖・前提の台帳つき）→ 批判的監査（別の文脈）→ abstract_check.py → 改訂と骨格 spine.md → cite_check.py → quote_missing 等は V ノードで照合 → 骨格を直す
6. 執筆（writing.md）：report.md＋footnotes.json を作り、footnotes.py build／check、prose_check.py --yomiyasu、claims_diff.py を通す。本文に台帳の番号と仕組みの語を出さない

### 役割の読み替え（Codex／Fable／Opus の席をうちの担い手へ）

| grove の役 | grove-lite の担い手 |
|---|---|
| 検索役（Luna） | 検索役サブエージェント（subagent.spawn）。鮮度が要る X 検索は Weir、実ページは Chrome 分割ルールに従う |
| 判定役（Luna） | 新規文脈のサブエージェント（judge.json を書く） |
| 統合役・証拠の束（Terra） | Gemini Neon（--max-tokens 8192 固定。2026-12-09 本人決定で校閲・統合席は Hydrogen から Neon へ常用化）か claude-ds（ピーク帯ルール適用）。使えない時は Muse サブエージェント |
| 論の設計・改訂（Fable） | 本体（Muse）か新規文脈のサブエージェント |
| 批判的監査（Opus） | Gemini Neon の独立レビュー（壁打ち部屋 P4 と同じ形。作者と別文脈・別モデル系統に置く。2026-12-09 に Hydrogen から常用化） |
| 読者役・推敲（Sonnet／Haiku） | Muse サブエージェント＋yomiyasu |

### 入らないもの（移植対象外）

- worker=codex の既定経路と models.py の系統解決（Codex CLI は未ログイン。本人がログインしたら再評価）
- codex_role.py（Codex 役の起動）、trajectory.py（Codex セッション依存）、pdf_pages.py（macOS swift 専用。PDF 照合は cite_check 側で unchecked_pdf 扱いになる）
- 思索モード（thinking.md、elo.py）は未移植。必要になったら別途

## SOURCE

- 適合元：google-gemini/demolab の skills/deep-research（Apache 2.0、author: Google Gemini、version 1.0.0）。https://github.com/google-gemini/demolab
- 原典確認日：2026-11-30（clone は ~/workspace/deep-research-trial/vendor/demolab、読み取りのみ・未実行）
- 発端のポスト：@studio_yebisu https://x.com/i/status/2126968988630745186
- 常用化は 2026-11-30 に本人が決定。原典からの主な変更点：Antigravity 固有のサブエージェント名（research／browser）をうちの委任経路（subagent.spawn／browser.browse）に置換、委任ブリーフ定型と予算明記を必須化、報告形式を調査メモ3点書式＋認知負荷ルールに統一
- 上位モード grove-lite の移植元：foxn2000/grove-deep-research（MIT、commit c4763fd4bd393159e78324a87ae213f4003da4a0）。検品は ~/workspace/grove-trial/AUDIT.md、原典の読み取りコピーは ~/workspace/grove-trial/vendor/grove-deep-research。2026-12-04 に本人が構築を承認し、同日に配置と実走確認まで完了。常用手段への格上げと Chrome 分割ルールも同日の本人指示
