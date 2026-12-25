# バックエンドカリキュラム制作 引き継ぎ資料

NUTMEG 向けバックエンドカリキュラムを HTML 教材として制作中。チャットから Claude Code へ移行するための引き継ぎ。

## 1. 何を作るか

Rails チュートリアル（第4版 / Rails 5.1）の章構成を下敷きにしつつ、技術スタックを現代化し、初学者向けに大幅加筆した独立した教材。

- 成果物：1ファイル完結の HTML（サイドバーで章切り替えするシングルページ）
- 対象：プログラミング完全初学者
- ゴール：チーム開発で即戦力になれるレベル

### 最重要の反省点

初版は「カリキュラム設計書」になってしまい、中身が薄いという指摘を受けた。各章を「学習目標 → 変更点 → 実装ステップ → チェックリスト」の要約フォーマットに押し込んだため、肝心の教える内容が箇条書きの見出しだけになっていた。

**今回は要約せず、教材として書き切ること。** Rails チュートリアル本家が数万字かけて説明している内容量を目安にする。「旧版からの変更点」セクションは全廃（教材利用者には不要な情報のため）。

## 2. 技術スタック（確定）

| 分類 | 使うもの |
| --- | --- |
| 言語 | Ruby 3.3 |
| フレームワーク | Ruby on Rails 8.1 |
| 開発環境 | Docker + Docker Compose（ローカルに rbenv / Ruby を入れない） |
| エディタ | VS Code |
| バージョン管理 | Git / GitHub（Bitbucket ではない） |
| DB | PostgreSQL 16 |
| 画面 | ERB / Tailwind CSS / Hotwire |
| 認証 | Devise |
| 認可 | Pundit |
| テスト | RSpec / FactoryBot / Capybara |
| ページネーション | kaminari |
| 仕様書 | モデル定義 YAML（`docs/specs/*.yml`） |

## 3. 開発手法：TDD ではなく SDD

Rails チュートリアル本家は TDD（テスト駆動開発）だが、本カリキュラムは SDD（仕様駆動開発）を採用する。

理由：

- NUTMEG にはテスト文化がまだ浅い
- AI コーディングとの相性を考えると、仕様が明文化されている方が精度が上がる
- 初学者が「テストの書き方」と「アプリの作り方」を同時に学ぶのは負荷が高い

具体的な進め方：

- 各機能を作る前に `docs/specs/` 配下に「モデル定義 YAML」を書く
- その YAML を見ながら実装する（scaffold のコマンド引数も YAML から導かれる）
- テストは「仕様どおり動いているかの検算」という位置づけ。網羅は目指さない

仕様 YAML の形式（第2章で導入）：

```yaml
model: Micropost            # モデル名
description: ユーザーが書く短い投稿
attributes:                 # 列。scaffold / migration の引数になる
  content:
    type: text              # string / text / integer / boolean / references
    description: 投稿の本文
    validations:            # Rails の validates にそのまま対応させる
      presence: true
      length:
        maximum: 140
associations:
  belongs_to: user
  # on_delete: 削除時の扱いを日本語で書く（dependent に対応）
```

DDD との関係：

- 書く仕様は「そのサービスが扱うもの（ドメイン）の定義」であり、DDD の入口にあたる
- 難しい理論は扱わず、「まずドメインを言葉にする」ところから始める

OpenAPI について：

- 1〜8章は画面主体のため OpenAPI は使わない（モデル定義 YAML で代替）
- API 章を将来作る場合は OpenAPI YAML を仕様とする（committee-rails 方式を想定）

## 4. 章構成（確定）

旧10章構成から変更あり。旧7〜9章を統合したため全8章＋付録3本。

- はじめに：概要・技術スタック・SDD の説明・3OS の環境準備・ターミナルの開き方
- 第1章：環境構築と GitHub
- 第2章：scaffold で全体像をつかむ（MVC 入門）※sample_app のお試しブランチで作り、章の最後に捨てる（§9 参照）
- 第3章：Rails 風味の Ruby ※原典の4章。2026-12-16 に原典3章と入れ替え（§10 参照）
- 第4章：静的ページとテスト入門（HTML 入門） ※原典の3章
- 第5章：見た目とレイアウト
- 第6章：User モデル
- 第7章：認証（Devise）と E2E テスト ※旧7章＋旧8章＋旧9章を統合
- 第8章：認可とユーザー管理 ※旧10章
- 付録A：困ったときは（エラーの読み方・ログの追い方）
- 付録B：ファイル構成早見表
- 付録C：用語集

