# Rails チュートリアル 第4版（Rails 5.1）章構成メモ

本カリキュラムが下敷きにしている原典の節構成と、各節で扱っている内容・コマンド・演習の要点。

- 原典：https://railstutorial.jp/ （`?version=5.1` のアーカイブ版。更新は止まっている）
- 2026-12-08 に各章の本文を最後まで読んで作成した
- **本文の転載はしていない。** 章を書くときはこのメモで当たりを付けたうえで、原典ページを直接読んで参照すること（`CLAUDE.md` の「原典の参照」を参照）

## 本カリキュラムとの対応

| 本カリキュラム | 原典 | 主な差分 |
| --- | --- | --- |
| 第1章 環境構築と GitHub | 第1章 | Cloud9 / `gem install rails` → Docker、Bitbucket → GitHub、Heroku デプロイは任意 |
| 第2章 scaffold で全体像 | 第2章 | 別アプリ（toy_app）は作らず、sample_app のお試しブランチで User / Micropost を scaffold し、章末でロールバックしてブランチごと捨てる。先に仕様 YAML を書く。関連付け（2.3）も扱う |
| 第3章 Rails 風味の Ruby | 第4章 | ほぼ同じ。4.3.4（stylesheet_link_tag）は Tailwind 構成に合わせて題材を差し替え |
| 第4章 静的ページとテスト（HTML 入門） | 第3章 | minitest → RSpec + FactoryBot。Red/Green/Refactor は「検算」として軽く。Guard 等の高度なセットアップは不要 |
| 第5章 見た目とレイアウト | 第5章 | Bootstrap / Sass / アセットパイプライン → Tailwind。HTML / CSS / ERB 基礎を前段に追加 |
| 第6章 User モデル | 第6章 | 6.3（has_secure_password）は扱わない。パスワードは新7章で Devise と一緒に扱う（HANDOFF.md §8） |
| 第7章 認証（Devise）と E2E | 第7章 + 第8章 + 第9章 | 登録もログインも手実装 → Devise。原典7章の Strong Parameters・flash は Devise の登録画面に name を足す場面で扱う。統合テスト → Capybara。原典の仕組み（session / cookies / remember トークン）は図解の題材として使う。Gravatar・7.5 本番デプロイはスコープ外 |
| 第8章 認可とユーザー管理 | 第10章 | 原典7章の form_for とエラー表示は、ここのユーザー編集（原典10.1）で form_with と Turbo の 422 に置き換えて扱う。before_action の手書き認可 → Pundit、will_paginate → kaminari、Faker の seed は流用可 |
| （スコープ外） | 第11〜14章 | アカウント有効化・パスワード再設定・マイクロポスト・フォロー |

---

## 第1章 ゼロからデプロイまで

https://railstutorial.jp/chapters/beginning?version=5.1

- **1.1 はじめに**：Rails の概要と、本書で作る SNS 題材の全体像
  - 1.1.1 前提知識：Ruby・コマンドライン・Git・テスト・セキュリティ・デプロイなど学ぶ領域の整理、補助教材の紹介
  - 1.1.2 この本における取り決め：プロンプト表記、パス、コードのハイライトと省略記号、テストの RED / GREEN 表記
- **1.2 さっそく動かす**：ローカル環境構築の難しさを避けるため、クラウド IDE（AWS Cloud9）を採用する理由
  - 1.2.1 開発環境：Cloud9 の利用手順（AWS アカウント、Ubuntu Server）、インデントを2スペースに設定
  - 1.2.2 Rails をインストールする：`gem install rails -v 5.1.6`、ドキュメント生成の省略設定
