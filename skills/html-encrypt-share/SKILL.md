---
name: html-encrypt-share
description: Share an AI-made single HTML page only with people who know a password, by encrypting the file itself with StatiCrypt (AES-256) instead of trusting a hosting service with the plaintext. Use when the user wants to hand an HTML page/report to specific people with password protection, or asks how to share a page "with a password" or "securely".
---

# HTML暗号化配布（StatiCrypt）

AI が作った単一 HTML ページを、パスワードを知っている人にだけ見せたいときの配布フロー。ホスティング側のアクセス制御（Convika 等）に平文を預けるのではなく、**ファイル自体を暗号化してから渡す**。暗号化されたファイルは、どこに置いても、置き場所の管理者にも中身が読めない。

## 仕組み

- StatiCrypt 3.5.4（npm、~/workspace/tools/staticrypt/ に導入済み）が HTML を AES-256 で暗号化し、パスワード入力画面付きの単一 HTML に変換する。復号は閲覧者のブラウザ内の JavaScript で行う。
- 暗号化ファイルは誰でもダウンロードできる前提の設計。そのため **強さはパスワードの強さが全て**（手元で何度でも試せる＝オフライン総当たりが可能）。

## 手順

1. **単一ファイル化を確認する。** 対象は単一 HTML。外部の画像・CSS・JS を参照しているページは、その参照先が暗号化の外を通るので、先に単一ファイルへ埋め込む。
2. **パスワードは利用者が決める。** 目安は20文字以上の推測しにくいフレーズ。パスワードはメモリ・ファイル・台帳・ログに記録しない。実行時は環境変数 `STATICRYPT_PASSWORD` か伏せ字プロンプトでのみ渡す。
3. **暗号化する（往復チェック内蔵）。**
   `~/workspace/custom-skills/html-encrypt-share/scripts/encrypt-page.sh <input.html> [output-dir]`
   スクリプトは暗号化のあとに復号して原文と一致するかまで自動で確かめ、合格したときだけ OK を出す。
4. **渡す。** 暗号化ファイルは暗号文なので、Muse のストレージ、GitHub Pages、通常のファイル共有など、置き場所を選ばない。**URL とパスワードは別の経路で伝える**（URL はメール、パスワードはチャットや電話、が定石）。
5. **直したら再暗号化して差し替える。** バージョン管理の仕組みはないので、ファイル名や渡し直しで運用する。

## 限界（利用者に隠さない）

- パスワードを知っている人同士の転送は止められない。誰が見たかも分からない（個人単位の管理が要るなら Cloudflare Access のような本人確認型が別解）。
- パスワードを忘れたら復号できない。鍵の保管は利用者側。
- 暗号化できるのは HTML 本体だけ。ページが外部リソースを読む作りだと、その分は守られない（手順1で潰す）。

## 実測（2026-11-15、導入時検証）

- テストページ（318バイト）を暗号化 → 出力35,663バイト。原文のマーカー文字列とタイトルは出力に平文で残っていない（grep 0件）。
- 正しいパスワードで復号 → 原文と一致。間違ったパスワード → エラーで復号されず、ファイルも生成されない。