### 旧版からの構成変更点

- 旧7章（ユーザー登録）・旧8章（ログイン手実装）・旧9章（Remember me）を第7章に統合。手実装をやめて Devise を採用し、登録画面も Devise のものを使う。Remember me とセッション固定化攻撃は章を分けずセクションとして内包する
- 旧7章で扱っていた form_with・エラー表示・Turbo の 422 は、第8章のプロフィール編集に移動
- Capybara の説明を第3章から第7章へ移動（実際に使う場所で説明する方が理解が早い）
- 第5章に CSS の基礎説明を追加してから Tailwind を導入（それまでに CSS を学ぶ箇所がないという指摘への対応）。HTML のタグの基礎は、ビューを自分で書き始める第4章に置く
- 第8章で認証と認可の違いを明示してから Pundit を導入
- デプロイは必須から外し「任意」扱いに（初学者が序盤でインフラは負荷が高い）

## 5. 各章の内容

### はじめに

- このカリキュラムを終えたときにできるようになっていること
- 技術スタック一覧（「ひとことで言うと」の列を付けて平易に）
- なぜ TDD ではなく SDD か、DDD との関係
- ターミナルの開き方（OS別）、コマンドをどこに打つかの凡例
- 章の進み方一覧

### 第1章 環境構築と GitHub

手順の順序（旧版から修正済み）：

1. 事前準備（Docker Desktop / VS Code のインストール、OS別）
2. GitHub リポジトリ作成 ＋ SSH 鍵の登録（詳細手順を記載する）
3. 作業フォルダ作成、Dockerfile と docker-compose.yml を書く
4. コンテナ内で rails new（使い捨てコンテナを使う）
5. コンテナ起動、Hello World 表示
6. GitHub へ push
7. Pull Request のテンプレート（`.github/pull_request_template.md`）を置いて push（§11）

前提知識ブロックで説明するもの：

- Ruby とは
- Ruby on Rails とは（ミールキットのたとえ）
- Git と GitHub とは
- Docker とは（冷凍された完成品キッチンのたとえ）
- なぜ Docker を使うのか（rbenv を使わない理由）

### 第2章 scaffold で全体像をつかむ（MVC 入門）

原典の toy_app（別アプリ）は作らない。sample_app の `try-scaffold` ブランチで User / Micropost を scaffold し、章の最後に `db:rollback STEP=2` → コミット → `git switch main` → `git branch -D` で捨てる（§9 の決定事項）。

冒頭に用語説明を置く：

- MVC（レストランのたとえ）
- scaffold
- CRUD
- REST と HTTP メソッド
- マイグレーション（変更履歴つき指示書のたとえ）

内容：

- 仕様 YAML を書いてから scaffold する流れ
- 生成されたファイルで MVC を確認（ファイルツリー図を入れる）
- リクエストの流れを図示（ブラウザ → routes → Controller → Model → View）
- REST アクションは実質使う5つを主役にする
  - 全件取得 index / 単体取得 show / 新規作成 create / 更新 update / 削除 destroy
  - new と edit は「フォームを表示するだけの補助役」として補足扱い
- CLI 操作に慣れるセクション（ls, cd, pwd, docker compose 系）とミニ練習

### 第3章 Rails 風味の Ruby

- 冒頭で「なぜ3章で文法か」の位置づけを説明する（第2章の scaffold で実物のコードを見た直後に回収し、第4章で自分の手で書く前に土台を作る、という意図）
- この章に成果物はない（コンソールで手を動かす回）。sample_app は第1章の状態なので、コンソール例は ApplicationRecord・StaticPagesController・ApplicationController だけを使う
- 内容：
  - データの入れ物4種（文字列・配列・ハッシュ・シンボル）
  - 式展開がダブルクォートでしか効かない点
  - each とブロック（ビューの一覧表示と結びつける）
  - 条件分岐、nil、Ruby で false と nil 以外は真である点
  - クラスと継承（この章の山場）
    - 「空の user.rb で DB 操作ができるのはなぜか」の回収
    - ActiveRecord::Base → ApplicationRecord → User の継承図
  - Rails でよく見る書き方（ぼっち演算子、`||=`、`?` と `!` の慣習）
