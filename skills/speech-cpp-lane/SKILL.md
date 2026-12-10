---
name: speech-cpp-lane
description: VM側で日本語音声ファイルを文字起こし＋話者分離する常用レーン（speech.cpp ラッパー）。学会音声や対話録音の後処理で、話者ラベル付きセグメントが要るときに使う。出力は声アプリ（Web/APK）互換JSONと読みやすい txt。話者分離なしの長尺・多言語文字起こしは transcribe_recordings（faster-whisper）が担当。
---

# speech.cpp レーン（日本語文字起こし＋話者分離）

## 用途

- このVM上で、日本語の音声ファイル（学会セッション後の振り返り録音、対話・会議の録音など）を **話者ラベル付き** で文字起こしする後処理レーン。
- 基盤は speech.cpp v0.11.0（nyosegawa/speech.cpp、ggml系・CPU動作）。ASR＝Haas-ja-v1.0、VAD＝Silero VAD、話者分離＝Nemotron 3 Diarization の複合実行が検証済みの推奨形。
- モデル取得に HuggingFace のアカウント・同意・トークンは不要（GGUF変換済み配布を匿名取得できることを実証済み）。対照的に pyannote 経路は gated で本人の同意＋トークンが要る。

## 使い方（ラッパー経由が正規）

```sh
~/workspace/bin/speech-transcribe <音声ファイル> [--no-diarize] [--model haas-ja-v1.0] [--out <出力先dir>]
```

- 既定で ASR＋Silero VAD＋話者分離＋タイムスタンプを1コマンドで実行する。
- 入力が wav 16kHz モノラルでない場合は ffmpeg で自動変換してから処理する（変換用の一時 wav は出力先に残る）。
- 出力（既定は入力と同じ場所の `<名前>_speech/` フォルダ）：
  - `<名前>.segments.json`：声アプリ（Web/APK）と互換のセッション形式 `{title, createdAt, segments:[{startSec, endSec, speaker, text}], summary:{summary:"", learned:"", clinical:""}}`。話者ラベルは出現順に「話者1」「話者2」へ正規化。アプリに読み込んで要約欄を埋める流れにつなげられる。
  - `<名前>.txt`：`[話者N mm:ss] テキスト` 形式の読みやすい文字起こし。
  - `<名前>.raw.json`：speech.cpp の生出力（デバッグ・再変換用）。
- 終了時に処理時間／音声長／RTF を表示する。

直接叩く場合の推奨コマンド形（`SPEECH_MODEL_DIR` 必須）：

```sh
SPEECH_MODEL_DIR=~/workspace/voice-app/speech-cpp/models \
  ~/workspace/voice-app/speech-cpp/bin/speech asr haas-ja-v1.0 \
  --vad silero-vad --timestamps --format json <wav>
# 話者ラベル付きは --diarize nemotron-3-diarization を追加（出力スキーマが regions 形式に変わる）
```

## 検証済み性能（2026-11-20、このVMで実測。正本は ~/workspace/voice-app/speech-cpp/REPORT.md）

- **話者分離（Nemotron 3 Diarization、106MB）**：短ターン（6秒/ターン）サンプル2件とも **全ブロック純度100%・ラベル一貫で完全分離**。先行の sherpa-onnx 経路が両方失敗した条件。長ターン（約20秒/ターン）も純度100%、境界ズレ最大0.74秒。分離の処理は RTF 0.42〜0.94、ピークRSS最大168MBと軽い。
- **複合実行**（ASR＋VAD＋分離を1コマンド）：短ターン版で話者ラベル付きセグメントが正解どおりに得られた（38.80秒）。アプリ完成形の後処理はこの形で成立する。
- **ASR（VAD併用時）**：3モデル（Haas-ja／Parakeet JA／ReazonSpeech v2）とも全区間を起こせる。RTF は 1.00〜1.69 程度（この共有CPU VMでの壁時計・モデル読込込み）。

## 注意点

- **`--vad silero-vad` 併用が実質必須**：ファイル丸ごと投入では Parakeet JA／ReazonSpeech v2 は内容が欠落する（末尾区間だけ残る、実コラボで空出力など）。Haas-ja は丸ごとでも全区間起こせたが、VAD併用が無難で速い。ラッパーは常時 VAD を付ける。
- **分離の発話カバー量は sherpa-onnx より少なめ**：長ターン版で20秒ブロックに対し検出は約10秒・約5秒。純度（検出箇所の正確さ）は100%だが、発話を取りこぼす区間がある。「誰が話したか」の正確さ優先の出力と理解すること。
- **長尺（30分級）は未検証**：検証は最長85秒。長尺での処理時間・メモリ・分離安定性は未確認で、RTF 約1.0〜1.7 のままでは処理時間が長くなる見込み。
- **3名以上の分離・実会議音声（残響・単一マイク）は未検証**（モデル公称は最大8人）。
- **Android版はない**：speech.cpp のリリースは PC系OS（Windows／macOS／Linux）のみ。スマホ側のリアルタイム認識は APK の Android 標準 SpeechRecognizer、VM／PC側の後処理が本レーン、という役割分担。
- **ピークメモリ約1GB**：ASR のピークRSSは 712MB〜1055MB（Q8_0）。このVMの空きが細いときは他の重い処理と同時実行しない。
- 実コラボ音声では重なり発話・笑い声で同音異字の誤りが増える（3モデル共通の傾向）。

## transcribe_recordings（faster-whisper）との使い分け

| 条件 | 使うレーン |
|---|---|
| 日本語＋**話者分離が要る**（対話・質疑・複数人） | **本レーン（speech.cpp）** |
| 日本語の単独話者で、アプリ互換JSONが欲しい | 本レーン（--no-diarize でも可） |
| **長尺**（30分以上）・中断時の途中再開が要る | transcribe_recordings（60秒チャンク＋チェックポイント再開） |
| 日本語以外の言語・言語自動判定 | transcribe_recordings |
| 逐語精度を詰めたい長文の清書前の一次起こし | transcribe_recordings（境界の競合表示つき） |

## 構成（正本の場所）

- 本体とモデル：`~/workspace/voice-app/speech-cpp/`（`bin/speech` v0.11.0、`models/` 5種・計2.0GB、`SPEECH_MODEL_DIR` で参照）
- ラッパー：`~/workspace/bin/speech-transcribe`
- 検証記録：`~/workspace/voice-app/speech-cpp/REPORT.md`（2026-11-20 検証、2026-11-21 に trial フォルダから移設）
- 先行検証（sherpa-onnx 比較の物差し）：`~/workspace/voice-app/diarization-check/REPORT.md`