- **1.3 最初のアプリケーション**：`rails new hello_app`、生成されるディレクトリ（app / config / public など）の役割を表で整理
  - 1.3.1 Bundler：Gemfile のバージョン指定（`>=` と `~>` の違い）、`bundle install`、バージョンを固定する理由
  - 1.3.2 `rails server`：開発サーバーを起動し localhost:3000 で確認
  - 1.3.3 MVC：リクエストがコントローラ → モデル → ビューを経てレスポンスになる流れ（概念図）
  - 1.3.4 Hello, world!：コントローラに `hello` アクションを追加し、`routes.rb` で root に割り当て。演習は文字列やアクションの変更
- **1.4 Git によるバージョン管理**：バージョン管理の重要性とワークフローの全体像
  - 1.4.1 インストールとセットアップ：`git config`、`git init`、`git add`、`git commit`、`git log`
  - 1.4.2 Git のメリット：誤って消したディレクトリを `git checkout` で復元する体験
  - 1.4.3 Bitbucket：SSH 公開鍵の登録、非公開リポジトリ作成、`git remote add`、`git push`。GitHub との違い
  - 1.4.4 ブランチ、編集、コミット、マージ：トピックブランチ作成 → README 編集 → コミットメッセージの書き方 → マージ → ブランチ削除 → push
- **1.5 デプロイする**：早めに本番公開して問題を早期発見する意義
  - 1.5.1 Heroku のセットアップ：本番用に pg gem、`bundle install --without production`、`heroku create`
  - 1.5.2 Heroku にデプロイする (1)：`git push heroku master`
  - 1.5.3 Heroku にデプロイする (2)：公開 URL で表示確認
  - 1.5.4 Heroku コマンド：`heroku rename`、サブドメイン、ログ確認
- **1.6 最後に**：次章（toy アプリ）への導入
  - 1.6.1 本章のまとめ：Rails の概要、rails コマンド、Git、Heroku デプロイ

## 第2章 Toy アプリケーション

https://railstutorial.jp/chapters/toy_app?version=5.1

scaffold で素早くアプリを作り、Rails の構造と REST を概観する章。

- **2.1 アプリケーションの計画**：Rails 5.1.6 でアプリ作成、Gemfile 編集、Git 管理、hello world のデプロイ
  - 2.1.1 ユーザーのモデル設計（id / name / email）
  - 2.1.2 マイクロポストのモデル設計（id / content / user_id）
- **2.2 Users リソース**：`rails generate scaffold User name:string email:string` → `rails db:migrate`
  - 2.2.1 ユーザーページを探検する：一覧・作成・表示・編集・削除をブラウザで操作し、URL とページの対応表を確認
  - 2.2.2 MVC の挙動：`/users` へのリクエストが routes → `index` アクション → `User.all` → ERB ビュー → ブラウザと流れる様子を図解。REST の HTTP メソッドとアクションの対応表。演習は `/users/1/edit` の処理を図にする
  - 2.2.3 Users リソースの欠点：データ検証・認証・テスト・デザインがなく、生成コードも理解しにくい
- **2.3 Microposts リソース**：`rails generate scaffold Micropost` で同じ RESTful 構造を作り、コントローラの骨格が Users とほぼ同じことを確認
  - 2.3.1 マイクロポストを探検する：マイグレーション、ルーティング、フォームから投稿・一覧表示
  - 2.3.2 マイクロポストをマイクロにする：`validates :content, length: { maximum: 140 }` とエラーメッセージ表示
  - 2.3.3 ユーザーはたくさんマイクロポストを持っている：`has_many` / `belongs_to`、コンソールで `first_user.microposts`、presence バリデーション追加
  - 2.3.4 継承の階層：モデルは `ApplicationRecord` → `ActiveRecord::Base`、コントローラは `ApplicationController` → `ActionController::Base`
  - 2.3.5 アプリケーションをデプロイする：コミット → Heroku に push → `heroku run rails db:migrate`
- **2.4 最後に**：Toy アプリの長所と弱点の振り返り
  - 2.4.1 本章のまとめ：scaffold、MVC、REST、バリデーション、関連付け、Rails コンソール

## 第3章 ほぼ静的なページの作成