- 学んだ文法を使う full_title ヘルパーは、第4章のステップ8で作る

### 第4章 静的ページとテスト入門（HTML 入門）

- 最初に「準備：HTML の最低限のタグ」（タグの表・属性・ERB は HTML ＋ 少しの Ruby であること）
- scaffold に頼らず自分でコントローラとビューを作る
- RSpec と FactoryBot を導入（Capybara はここでは扱わない。7章と明記する）
- RSpec = テスト本体 / FactoryBot = テストデータの雛形（クッキー型のたとえ）
- わざとテストを壊して赤くなるのを体験させる
- SDD におけるテストの位置づけ（検算役）
- 第3章の文法を使って full_title ヘルパーを作り、Home のタイトルをサイト名だけにする（必須のステップ。第5章はこれが済んでいる前提）
- 章末は Pull Request で取り込む（push -u → PR 作成 → Files changed で見直し → GitHub でマージ → git pull → branch -d）。流れを詳しく書くのはこの章だけで、第5章は同じ手順を短く繰り返し、第6〜8章は「自分で書いてみる」にして答えを折りたたむ（§11・§12）

### 第5章 見た目とレイアウト

- 用語：CSS とは / ERB とは（おさらい）/ Tailwind とは / パーシャルとは
- HTML の全体像（DOCTYPE〜body）をレイアウトのおさらいとして見せる。タグの表は第4章を参照させる
- レイアウトファイル（application.html.erb）と yield の説明
- Tailwind 導入、クラス名の読み方を解説
- ヘッダー・フッターをパーシャルで作る
- Tailwind のウォッチャーは compose の別サービス `css`（`bin/rails tailwindcss:watch[always]`）で動かす。Windows ネイティブは `[poll]`。`bin/dev` は使わない
- 補足として「バックエンド学習にビューは必要か」の論点に触れる（API だけ作って CLI で確認する進め方もあるが、初学者は画面が出た方が学習が続く、フォーム送信やセッションは画面がないと実感しにくい、という理由で採用。ただし装飾は最小限にとどめ CSS の細部には立ち入らない）

### 第6章 User モデル

- 用語：マイグレーションとは（再訪）/ バリデーションとは
- 「CLI で実行、エディタで記述」の役割分担を明記する（指摘あり）
  - 生成と実行はターミナル、中身の記述は VS Code
- 仕様 YAML を書く → マイグレーション → バリデーション → 動作確認
- DB 側とアプリ側の二重の制約について
- User は name と email のみ。パスワードは扱わない（§8 で B案に決定）

### 第7章 認証（Devise）と E2E テスト

旧版の7章（ユーザー登録）・8章（ログイン）・9章（Remember me）をまとめた章。登録画面は自作せず Devise のものを使う（§8 参照）。

- 用語：認証とは / セッションとは（クロークの番号札のたとえ）/ Cookie とは / Devise とは / ハッシュ化とは / Strong Parameters / flash / Capybara
- パスワードとハッシュ化はこの章で初めて扱う（§8 で B案に決定）
  - 平文で保存してはいけない理由と、ハッシュ化の原理（一方向・ソルト・bcrypt）を、Devise を入れる前に説明する
  - `encrypted_password` カラムに入る値を rails console で見せ、Devise の裏で何が起きているかを隠さない
- なぜ手実装ではなく Devise か（実務では自前実装しない、学習負荷）
- ただし「魔法の箱」にせず、ログインの仕組みを図解して理解させる
- Devise 導入
  - 6章で作った users テーブルに Devise を後付けする。生成されるマイグレーションの `email` 列が既存と重複するので、その行を消す手順をハマりどころとして書く
  - Devise 5 では initializer に `error_status = :unprocessable_content` / `redirect_status = :see_other` が最初から入っており、Turbo のハマりどころは解消済み
  - email の必須・形式・重複・小文字化は `:validatable` に任せ、6章のモデルの email バリデーションは長さだけ残す。形式は `config.email_regexp` に6章の正規表現を設定する（6章のテストがそのまま通ることを検算として見せる）
  - `:recoverable` はメール送信が必要になるので外す
- 登録画面に name 欄を追加する
  - Devise のビューを生成して編集する
  - `configure_permitted_parameters` で name を許可する。ここで Strong Parameters を説明する（「受け取ってよい項目だけを通す名簿」）
