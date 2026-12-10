---
name: calc_engine
description: 精密計算（Decimal）と表計算ファイルの数式評価を行う自作レーン。金額・割合などの誤差を許さない計算と、LibreOffice ハーネスが評価できない数式セルの値焼きに使う。
---

# calc_engine — 計算レーン

## 役割分担

- **LibreOffice レーン**（`~/workspace/bin/libreoffice-cli`）：文書・表の読み書きと形式変換を担当。ただし数式セルは LibreOffice が評価できず Err:510 になる欠陥がある（~/workspace/cli-anything-trial/TRIAL.md）。
- **calc_engine（このスキル）**：その補完。
  1. `scripts/calc.py` — 金額・割合などの精密計算（Decimal、丸め規則つき）を固定手順で実行する。
  2. `scripts/evaluate_sheet.py` — xlsx の数式セルを評価し、値が焼かれた xlsx を出す。LibreOffice レーンで数式入りの表を作ったら、仕上げにこれを通す。

## 1. calc.py（精密計算）

標準ライブラリのみ。システムの python3 で動く。

```bash
python3 ~/workspace/custom-skills/calc_engine/scripts/calc.py "0.1 + 0.2"
# {"expression": "0.1 + 0.2", "result": "0.3", "rounding": "none", "places": 0}

python3 ~/workspace/custom-skills/calc_engine/scripts/calc.py "1234 * 1.1" --rounding floor --places 0
# {"expression": "1234 * 1.1", "result": "1357", ...}
```

- 式は ast ホワイトリスト評価（eval() 不使用）。使えるのは数値リテラル、四則・剰余・冪、括弧、関数 `round / floor / ceil / abs / min / max / sum` のみ。それ以外（名前・属性アクセス・未知の関数）はエラーになる。
- `--rounding floor|ceil|half_up` と `--places N` で金額向けの丸めを指定できる。
- 結果は JSON で返る。数値は文字列（Decimal の通常表記）。

## 2. evaluate_sheet.py（数式評価）

`formulas` パッケージを使うため、専用 venv の python で実行する。

```bash
~/workspace/calc-engine-trial/venv/bin/python \
  ~/workspace/custom-skills/calc_engine/scripts/evaluate_sheet.py \
  入力.xlsx 出力.xlsx --report
```

- 入力ファイルは読み取りのみ。入力と出力に同じパスは指定できない（原本保護）。
- LibreOffice ハーネスが書く ODF 式（`=of:=SUM(...)`、`[.B1:.B2]` 形式）は評価前に Excel 式へ自動正規化する。
- 出力 xlsx は数式セルの計算結果がキャッシュ値として焼かれており、openpyxl の `data_only` 読みや LibreOffice 表示で値がそのまま取れる（Err:510 にならない）。
- `--report` で評価したセルの一覧（JSON）が返る。

## 検証済みの範囲（2026-11-24 実測、~/workspace/calc-engine-trial/TRIAL.md）

- calc.xlsx（LibreOffice ハーネス製、B3==SUM(B1:B2)）→ B3=350.5（LibreOffice 純正参照値と一致）。
- SUM / AVERAGE / MIN / MAX、四則とセル参照の組み合わせ、数式から数式への参照（チェーン）まで評価成功。
- 未検証：複雑な関数（VLOOKUP、IF の入れ子等）、ods 入力、複数シート間の参照、大規模ブックの性能。

## 注意

- 数式の評価結果は必ず独立確認（openpyxl data_only、または LibreOffice の CSV 化）とセットで使うこと。
- `formulas` のバージョンは 1.3.4 で固定（venv: ~/workspace/calc-engine-trial/venv）。更新したら TRIAL.md の実測ケースを再実行すること。