https://railstutorial.jp/chapters/static_pages?version=5.1

- **3.1 セットアップ**：`sample_app` 作成、Gemfile・bundle・Git 初期化、README 更新、hello world デプロイ
- **3.2 静的ページ**
  - 3.2.1 静的なページの生成：`rails generate controller StaticPages home help`、アクション・ビュー・ルートの関係、`rails destroy` での取り消し。演習は Foo コントローラの作成と削除
  - 3.2.2 静的なページの調整：ビューの HTML を書き換える（Rails を知らなくても HTML は編集できる）
- **3.3 テストから始める**：自動テストの意義、TDD との付き合い方、テストの種類（コントローラ / モデル / 統合）の使い分けの目安
  - 3.3.1 最初のテスト：生成されたコントローラテストを `rails test` で実行し GREEN を確認
  - 3.3.2 Red：About ページのテストを先に書いて失敗させる
  - 3.3.3 Green：エラーメッセージを手がかりにルート → アクション → ビューの順に追加して通す
  - 3.3.4 Refactor：コードの腐敗とこまめなリファクタリング。テストがあれば安心して改善できる
- **3.4 少しだけ動的なページ**：ページごとに `<title>` を変える（SEO にも関わる）
  - 3.4.1 タイトルをテストする（Red）：`assert_select` でタイトルを検証。HTML の基本構造（doctype / head / body）
  - 3.4.2 タイトルを追加する（Green）：各ビューに完全な HTML とタイトルを書く。演習は `setup` でテストの重複削減
  - 3.4.3 レイアウトと埋め込み Ruby（Refactor）：`provide` / `yield`、ERB の `<% %>` と `<%= %>`、レイアウトファイルで重複排除。演習は Contact ページ追加
  - 3.4.4 ルーティングの設定：root を Home に。root のテストを書き、コメントアウトで効果を確かめる
- **3.5 最後に**
  - 3.5.1 本章のまとめ：コントローラ生成、ルーティング、ERB、Red / Green / Refactor、レイアウトによる重複解消
- **3.6 高度なセットアップ**（任意）
  - 3.6.1 minitest reporters：テスト結果を色付きで表示
  - 3.6.2 Guard によるテストの自動化：`Guardfile`、ファイル変更で関連テストを自動実行、Spring の `.gitignore`、`ps` / `kill`

## 第4章 Rails 風味の Ruby

https://railstutorial.jp/chapters/rails_flavored_ruby?version=5.1

- **4.1 動機**：前章のレイアウトを題材に Ruby を学ぶ理由
  - 4.1.1 組み込みヘルパー：`stylesheet_link_tag`、カッコ省略、シンボル、ハッシュ
  - 4.1.2 カスタムヘルパー：`full_title` ヘルパーを作り、テストを先に更新して Red → Green
- **4.2 文字列とメソッド**：Rails コンソール（irb）を学習ツールとして使う。`.irbrc` の設定
  - 4.2.1 コメント：`#` によるコメント
  - 4.2.2 文字列：リテラル、`+` による結合、式展開、`puts` / `print`、シングル / ダブルクォートの差、エスケープ。演習は変数と式展開で住所文字列を作るなど
  - 4.2.3 オブジェクトとメッセージ受け渡し：すべてがオブジェクト、メソッド呼び出し、真偽値、論理演算子、`nil`。`nil` と `false` だけが偽、`!!` で真偽値化、後置 `if` / `unless`、メソッドチェーン
  - 4.2.4 メソッドの定義：`def`、デフォルト引数、暗黙の戻り値と `return`、引数名は呼び出し側に影響しない。演習は回文判定メソッド
  - 4.2.5 title ヘルパー、再び：`full_title` を1行ずつ読み解く。ヘルパーモジュールがどのビューからも使える理由