- flash をレイアウトに表示する（Devise のログイン・ログアウトのメッセージで確認）
- ヘッダーのログイン状態切り替え、ログイン必須ページ（`authenticate_user!`）
- セクション：ログイン状態の保持（Remember me）
- セクション：セッション固定化攻撃
  - 同一セッションで成りすます攻撃であること
  - 対策はログイン成功時にセッションIDを再発行すること
  - Devise は対策済みだが、仕組みの理解が重要
- Capybara で E2E テストを書く（登録 → ログイン → ログアウト）。Capybara の説明はここに置く

### 第8章 認可とユーザー管理

旧版の10章。ユーザー一覧・詳細・編集を自分で作り、そこに権限をかける。

- 認証と認可の違いを最重要項目として冒頭で説明する
  - 認証＝あなたは誰か（7章でやったこと）
  - 認可＝あなたは何をしてよいか（この章）
  - 具体例で示す（太郎が自分のプロフィールは編集できるが花子のは編集できない）
- ユーザー一覧・詳細・プロフィール編集を作る
  - form_with でのフォーム作成、バリデーションエラーの表示
  - Turbo の 422 問題（`status: :unprocessable_content` が必要。Rails 8.1 では旧名の `:unprocessable_entity` は非推奨）をハマりどころとして明示
  - 更新成功時の flash
- admin フラグの追加（Strong Parameters に含めてはいけない理由も説明）
- Pundit 導入、UserPolicy の作成
- コントローラとビューの両方でポリシーを使う（ビューは見た目、コントローラが本当の防御）
- kaminari でページネーション
- 認可のテスト（URL 直叩きを想定して書く）

### 付録A 困ったときは

- エラーは失敗ではなくコンピュータからの手紙、という姿勢の話
- エラー画面の読み方（種類 → メッセージ → 発生場所 → コード の順）
- `app/` で始まる行が自分のコード、という探し方のコツ
- ログの追い方（`docker compose logs -f web`、Parameters を見る）
- 自分でログを出す方法（`Rails.logger.debug`）
- よくあるエラーと対処（NoMethodError, RecordNotFound, RoutingError, PG::ConnectionBad, Migrations are pending, Turbo で画面が変わらない）
- 解決しないときの順序、質問するときのテンプレート

### 付録B ファイル構成早見表

- よく触るファイルのツリー図
- 「やりたいこと → 書く場所」の逆引き
- よく使うコマンド早見表

### 付録C 用語集

- 環境・ツール／Rails の基本概念／認証・認可／テスト・開発手法 の4分類

## 6. 全章に共通して入れる要素

レビューで挙がった要望への対応。すべての章に入れること。

- **ゴール設定**：章の冒頭に「この章が終わると、できるようになること」を明記
- **前提知識ブロック**：その章で出てくる用語を冒頭にまとめる。可能な限り「たとえるなら」を添える
- **完成イメージ**：ブラウザ風のモックアップを HTML/CSS で描く（実スクリーンショットは用意できないため疑似的に再現する）
- **概念図**：処理の流れやファイル構成を図示する
- **コマンドの実行場所を明示**：コードブロックの右上にバッジを出す
  - ホスト（自分の PC のターミナル）
  - コンテナ内（`docker compose exec …`）
  - エディタ（VS Code でファイルを編集）
- **3OS のコマンド併記**：タブ切り替えで Mac / Windows WSL / Windows ネイティブ
- **つまずきポイント**：その章で起きやすいエラーと対処
- **ミニ練習**：手を動かして確認する小課題。すべてに折りたたみの解答例（`details.ans`）を付ける。わざと壊す練習は「実行する前に結果を予想して書き出す」形にする（§12）
- **確認の問い**：完了チェックリストの前に置く。理解を確かめる問いを3〜5個並べ、問いを押すと説明している場所に移動する（`jump(章, id)`）。「説明できる」という自己申告の項目はチェックリストに書かず、問いにする（§12）
- **完了チェックリスト**：やったこと・確かめたことだけを書く
- **自分で書いてみる**（第6章以降）：前の章と同じ形のコードは、空欄や折りたたみにして先に自分で書かせる（§12）

## 7. OS 対応方針

3環境すべてに対応する。Docker の中で作業するため差は小さいが、以下の箇所で差分が出るので各章でタブ切り替えを用意する。

- **macOS**
  - 素直に動く。ターミナル.app を使う
