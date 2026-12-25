# NUTMEG バックエンドカリキュラム

プログラミング初学者向けの Rails 8 バックエンド教材を、1ファイル完結の HTML として作っている。

## まず読むもの

1. `docs/HANDOFF.md`：制作方針・技術スタック・章構成・各章に書く内容・決定事項。**方針の正はここ**
2. `docs/REVIEW_FEEDBACK.md`：初版へのレビュー指摘と、どこまで反映したか。章を書き終えたら「状態」欄を更新する
3. `docs/REVIEW_FEEDBACK_raw.txt`：レビュー指摘の Slack 原文
4. `docs/SLACK_CONTEXT.md`：依頼の経緯、関連リンク、未確認事項
5. `reference/railstutorial-5.1/README.md`：下敷きにしている Rails チュートリアル（第4版）の節構成と、本カリキュラムとの対応

## 成果物

- `curriculum/index.html`：教材本体（全8章＋付録3本）。全章執筆済み（2026-12-11）。手順は Linux（WSL 相当）の Docker で検証済み。macOS と Windows ネイティブは実機未検証
- 元は claude.ai の artifact（https://claude.ai/artifact/3WybueckqDLhuvqndatrAu ）

## 書くときのルール

- 要約せず教材として書き切る（初版は箇条書きの見出しだけになり「中身が薄い」と指摘された）
- 全章に入れる要素は `HANDOFF.md` §6（ミニ練習の解答例、確認の問い、第6章以降の「自分で書いてみる」を含む。§12）。既存の CSS クラス（`.goalbox` `.pre` `.mock` `.cb` + `.cwhere` `.etabs` / `.epanel` `.err` `.pr` `.ck` など）を使う
- OS タブは macOS / Windows WSL / Windows ネイティブの3つ
- 本文・コード中のコメントはすべて日本語
- 第2章は別アプリ（toy_app）を作らず、sample_app のお試しブランチで scaffold して章末に捨てる（`HANDOFF.md` §9）。後の章で「第2章の〜」と書くときは、お試しブランチで作ったもの（今の sample_app には残っていない）として扱う
- 章の順は「第2章 scaffold → 第3章 Ruby → 第4章 静的ページ（HTML 入門）→ 第5章 見た目」（`HANDOFF.md` §10）。HTML のタグの基礎は第4章、CSS と Tailwind は第5章で扱う
- 第4章以降の章末は Pull Request で main に取り込む。テンプレートは第1章で置く（`HANDOFF.md` §11）
- パスワードと登録画面は第7章で Devise とまとめて扱う（`HANDOFF.md` §8）。第6章では `has_secure_password` を使わず、登録フォームも自作しない

## 原典（Rails チュートリアル）の参照

章を書くたびに、対応する原典の章を参照する。

1. `reference/railstutorial-5.1/README.md` の対応表で、書く章に対応する原典の章を確認する（新3章は原典4章、新4章は原典3章で、順番が入れ替わっている。新7章は原典7章＋8章＋9章、新8章は原典10章）
2. その章の原典ページを WebFetch で**最後まで**読む。1回では本文の途中で切れるので、`offset` を指定して続きを取得する
3. 原典が何をどの順で説明しているか、どこで演習を入れているかを参考にする。ただしスタックの違い（Docker / RSpec / Tailwind / Devise / Pundit / kaminari など）は `HANDOFF.md` に従って置き換える
4. 本文は自分の言葉で書く。原典の文章をコピーしたり、言い回しを少し変えて流用したりしない。原典のコード例も、本カリキュラムのスタックに合わせて書き直す
5. 原典を読んで `reference/railstutorial-5.1/README.md` の要点が不足・誤りだと分かったら、そこも更新する

## 手順の検証

- 教材に書くコマンドとコードは、Docker 上で実際に動かして確かめてから載せる（第1章は書いたとおりだと `rails new` が失敗していた）
- 検証用のアプリはスクラッチパッドに作り、ホストの 3000 番ポートは他で使われているので、検証用の compose ではポートを変える
- この環境では Docker Desktop の認証ヘルパーが失敗するので、公開イメージの pull は空の `DOCKER_CONFIG` を指定して行う
- スクリプトで同じファイルを1秒以内に書き換えると、Bootsnap のキャッシュで古い内容が読まれることがある（中身の長さが同じ場合）。書き換えたら `touch` で更新日時を進める

## 注意

- このリポジトリは **public**。Slack の原文や社内 Notion リンクを含むファイルを push する前に、公開してよいか確認する
- Rails チュートリアルの本文はリポジトリに保存しない。構成メモと原典リンクにとどめ、本文は書くたびに原典ページを読みに行く