- **4.3 他のデータ構造**
  - 4.3.1 配列と範囲演算子：`split` / `join`、添字アクセス、破壊的メソッド（`!` 付き）、`push` / `<<`、範囲オブジェクト
  - 4.3.2 ブロック：`each` / `map` / `times` に渡すブロック、`do..end` と `{}` の使い分け、`&:メソッド名`。演習は `yeller`、`string_shuffle` など
  - 4.3.3 ハッシュとシンボル：キーと値、シンボル、新しいハッシュ記法、ネストしたハッシュ（params の予告）、ハッシュの `each`、`inspect` / `p`
  - 4.3.4 CSS、再び：`stylesheet_link_tag` の呼び出しを、カッコ省略・末尾ハッシュの `{}` 省略・改行の観点で読み解く
- **4.4 Ruby におけるクラス**：クラスとインスタンス、クラスメソッドとインスタンスメソッド
  - 4.4.1 コンストラクタ：リテラルと `new`、`Hash.new` のデフォルト値
  - 4.4.2 クラス継承：`superclass` で継承階層をたどり `BasicObject` まで。`Word < String` を作る
  - 4.4.3 組み込みクラスの変更：`String` にメソッドを追加する方法と注意点。Rails の `blank?`
  - 4.4.4 コントローラクラス：`StaticPagesController` の継承階層をコンソールで確認
  - 4.4.5 ユーザークラス：`example_user.rb` で `User` クラスを一から作る。`attr_accessor`、`initialize`、マスアサインメント。演習は `full_name` など
- **4.5 最後に**：作業ファイルの削除、コミット・マージ・push・デプロイ
  - 4.5.1 本章のまとめ

## 第5章 レイアウトを作成する

https://railstutorial.jp/chapters/filling_in_the_layout?version=5.1

- **5.1 構造を追加する**：モックアップ提示、作業ブランチ作成
  - 5.1.1 ナビゲーション：`application.html.erb` に header / nav / ul を追加。`link_to`、`image_tag`。演習は画像表示
  - 5.1.2 Bootstrap とカスタム CSS：bootstrap-sass、`custom.scss` でクラス（`.`）と id（`#`）を使い全体・タイポグラフィ・ロゴを装飾、レスポンシブ。演習はコメントアウトで表示の変化を確かめる
  - 5.1.3 パーシャル：`render` で `_shim` / `_header` / `_footer` を読み込みレイアウトを整理
- **5.2 Sass とアセットパイプライン**
  - 5.2.1 アセットパイプライン：`app/assets` の構成、マニフェスト（`require_tree`）、拡張子による前処理、本番での結合と最小化
  - 5.2.2 素晴らしい構文を備えたスタイルシート：Sass のネスト（`&:hover`）と変数（`$gray-light`）。演習は footer の CSS を SCSS に変換
- **5.3 レイアウトのリンク**：`'#'` の仮リンクを `link_to` + 名前付きルートに置き換える方針
  - 5.3.1 Contact ページ：テスト（Red）→ ルート → アクション → ビュー → Green
  - 5.3.2 Rails のルート URL：`get` で静的ページのルートを定義、`root_path` と `root_url` の違い、`as:` で名前変更
  - 5.3.3 名前付きルート：ヘッダー・フッターのリンクを名前付きルートに差し替え
  - 5.3.4 リンクのテスト：`rails generate integration_test`、`assert_select` でリンクの存在と数を検証。演習は `full_title` の単体テスト
- **5.4 ユーザー登録: 最初のステップ**
  - 5.4.1 Users コントローラ：`rails generate controller Users new`
  - 5.4.2 ユーザー登録用 URL：`/signup` を `users#new` に割り当て、`signup_path` でボタンとテストを更新
- **5.5 最後に**：コミット・マージ・push、テスト、デプロイ
  - 5.5.1 本章のまとめ：レイアウト、パーシャル、Bootstrap、Sass / アセットパイプライン、名前付きルート、統合テスト

## 第6章 ユーザーのモデルを作成する