- **Windows WSL（推奨）**
  - `wsl --install` で Ubuntu を導入
  - プロジェクトは必ず `/home/ユーザー名/` 配下に置く（`/mnt/c/` だとファイル監視が効かずホットリロードが遅い）
- **Windows ネイティブ**
  - PowerShell を使う
  - 改行コードを LF にする必要がある（CRLF だとコンテナ内でエラー）
  - `$(pwd)` ではなく `${PWD}`、行継続は `\` ではなく `` ` ``

## 8. 決定事項：パスワードと登録画面は第7章で Devise とまとめて扱う

2026-12-08 に B案で決定。2026-12-10 に、旧7章（自作の登録フォーム）と旧8章（Devise）を統合し、全8章にすることを決定。

- 第6章ではパスワードに触れず、User は name と email のみ扱う
- パスワードとハッシュ化は第7章で Devise と一緒に学ぶ
- `has_secure_password` は使わない。書いたものを消す手戻りを避けるため
- 登録画面も自作しない。自作の登録フォームを作っても、Devise を入れると Devise の登録画面に置き換わり、同じ手戻りが起きるため
  - 自作フォームで教える予定だった form_with・エラー表示・Turbo の 422 は、第8章のプロフィール編集で扱う
  - Strong Parameters と flash は第7章（Devise の登録画面に name を足すところ）で扱う
- B案の弱点は、ハッシュ化の原理が Devise の裏に隠れやすいこと。第7章で、Devise を入れる前に原理を説明し、入れた後に保存値を確認させて補う

検討した選択肢（記録として残す）：

- A案：6章で `has_secure_password` によるハッシュ化を教え、Devise の章で差し替える。原理の理解は深まるが、`password_digest` → `encrypted_password` の差し替えで手戻りと混乱が出る
- B案（採用）：上記のとおり
- 登録画面について、「7章で自作の登録フォーム → 8章で Devise に置き換え」の9章構成も検討したが、手戻りがあるため不採用

## 9. 決定事項：第2章は toy_app を作らず、sample_app のお試しブランチで scaffold する

2026-12-16 に決定。

- 原典どおり別アプリ（toy_app）を作ると、sample_app → toy_app → sample_app とフォルダとアプリを行き来することになり、初学者が「なぜ別のアプリを作るのか」で迷う。全体像を見せることは必要だが、それをアプリ単位で分ける必要はない
- 第2章は sample_app の `try-scaffold` ブランチで User / Micropost を scaffold し、全体像を見たらブランチごと捨てる。ブランチで「試して捨てる」体験が第2章、「作って取り込む（マージ）」が第4章（静的ページ）という分担になる
- 片付けの順番は ① `db:rollback STEP=2` → ② `git add .` と `git commit`（コミットしないと未追跡ファイルが main に付いてくる）→ ③ `git switch main` → ④ `git branch -D`。DB は Git の管理外なので、ロールバックを忘れると users テーブルが残り、第6章の `db:migrate` が `PG::DuplicateTable` で止まる。直し方（サーバーを止めて `db:drop db:create`）を第2章と第6章のつまずきポイントに載せた
- 題材は User / Micropost のまま。第3章・第6章・第8章の「第2章の User は〜」という説明がそのまま使える
- 検討した別案：Toy アプリ自体をやめ、MVC の説明を静的ページの章に移す。教材は短くなるが、モデルと DB を動かして見せられるのが第6章まで遅れるので不採用

## 10. 決定事項：Ruby の章を第3章、静的ページの章を第4章にする

2026-12-16 に決定。原典（第3章 静的ページ → 第4章 Ruby）とは順番を入れ替えた。

- 原典の順では、Ruby の文法を知らないまま静的ページの章で RSpec の `describe ... do` やシンボルを書き写すことになる。初版レビューでも「Ruby の基本文法を4章でやってよいか」と指摘されていた
- 第2章の scaffold でコードを一度見た直後に文法を学べば、「さっき見たコード」を例にでき、文法だけの章が無味乾燥にならない。そのうえで第4章から、意味を分かった状態で自分の手で書く
- HTML のタグの基礎も同じ理由で、第5章から第4章の冒頭（「準備：HTML の最低限のタグ」）に移した。ERB は HTML ＋ 少しの Ruby なので、ビューを自分で書き始める章で押さえる。第5章は CSS・Tailwind・共通部品という「見た目」に絞り、名前も「見た目とレイアウト」にした。「第3章（旧）と第5章の違いが分からない」という問題もこれで解く
- 旧第4章の任意チャレンジだった full_title ヘルパーは、Ruby の文法と静的ページの両方が揃う第4章のステップ8（必須）に移した。第5章の「チャレンジをした人／していない人」の分岐もなくなった
- sample_app の状態の変化（静的ページ → full_title → 第5章）は入れ替え前と同じ。Ruby の章は第1章直後の状態でコンソール例が動くことを Docker で確かめた

