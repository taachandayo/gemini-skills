# Muse での読み替え（modern-web-guidance）

原典 SKILL.md を Muse のカスタムスキルとして使うための読み替えメモ。ガイドの内容は SKILL.md と guides/ が正。

- 発動範囲: 原典は「HTML/CSS/クライアント側JSの作業では必須・最初に実行」と強く書いているが、Muse では **Webページ／スペース／Webアプリを新規作成・改修するとき**に参照する。バックエンド、インフラ、通常のチャット回答には使わない。hallmark（デザイン指針）と併用する場合は、見た目の方向性は hallmark、実装手法の現代性は本スキル、と役割を分ける。
- 実行コマンド: 検索と取得は読み取り専用として使う。
  - `npx -y modern-web-guidance@latest search "<2〜5語のクエリ>" --skill-version 2026_11_09-5bcc021b`
  - `npx -y modern-web-guidance@latest retrieve "<id>"`
  - `legacy-scan` は、利用者が既存コードの棚卸しや modernize を頼んだときだけ使う。
- 注意（依存の自動取得）: npx は npm レジストリから公式パッケージ `modern-web-guidance` を都度ダウンロードして実行する。@latest 指定のため内容は版で動きうる。ガイド本文はローカルの guides/ にも同梱されているので、CLI が使えないときはそちらを読む。
- 報告の型: 原典は作業報告の末尾に「Modern Web Guidance」節を付けるよう求めている。Muse では、実際にガイドを参照して実装を変えたときにだけ、その旨を短く触れる（毎回は付けない）。