https://railstutorial.jp/chapters/modeling_users?version=5.1

第6〜12章で登録からパスワード再設定までを作る流れの最初。

- **6.1 User モデル**：モデル・Active Record・DB の役割、name / email を持つユーザーの設計
  - 6.1.1 データベースの移行：`rails generate model User name:string email:string`、`rails db:migrate`、演習で `db:rollback`
  - 6.1.2 model ファイル：`app/models/user.rb` が `ApplicationRecord` を継承して Active Record の機能を得る
  - 6.1.3 ユーザーオブジェクトを作成する：`rails console --sandbox`、`User.new`、`valid?`、`save`、`User.create`、`destroy`
  - 6.1.4 ユーザーオブジェクトを検索する：`find`（存在しない ID は例外）、`find_by`、`first`、`all`
  - 6.1.5 ユーザーオブジェクトを更新する：代入 → `save`、`update_attributes` で一括更新、`reload`、`update_attribute`（検証を省略）
- **6.2 ユーザーを検証する**：バリデーションの概要。`test/models/user_test.rb`、`rails test:models`
  - 6.2.1 有効性を検証する：`valid?` のテスト、`setup` で共通オブジェクト
  - 6.2.2 存在性を検証する：`validates :name, presence: true`、`errors.full_messages`
  - 6.2.3 長さを検証する：`length: { maximum: }`、`"a" * 51` で長い文字列
  - 6.2.4 フォーマットを検証する：`%w[]`、`each` で複数パターンをテスト、メールの正規表現と各部分の意味、Rubular での試し方
  - 6.2.5 一意性を検証する：`uniqueness: { case_sensitive: false }`、`add_index ... unique: true` で DB 側でも保証、`before_save` で小文字化
- **6.3 セキュアなパスワードを追加する**：ハッシュ化して保存する考え方と認証の流れ。bcrypt gem、`password_digest` カラム
  - 6.3.1 ハッシュ化されたパスワード：`has_secure_password` の条件と提供機能（仮想属性 `password` / `password_confirmation`、`authenticate`）。`rails generate migration add_password_digest_to_users`
  - 6.3.2 ユーザーがセキュアなパスワードを持っている：モデルに `has_secure_password`、テストに password を渡す
  - 6.3.3 パスワードの最小文字数：存在性と最小6文字、多重代入
  - 6.3.4 ユーザーの作成と認証：コンソールでユーザーを作り、`authenticate` で正誤判定
- **6.4 最後に**：コミット・マージ・push、Heroku でマイグレーション
  - 6.4.1 本章のまとめ：マイグレーション、Active Record、バリデーション、正規表現、インデックス、`has_secure_password`

## 第7章 ユーザー登録

https://railstutorial.jp/chapters/sign_up?version=5.1

- **7.1 ユーザーを表示する**
  - 7.1.1 デバッグと Rails 環境：開発環境だけ `debug` を表示、`params`、development / test / production、`rails console` / `rails server` での環境指定
  - 7.1.2 Users リソース：`resources :users`、`show` アクションとビュー、`params[:id]` で取得
  - 7.1.3 debugger メソッド：byebug の `debugger` で実行中の変数を調べる
  - 7.1.4 Gravatar 画像とサイドバー：`gravatar_for` ヘルパー、aside によるサイドバー。演習はオプション引数とキーワード引数
- **7.2 ユーザー登録フォーム**
  - 7.2.1 `form_for` を使用する：`new` で `@user` を用意し Active Record オブジェクトからフォームを組み立てる
  - 7.2.2 フォーム HTML：生成される HTML の `name` 属性、HTTP メソッド、CSRF トークン