## 11. 決定事項：第4章から、章末の取り込みを Pull Request で行う

2026-12-25 に決定。はじめにのゴール「Pull Request でレビューを受けられる」を教える場所がなかったため。

- テンプレートは NUTFes/group-manager-2 の `.github/pull_request_template.md`（公開リポジトリ）を下敷きにし、学習者が Issue を使わないので「対応Issue」欄を外した。第1章のステップ8で置く
- 初めてブランチを取り込む第4章で流れを詳しく教え、第5〜8章の章末も同じ流れにする。毎回テンプレートを書くことで書き方を身につける
- 1人で進めるので、レビューは Files changed での自己レビューで代える。勉強会でメンターが付く場合は、ここでレビューしてもらえる
- マージ方法は既定の Create a merge commit に固定する（Squash だと `git branch -d` が止まることがあるため）
- git の流れ（push -u、マージ後の pull、branch -d、pull 前に branch -d したときの警告）は手元の bare リポジトリで確かめた。GitHub の画面の操作（ボタン名など）は実際の GitHub では未検証

## 12. 決定事項：解答例・予想・確認の問いを入れ、後半の章は手引きを減らす

2026-12-25 に決定。勉強会は1回1時間ほどで、教材の大半は1人で進めるため、1人で学べる形に寄せた。教材設計の研究と定評のある指針を調べ、今の教材に足りないものを入れた。

- **解答例**：独学用の教材は、対面なら講師が補う指示まで教材に入れておく必要がある（鈴木克明『教材設計マニュアル』の考え方）。The Carpentries の教材も練習ごとに折りたたみの解答を付けている。全ミニ練習に解答例を付け、結果を確かめる練習には実際の出力を載せた
- **予想してから実行**：結果を予想させずに見せるだけでは学習効果がほとんどない（Brown & Wilson「Ten quick tips for teaching programming」2018）。わざと壊す練習5つを「実行する前に予想を書き出す」形にし、第3章の冒頭に「Enter を押す前に予想する」を入れた
- **確認の問い**：「分かりましたか？」と聞くだけでは理解の確認にならない（The Carpentries）。The Odin Project の形にならい、章末に問いを並べ、答えられなければ説明の場所に飛べるようにした
- **手引きを減らす**：初心者に必要な手引きは、慣れた学習者にはかえって邪魔になる（expertise reversal effect）。第6〜8章で、前の章と同じ形のコード（Pull Request の手順、email のテスト、ログイン画面、一覧の削除ボタン、destroy? のテスト）を「自分で書いてみる」にした。最後までたどり着けることを優先し、答えはいつでも開ける
- 解答例のコードと出力は、検証用の sample_app を第1章から第8章まで教材どおりに作り直して確かめた。その過程で、第7章ミニ練習2の「失敗の表示から Name can't be blank を読み取る」が誤り（失敗の表示は User.count が増えなかったことだけ）と分かったので直した
- 練習で足したコードが後の章の書き換えで消える箇所（第6章ミニ練習4の before_save、第7章ミニ練習3の after_sign_in_path_for）は、解答例に「残すこと」と書いた。残せば第8章まで全テストが通ることを確かめた
- まだやっていないこと：実際の初学者に試してもらう形成的評価（1対1評価 → 小集団評価）。調べた中では最も効果が大きいとされるが、人を集める必要があるため未着手

## 13. 制作メモ

- 1ファイル完結の HTML。CSS と JS もインライン
- サイドバーで章を切り替えるシングルページ構成
- 配色は紺（#0f2744）× オフホワイト（#f8fafc）の技術ドキュメント調
- 日本語の教材なので、本文もコメントもすべて日本語
- ファイルが大きくなるため、章ごとに分割して書き、最後に結合する方法を推奨

## 14. 参考リンク

### 下敷きにする Rails チュートリアル（第4版 / Rails 5.1）

トップ：https://railstutorial.jp/

