# Slack 上の経緯（バックエンドカリキュラム）

slack-dump アーカイブ（NUTMEG Slack）から、バックエンドカリキュラムに関係する投稿を拾ったもの。2026-12-07 時点。

確認した範囲：#times-m1-hanada（2025-09〜）、#develop-nutmeg_seeds（2026-01〜）、#企画-バックエンド勉強会、#企画-バックエンド勉強会運営。

## 経緯

| 日付 | 場所 | 内容 |
| --- | --- | --- |
| 2025-07 | #企画-バックエンド勉強会 | BE 勉強会（全3回予定）を開催。Go のカリキュラムを Notion で作成。Railsではない |
| 2026-03-15 | #develop-nutmeg_seeds | 「FE / BE / Infra それぞれ、メンター向けにどの資料を見ればいいかまとめてほしい」という依頼に、Seeds 側は「新入生が来るまでの整備は難しい。今後誰かにカリキュラム作成をお願いしたい」と回答 |
| 2026-05-08 | #times-m1-hanada | メモ「バックエンドカリキュラム、そもそもでカリキュラム行く前にプログラミングについての勉強をした方が良いか？ / git,githubは次回以降」 |
| 2026-05-12 | #develop-nutmeg_seeds | 花田「いつまでに欲しいか」「ゴールは Seeds 側と作成者側どちらで決めるか」→ Seeds「締切は明確に決めていない（1ヶ月後締切というわけではない）。ゴールは PMMT 等で求めるレベルを聞いてから決める。Seeds 側で決める寄り」 |
| 2026-07-07 | #times-m1-hanada | メモ「カリキュラムはwindows ネイティブ版もほしい」 |
| 2026-07-15 | #develop-nutmeg_seeds | Seeds「pagebox のページが完成版？」→ 花田「作らせたけど中身の精査まだできてない」。Seeds から「説明文が初心者に対して少ないので精査してほしい」 |
| 2026-07-16 | #times-m1-hanada | メルカリの Go 入門記事を「ワンチャンバックエンドカリキュラムとして？」とメモ |
| 2026-07-22〜31 | #develop-nutmeg_seeds「BEメモ」 | 花田による章ごとの添削メモと、Seeds 3人からの改善案 → `REVIEW_FEEDBACK_raw.txt` |
| 2026-10-21 | #develop-nutmeg_seeds | 「カリキュラムを作るときは Notion の『Curriculum仮作成』データベースに下書きを書く」 |
| 2026-11-21 | #times-m1-hanada | 「認証基盤 / BEカリキュラム / gmdbリプレイス 覚えておいて私」 |

## 関連リンク

| 内容 | URL |
| --- | --- |
| 初版バックエンドカリキュラム（Rails、旧10章構成） | https://view.pagebox.iodine2.net/zjxxvcp599x4 |
| 改訂版の作業中 artifact（`curriculum/index.html` の元） | https://claude.ai/artifact/3WybueckqDLhuvqndatrAu |
| Notion「Curriculum仮作成」データベース | https://app.notion.com/p/nutfes-nutmeg/38241f19206380f8b779fc5fa4cb8b19?v=38241f192063806fb3ab000c769fdf0c |
| Notion「Seeds」トップ | https://www.notion.so/nutfes-nutmeg/Seeds-32a41f19206380ecb9d7c72d645539c4 |
| 2025年 BE 勉強会：Go カリキュラム | https://www.notion.so/nutfes-nutmeg/Go_-23141f192063809da817f838fe8f7b41 |
| 2025年 BE 勉強会：資料 | https://www.notion.so/nutfes-nutmeg/BE-22441f19206380e5981ee38033f860d6 |
| 2025年 BE 勉強会：WSL / Homebrew / Docker Desktop 環境構築 | https://www.notion.so/nutfes-nutmeg/Windows_WSL-Homebrew-DockerDesktop-23141f19206380c6993ec7de9f0d2430 |
| 2025年 BE 勉強会で共有された WSL2 + Docker 設定記事 | https://qiita.com/taka777n/items/ea3a1b3a2802aabf3db2 |
| メルカリ Go 入門記事（候補としてメモ） | https://engineering.mercari.com/blog/entry/goforbeginners/ |

## 未確認のもの

- 初版（pagebox）の本文。slack-dump では読めないため、ページを直接開いて確認する必要がある
- Seeds 側が PMMT で決めるはずだったカリキュラムのゴール（到達レベル）。Slack 上では結論が見つからなかった
- 「BEメモ」スレッドで共有されたファイル構成図の画像（アーカイブに含まれていない）