- **7.3 ユーザー登録失敗**
  - 7.3.1 正しいフォーム：`create` で保存を試み、失敗時は `new` を再描画。`params` の中身確認。演習で `admin` パラメータが届くことを確かめる
  - 7.3.2 Strong Parameters：マスアサインメント脆弱性、`params.require(:user).permit(...)`、private の `user_params`
  - 7.3.3 エラーメッセージ：`errors.full_messages` / `count` / `any?`、エラー表示パーシャル、`pluralize`
  - 7.3.4 失敗時のテスト：`assert_no_difference`、`post`、`assert_template`
- **7.4 ユーザー登録成功**
  - 7.4.1 登録フォームの完成：保存成功で `redirect_to @user`（`user_url` との対応）
  - 7.4.2 flash：リダイレクト後に一度だけ表示するメッセージ、種類に応じた CSS クラス
  - 7.4.3 実際のユーザー登録：`rails db:migrate:reset` で初期化し実際に登録、コンソールで確認
  - 7.4.4 成功時のテスト：`assert_difference`、`follow_redirect!`。演習で flash のテスト、わざと壊してテストが落ちるか
- **7.5 プロのデプロイ**
  - 7.5.1 本番環境での SSL：`config.force_ssl`
  - 7.5.2 本番環境用の Web サーバー：WEBrick → Puma、`config/puma.rb`、`Procfile`
  - 7.5.3 本番環境へのデプロイ：テスト → コミット → push → マイグレーション、HTTPS で確認
- **7.6 最後に**
  - 7.6.1 本章のまとめ：debug、3つの環境、RESTful リソース、`form_for`、flash、統合テスト、SSL と Puma

## 第8章 基本的なログイン機構

https://railstutorial.jp/chapters/basic_login?version=5.1

認証（ログインの仕組み）と、それを使う認可モデル（第10章）の導入。

- **8.1 セッション**：HTTP のステートレス性と、それを補うセッション。cookies を保存先とする RESTful な Sessions リソース
  - 8.1.1 Sessions コントローラ：`rails generate controller Sessions new`、login / logout の名前付きルート、`rails routes`（演習でパイプと grep）
  - 8.1.2 ログインフォーム：`form_for(:session, url: login_path)`、送信データが `params[:session]` に入る
  - 8.1.3 ユーザーの検索と認証：メールで検索 → `authenticate`。`user && user.authenticate(...)` の真偽値の組み合わせ表、`!!`
  - 8.1.4 フラッシュメッセージを表示する：ログイン失敗時の `flash`。`render` だと次のリクエストまで残る不具合
  - 8.1.5 フラッシュのテスト：統合テストで不具合を再現 → `flash.now` で修正
- **8.2 ログイン**：一時セッションでログイン。SessionsHelper を `ApplicationController` に include
  - 8.2.1 `log_in` メソッド：`session[:user_id]` に保存（ブラウザを閉じると失効、内容は暗号化）
  - 8.2.2 現在のユーザー：`current_user` を `find_by` で安全に取得、`||=` によるメモ化
  - 8.2.3 レイアウトリンクを変更する：`logged_in?` でヘッダーのリンクを切り替え、ドロップダウンと JS の読み込み
  - 8.2.4 レイアウトの変更をテストする：fixture でテスト用ユーザー、`assert_select` と `count: 0`
  - 8.2.5 ユーザー登録時にログイン：`create` に `log_in` を追加、テスト用 `is_logged_in?`
- **8.3 ログアウト**：`destroy` と `log_out` でセッションからユーザー ID を削除、ログイン〜ログアウトの統合テスト
- **8.4 最後に**：マージとデプロイ
  - 8.4.1 本章のまとめ：セッション、`flash.now`、統合テスト

## 第9章 発展的なログイン機構

https://railstutorial.jp/chapters/advanced_login?version=5.1