章ごとのURL。本カリキュラムの章番号とは対応がずれているので注意。

- 第1章 ゼロからデプロイまで：https://railstutorial.jp/chapters/beginning?version=5.1
- 第2章 Toy アプリケーション：https://railstutorial.jp/chapters/toy_app?version=5.1
- 第3章 ほぼ静的なページの作成：https://railstutorial.jp/chapters/static_pages?version=5.1
- 第4章 Rails 風味の Ruby：https://railstutorial.jp/chapters/rails_flavored_ruby?version=5.1
- 第5章 レイアウトを作成する：https://railstutorial.jp/chapters/filling_in_the_layout?version=5.1
- 第6章 ユーザーのモデルを作成する：https://railstutorial.jp/chapters/modeling_users?version=5.1
- 第7章 ユーザー登録：https://railstutorial.jp/chapters/sign_up?version=5.1
- 第8章 基本的なログイン機構：https://railstutorial.jp/chapters/basic_login?version=5.1
- 第9章 発展的なログイン機構：https://railstutorial.jp/chapters/advanced_login?version=5.1
- 第10章 ユーザーの更新・表示・削除：https://railstutorial.jp/chapters/updating_and_deleting_users?version=5.1
- 第11章 アカウントの有効化：https://railstutorial.jp/chapters/account_activation?version=5.1
- 第12章 パスワードの再設定：https://railstutorial.jp/chapters/password_reset?version=5.1
- 第13章 ユーザーのマイクロポスト：https://railstutorial.jp/chapters/user_microposts?version=5.1
- 第14章 ユーザーをフォローする：https://railstutorial.jp/chapters/following_users?version=5.1

### 本カリキュラムの章と原典の対応

| 本カリキュラム | 原典 |
| --- | --- |
| 第1章 環境構築と GitHub | 第1章（ただし Docker 化・手順組み替え） |
| 第2章 scaffold で全体像 | 第2章 |
| 第3章 Rails 風味の Ruby | 第4章 |
| 第4章 静的ページとテスト（HTML 入門） | 第3章（HTML のタグの基礎を前段に追加） |
| 第5章 見た目とレイアウト | 第5章（CSS の基礎を前段に追加） |
| 第6章 User モデル | 第6章 |
| 第7章 認証（Devise）と E2E | 第7章＋第8章＋第9章を統合、手実装をやめて Devise に |
| 第8章 認可とユーザー管理 | 第10章（10.1 のユーザー編集でフォームと 422 を扱う） |

原典 第11〜14章（メール認証・パスワード再設定・マイクロポスト・フォロー）は本カリキュラムのスコープ外。

### レビューで共有された参考記事

- FactoryBot の基本的な使い方（Qiita）：https://qiita.com/ishikawa_slj/items/95249f07039eb51db313

### 採用技術の公式ドキュメント・リポジトリ

- Ruby on Rails ガイド（日本語）：https://railsguides.jp/
- Rails Guides（英語）：https://guides.rubyonrails.org/
- Hotwire：https://hotwired.dev/
- Tailwind CSS：https://tailwindcss.com/
- Devise：https://github.com/heartcombo/devise
- Pundit：https://github.com/varvet/pundit
- RSpec Rails：https://github.com/rspec/rspec-rails
- FactoryBot：https://github.com/thoughtbot/factory_bot
- Capybara：https://github.com/teamcapybara/capybara
- kaminari：https://github.com/kaminari/kaminari

### SDD / OpenAPI を将来 API 章で扱う場合の参考

- rswag（RSpec から OpenAPI を生成する方式）：https://github.com/rswag/rswag
- committee-rails（YAML を手で書き、実装との乖離をテストする方式）：https://github.com/willnet/committee-rails

本カリキュラムは「YAML を手で書いて仕様の正とする」考え方なので、将来 API 章を作る場合は committee-rails 方式が思想的に近い。

## 15. 関連ファイル

同じディレクトリに置いてある前提。

- `HANDOFF.md`（このファイル）：制作方針と各章の内容
- `REVIEW_FEEDBACK.md`：初版へのレビュー指摘を章ごとに整理したもの
- `REVIEW_FEEDBACK_raw.txt`：レビュー指摘の原文（Slack からの貼り付けそのまま）

制作中に迷ったら `REVIEW_FEEDBACK.md` に戻って、指摘が潰せているか確認すること。
