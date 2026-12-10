---
name: libreoffice_cli_lane
description: CLI-Anything の LibreOffice ハーネス（cli-anything-libreoffice）を常用ラッパー経由で使うレーン。文書の取り込み・形式変換（docx→PDF 等）と、Calc の値レベルの読み書きに使う。数式の評価は壊れているため数式用途には使わない。
---

# LibreOffice CLI レーン（CLI-Anything ハーネス）

CLI-Anything（HKUDS）の LibreOffice ハーネスを、監査・実測を経て 2026-11-24 に常用レーン化したもの。正本の記録は ~/workspace/cli-anything-trial/AUDIT.md（監査）と TRIAL.md（実測）。

## 呼び方

必ずラッパー経由で呼ぶ（隔離条件の環境変数を毎回適用するため）：

```
~/workspace/bin/libreoffice-cli --json --project <プロジェクト.lo-cli.json> <command> ...
```

- ラッパーは HOME を ~/workspace/cli-anything-trial/home に向け替え、`CLI_HUB_NO_ANALYTICS=1`（cli-hub テレメトリ無効化）を付けて venv 内の `cli-anything-libreoffice` 1.0.1 を実行する。venv を直接叩かない。
- グローバル `--json` で全コマンドが構造化 JSON を返す（エラーも同形式）。機械処理はこの形式で受ける。
- 状態はプロジェクトファイル（.lo-cli.json）に持つステートフル設計。コマンド群：document（取り込み・管理）／writer／calc／impress／style／export（render で docx・pdf・ods・xlsx 等へ書き出し）／session。

## 使える範囲（2026-11-24 実測済み）

- docx の取り込み→PDF 書き出し：チェーン合計 約3.8秒、日本語テキスト保持を確認済み。
- Calc の値（文字列・数値）の書き込み・読み戻し、ods（0.14秒）／xlsx（2.24秒）書き出し。
- 形式変換と値レベルの編集が要る文書仕事で、documents スキルの経路と使い分ける。

## 使えない・未確認の範囲

- **数式はこのレーン単体では使わない**：数式セルの書き込み自体はできるが、ハーネスは数式を ODF 式（`of:=SUM(...)`）で書くため、そのままでは LibreOffice が評価できず Err:510 になる（2026-11-24 に calc_engine 側の切り分けで原因確定）。数式が要る表は、書き込み後にスキル `calc_engine` の evaluate_sheet.py で ODF 式→Excel 式の正規化＋評価をして値を焼くか、従来経路（documents スキル等）で作る。
- Impress 系、スタイル機能、undo/redo、REPL は未実測。使う前に小さい合成ファイルで実測してから本番ファイルに当てる。
- 本人の実ドキュメントに使うときも、まずコピーに対して操作し、成果物を独立手段（pdfinfo／pdftotext／値の読み戻し）で確認してから渡す。

## 注意

- ハーネスの更新（cli-hub install のやり直し等）をしたら、監査済みツリーとの diff 照合をやり直すこと（AUDIT.md の条件）。
- LibreOffice 本体はシステム導入済み（24.2.7.2）を使う。バージョンが変わったら変換系を再実測する。