- **9.1 Remember me 機能**：ブラウザを閉じてもログインを保つ仕組みの全体像
  - 9.1.1 記憶トークンと暗号化：`remember_digest` カラム、`SecureRandom.urlsafe_base64`、`remember` メソッド。演習でクラスメソッドの書き方（`self.` と `class << self`）を比較
  - 9.1.2 ログイン状態の保持：`cookies.permanent`、署名付き cookie で user_id を保護、`authenticated?` で照合して永続セッションからログイン
  - 9.1.3 ユーザーを忘れる：`user.forget` で記憶ダイジェストを nil、`forget` ヘルパーで cookies 削除
  - 9.1.4 2つの目立たないバグ：複数タブでの二重ログアウト、別ブラウザの残存 cookie による例外。テストを先に書いて修正
- **9.2 ［Remember me］チェックボックス**：フォームにチェックボックス、`params` の値で remember / forget を分岐、三項演算子
- **9.3 ［Remember me］のテスト**：`log_in_as` ヘルパー
  - 9.3.1 ボックスをテストする：cookie の有無を確認するテスト、`assigns`
  - 9.3.2 ［Remember me］をテストする：例外を仕込んで未テストの分岐を見つけ、`current_user` の永続セッション分岐をヘルパーテストで検証
- **9.4 最後に**：マージとデプロイ、メンテナンスモード
  - 9.4.1 本章のまとめ：永続セッション、cookies、ログイン状態の判定、三項演算子

## 第10章 ユーザーの更新・表示・削除

https://railstutorial.jp/chapters/updating_and_deleting_users?version=5.1

- **10.1 ユーザーを更新する**
  - 10.1.1 編集フォーム：`edit` アクションとビュー。演習でフォームをパーシャルに共通化
  - 10.1.2 編集の失敗：`update` で無効な入力時にエラー表示と再描画
  - 10.1.3 編集失敗時のテスト：統合テストで `patch`
  - 10.1.4 TDD で編集を成功させる：受け入れテストを先に書く。`allow_nil: true` でパスワード空欄を許容、`@user.reload` で検証
- **10.2 認可**：認証（誰か）と認可（何ができるか）の違い、編集・更新アクションの穴
  - 10.2.1 ユーザーにログインを要求する：`before_action :logged_in_user, only: [...]`、`log_in_as` でテスト、フィルターをコメントアウトしてテストが検知するか確認
  - 10.2.2 正しいユーザーを要求する：`correct_user` フィルターで他人の編集をリダイレクト、`current_user?(user)`
  - 10.2.3 フレンドリーフォワーディング：`store_location` で GET の URL を session に保存し、ログイン後 `redirect_back_or` で戻す
- **10.3 すべてのユーザーを表示する**：`index` をログイン必須に
  - 10.3.1 ユーザーの一覧ページ：`User.all` を `each` で表示
  - 10.3.2 サンプルのユーザー：Faker gem、`db/seeds.rb`、`rails db:migrate:reset`、`rails db:seed`、`create!`
  - 10.3.3 ページネーション：will_paginate、`User.paginate(page: params[:page])`
  - 10.3.4 ユーザー一覧のテスト：ERB 入り fixture で大量ユーザー、ページネーションのリンクを検証
  - 10.3.5 パーシャルのリファクタリング：`render @users` と `_user.html.erb`
- **10.4 ユーザーを削除する**：管理者だけが削除できる。不正な DELETE リクエストも防ぐ
  - 10.4.1 管理ユーザー：`admin` 属性（boolean、デフォルト false）、`admin?`。Strong Parameters で `admin` を許可しないことで権限昇格を防ぐ。演習で Web 経由で変更できないことをテスト
  - 10.4.2 `destroy` アクション：`method: :delete` のリンクを管理者だけに表示、`admin_user` フィルター
  - 10.4.3 ユーザー削除のテスト：fixture の管理者、`assert_difference` / `assert_no_difference`、管理者と一般ユーザーで可否を分けてテスト
- **10.5 最後に**：本番デプロイ（`heroku pg:reset`、`heroku run rails db:seed`）、マージ
  - 10.5.1 本章のまとめ：編集、認可、フレンドリーフォワーディング、一覧、ページネーション、管理者による削除
