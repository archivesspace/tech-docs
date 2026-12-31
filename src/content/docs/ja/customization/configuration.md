---
title: 設定
description: config/config.rb ファイルで使用できる設定オプションの一覧。設定名、値、セットアップの提案を含む。
---

ArchivesSpace の主要な設定は config/config.rb ファイルで行います。既定では、このファイルには既定値が含まれており、コメントアウトされた行（ファイル内の "#" が示す行）で示されています。既定値を変更する行を追加して ArchivesSpace を再起動すると、設定を調整できます。新しい設定行をコメントアウトせず（つまり "#" で始めないように）、設定が有効になるようにしてください。

## よく変更される設定

### データベース設定

#### :db_url

データベース名と認証情報を設定します。既定では組み込みデータベースを使用するよう指定されています。
組み込みデータベースではなく MySQL データベースを使用することを推奨します。
詳細は [MySQL の使用](../provisioning/mysql) を参照してください。

MySQL 認証情報を指定する例:

`AppConfig[:db_url] = "jdbc:mysql://127.0.0.1:3306/aspace?useUnicode=true&characterEncoding=UTF-8&user=as&password=as123"`

#### :db_max_connections

アプリケーションが使用するデータベース接続の最大数を設定します。
既定値はインデクサーのスレッド数から算出されます。

`AppConfig[:db_max_connections] = proc { 20 + (AppConfig[:indexer_thread_count] * 2) }`

### ArchivesSpace コンポーネントの URL

ArchivesSpace バックエンドのポートを設定します。バックエンドは既定でポート 8089 をリッスンします。

`AppConfig[:backend_url] = "http://localhost:8089"`

ArchivesSpace スタッフインターフェイス（frontend）のポートを設定します。スタッフインターフェイスは既定でポート 8080 をリッスンします。

`AppConfig[:frontend_url] = "http://localhost:8080"`

ArchivesSpace パブリックインターフェイスのポートを設定します。パブリックインターフェイスは既定でポート 8081 をリッスンします。

`AppConfig[:public_url] = "http://localhost:8081"`

ArchivesSpace OAI サーバーのポートを設定します。OAI サーバーは既定でポート 8082 をリッスンします。

`AppConfig[:oai_url] = "http://localhost:8082"`

ArchivesSpace Solr インデックスのポートを設定します。Solr サーバーは既定でポート 8090 をリッスンします。

`AppConfig[:solr_url] = "http://localhost:8090"`

ArchivesSpace インデクサーのポートを設定します。インデクサーは既定でポート 8091 をリッスンします。

`AppConfig[:indexer_url] = "http://localhost:8091"`

ArchivesSpace API ドキュメントのポートを設定します。API ドキュメントは既定でポート 8888 をリッスンします。

`AppConfig[:docs_url] = "http://localhost:8888"`

### ArchivesSpace コンポーネントの有効化

次の設定を true または false に設定して、特定のコンポーネントを有効または無効にします（既定値は true）:

```ruby
AppConfig[:enable_backend] = true
AppConfig[:enable_frontend] = true
AppConfig[:enable_public] = true
AppConfig[:enable_solr] = true
AppConfig[:enable_indexer] = true
AppConfig[:enable_docs] = true
AppConfig[:enable_oai] = true
```

### アプリケーションのログ

既定では、archivesspace コマンドの実行中にすべてのログが画面に出力されます。デーモン／サービスとして実行する場合は、ログは `logs/archivesspace.out` のファイルに出力されます。コンポーネントごとに、ログ値を archivesspace が書き込み可能なファイルパスに変更することで、ログ出力先を変更できます。

各コンポーネントのログレベルも設定できます。有効な値は次のとおりです:

- `debug` (everything)
- `info`
- `warn`
- `error`
- `fatal` (severe only)

#### `AppConfig[:frontend_log]`

フロントエンド（スタッフインターフェイス）のログ出力先ファイル。ログ出力を archivesspace.out に送るには "default" に設定します。

#### `#AppConfig[:frontend_log_level]`

フロントエンドのログレベル。

#### `AppConfig[:backend_log]`

バックエンドのログ出力先ファイル。ログ出力を archivesspace.out に送るには "default" に設定します。

#### `#AppConfig[:backend_log_level]`

バックエンドのログレベル。

#### `AppConfig[:pui_log]`

パブリック UI のログ出力先ファイル。ログ出力を archivesspace.out に送るには "default" に設定します。

#### `#AppConfig[:pui_log_level]`

パブリック UI のログレベル。

#### `AppConfig[:indexer_log]`

インデクサーのログ出力先ファイル。ログ出力を archivesspace.out に送るには "default" に設定します。

#### `#AppConfig[:indexer_log_level]`

インデクサーのログレベル。

### データベースのログ

#### `AppConfig[:db_debug_log]`

すべての SQL 文を記録するには true に設定します。
パフォーマンスに影響するので注意してください。

`AppConfig[:db_debug_log] = false`

#### `AppConfig[:mysql_binlog]`

MySQL のバイナリログを有効にしている場合は true に設定します。

`AppConfig[:mysql_binlog] = false`

### Solr のバックアップ

#### `AppConfig[:solr_backup_schedule]`

Solr のバックアップスケジュールを設定します。既定では、Solr バックアップは深夜 0 時に実行されます。スケジュール構文については https://crontab.guru/ を参照してください。

`AppConfig[:solr_backup_schedule] = "0 * * * *"`

#### `AppConfig[:solr_backup_number_to_keep]`

保持する Solr バックアップ数（既定値 = 1）

`AppConfig[:solr_backup_number_to_keep] = 1`

#### `AppConfig[:solr_backup_directory]`

Solr バックアップを保存するディレクトリ。

`AppConfig[:solr_backup_directory] = proc { File.join(AppConfig[:data_directory], "solr_backups") }`

### Solr の既定パラメータ

#### `AppConfig[:solr_params]`

Solr の既定パラメータを追加します。

簡単な例: 検索で AND を使用します:

`AppConfig[:solr_params] = { "q.op" => "AND" }`

より複雑な例: タイトル内のクエリ文字列の関連性を高めるブーストクエリ値（bq）を設定し、クエリ語が互いに近接している場合にタイトルの関連性を高めるフレーズフィールドパラメータ（pf）を設定し、pf パラメータのフレーズスロップ（ps）パラメータで近接の程度を指定します:

```ruby
AppConfig[:solr_params] = {
  "bq" => proc { "title:\"#{@query_string}\"*" },
  "pf" => 'title^10',
  "ps" => 0,
}
```

### 言語

#### `AppConfig[:locale]`

アプリケーションの言語を設定します（利用可能なロケールコードの一覧は https://github.com/archivesspace/archivesspace/tree/master/common/locales の .yml ファイルを参照）。既定値は英語（:en）です:

`AppConfig[:locale] = :en`

### プラグインの登録

#### `AppConfig[:plugins]`

読み込むプラグイン。指定した順序で読み込まれます。

`AppConfig[:plugins] = ['local',  'lcnaf']`

### スレッド数

#### `AppConfig[:job_thread_count]`

バックグラウンドジョブを実行するために利用できる同時実行スレッド数。
長時間実行されるジョブがキューをブロックする問題への対処として導入されました。
大きな数に設定したくなる衝動に抗ってください。

`AppConfig[:job_thread_count] = 2`

### OAI 設定オプション

#### `AppConfig[:oai_ead_options]`

`AppConfig[:oai_ead_options] = { :include_daos => true, :use_numbered_c_tags => true, :include_uris => false }`

**注: バージョン 2.5.2 時点で、次のパラメータ（`oai_repository_name`、`oai_record_prefix`、`oai_admin_email`、`oai_sets`）は非推奨になりました。これらはスタッフユーザーインターフェイスで設定する必要があります。設定するには、スタッフユーザーインターフェイスの「システム」メニューを選択し、「OAI-PMH 設定の管理」を選択します。これらの設定は、ページ上部の「一般設定」セクションにあります。これらの設定はバージョン 2.6.0 で設定ファイルから削除されました。**

#### `AppConfig[:oai_repository_name]`

`AppConfig[:oai_repository_name] = 'ArchivesSpace OAI Provider'`

#### `AppConfig[:oai_record_prefix]`

`AppConfig[:oai_record_prefix] = 'oai:archivesspace'`

#### `AppConfig[:oai_admin_email]`

`AppConfig[:oai_admin_email] = 'admin@example.com'`

#### `AppConfig[:oai_sets]`

記述レベルに基づくセットに加えて、次のようにリポジトリコードおよび／またはスポンサーに基づく OAI セットを定義できます:

```ruby
AppConfig[:oai_sets] = {
  'repository_set' => {
    :repo_codes => ['hello626'],
    :description => "A set of one or more repositories",
  },

  'sponsor_set' => {
    :sponsors => ['The_Sponsor'],
    :description => "A set of one or more sponsors",
  },
}
```

## その他のあまり変更されない設定

### 既定の管理者パスワード

#### `AppConfig[:default_admin_password]`

既定の管理者パスワードを設定します。既定のパスワードは "admin" です。

`#AppConfig[:default_admin_password] = "admin"`

### データディレクトリ

#### `AppConfig[:data_directory]`

標準スクリプト（archivesspace.sh、archivesspace.bat）または Windows サービスとして ArchivesSpace を実行する場合、:data_directory の値は ArchivesSpace 配布版の "data" ディレクトリに自動設定されます。ArchivesSpace のデータファイルを別の場所に保存する特別な理由がない限り、この値を変更する必要はありません。

`AppConfig[:data_directory] = File.join(Dir.home, "ArchivesSpace")`

#### `AppConfig[:backup_directory]`

組み込みデモデータベース（MySQL ではなく Apache Derby）を使用する場合の自動バックアップの保存先ディレクトリ。既定では `data` ディレクトリ内の `demo_db_backups` です。

`AppConfig[:backup_directory] = proc { File.join(AppConfig[:data_directory], "demo_db_backups") }`

### Solr の既定値

#### `AppConfig[:solr_indexing_frequency_seconds]`

SUI インデクサーと PUI インデクサーの各実行間隔（秒）。インデクサーは、設定された秒数ごとにインデックス作成サイクルを実行します。

`AppConfig[:solr_indexing_frequency_seconds] = 30`

#### `AppConfig[:solr_facet_limit]`

Solr が特定フィールドの応答に含める個別ファセット語の最大数。

`AppConfig[:solr_facet_limit] = 100`

#### `AppConfig[:default_page_size]`

バックエンド API のページ分割されたすべての応答で各ページに含めるレコード数。
`AppConfig[:default_page_size] = 10`

#### `AppConfig[:max_page_size]`

バックエンド API へのリクエストではカスタム page_size パラメータを定義できます。これは許可される最大ページサイズです。
`AppConfig[:max_page_size] = 250`

### Cookie プレフィックス

#### `AppConfig[:cookie_prefix]`

アプリケーションが使用する Cookie に追加されるプレフィックス。
同じホスト名で複数の ArchivesSpace インスタンス（つまり異なるポートの複数インスタンス）を実行する場合に変更します。
既定値は "archivesspace" です。

`AppConfig[:cookie_prefix] = "archivesspace"`

### SUI インデクサーの設定

各インデクサーワーカースレッドが処理して Solr に送信するレコードバッチのサイズ。
定期インデクサーは複数スレッドで実行でき、複数の CPU コアを活用できます。これら 2 つのオプションを設定することで、使用する CPU コア数とインデックス作成プロセスが消費するメモリ量を制御できます（コア数やスレッドあたりのレコード数が多いほどメモリ使用量も増えます）。

#### `AppConfig[:indexer_records_per_thread]`

各インデクサーワーカースレッドが処理して Solr に送信するレコードバッチのサイズ。スレッドあたりのレコード数が多いほど、インデクサープロセスのメモリ使用量が増えます。
`AppConfig[:indexer_records_per_thread] = 25`

#### `AppConfig[:indexer_thread_count]`

SUI インデクサーで使用するワーカースレッド数。ワーカースレッドが多いほど、使用する CPU コア数も増えます。
`AppConfig[:indexer_thread_count] = 4`

#### `AppConfig[:indexer_solr_timeout_seconds]`

インデクサーは更新されたレコードを Solr インデックスに送信するため Solr にリクエストを送っています。これは、インデクサーが Solr のリクエスト応答を待機する最大秒数です。

`AppConfig[:indexer_solr_timeout_seconds] = 300`

### PUI インデクサーの設定

#### `AppConfig[:pui_indexer_enabled]`

false の場合、pui インデクサーは起動しません。PUI を使用しない場合は false に設定します。
`AppConfig[:pui_indexer_enabled] = true`

#### `AppConfig[:pui_indexing_frequency_seconds]`

PUI インデクサーの各実行間隔（秒）。インデクサーは、設定された秒数ごとにインデックス作成サイクルを実行します。
`AppConfig[:pui_indexing_frequency_seconds] = 30`

#### `AppConfig[:pui_indexer_records_per_thread]`

各インデクサーワーカースレッドが処理して Solr に送信するレコードバッチのサイズ。
PUI インデクサーは複数スレッドで実行でき、複数の CPU コアを活用できます。これら 2 つのオプションを設定することで、使用する CPU コア数とインデックス作成プロセスが消費するメモリ量を制御できます（コア数やスレッドあたりのレコード数が多いほどメモリ使用量も増えます）。

`AppConfig[:pui_indexer_records_per_thread] = 25`

#### `AppConfig[:pui_indexer_thread_count]`

PUI インデクサーで使用するワーカースレッド数。ワーカースレッドが多いほど、使用する CPU コア数も増えます。
`AppConfig[:pui_indexer_thread_count] = 1`

### インデックス状態

#### `AppConfig[:index_state_class]`

インデクサーは状態（どのレコードがインデックス済みか）を保存する場所が必要です。
ローカルの `data` ディレクトリに状態を保存するには 'IndexState'（既定値）に設定します。
状態を Amazon Cloud の AWS S3 バケットに保存するには 'IndexStateS3'（任意）に設定します。

`AppConfig[:index_state_class] = 'IndexState'`

#### `AppConfig[:index_state_s3]` - インデクサー状態に S3 ストレージを使用する場合のみ関連

インデクサー状態のストレージとして Amazon S3 を使用する場合（任意）は、S3 へのアクセスを設定する必要があります。

注: S3 は読み取り／更新リクエストに課金され、pui インデクサーは状態ファイルに継続的に書き込むため、`pui_indexing_frequency_seconds` と `solr_indexing_frequency_seconds` を増やすことを検討してください。

##### 環境変数を使用した S3 アクセスの設定（既定）

既定では、S3 設定は次のシェル環境変数から取得されます:

- `AWS_REGION`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_ASPACE_BUCKET`

バケットに保存する状態ファイルのプレフィックスとして `:cookie_prefix` 設定を使用します。複数の archivesspace インスタンスのインデクサー状態を同じバケットに保存する場合に便利です。

##### `config.rb` ファイルの AppConfig 変数を使用した S3 アクセスの設定

```ruby
AppConfig[:index_state_s3] = {
  region: "us-east-1",
  aws_access_key_id: "ASIAXXXXEXAMPLEID",
  aws_secret_access_key: "xXxxXXxxXX/XXXXXX/XXXXXXXEXAMPLEKEY",
  bucket: ENV.fetch("my-as-test-bucket"),
  prefix: proc { "#{AppConfig[:cookie_prefix]}_" },
}
```

上記の `:cookie_prefix` AppConfig 変数を使用するコードの代わりに `prefix: "some random string"` を使用できます。

### その他のデータベースオプション

#### `AppConfig[:allow_other_unmapped]`

動的列挙（制御値）フィールドに特殊な列挙値 `other_unmapped` を割り当てられるようにします。`true` に設定すると、`other_unmapped` はすべての列挙（制御値）フィールドで有効な値として扱われます。`other_unmapped` はすべての制御値リストで使用可能な値として追加されます。
この機能は、マッピングされていない列挙値や不明な列挙値を処理するためのものです。ソースデータに制御値リストでまだ定義されていない値が含まれるデータ移行や、制御値リストでまだ定義されていない値を使用する外部データのインポートで使用できます。

`AppConfig[:allow_other_unmapped] = false`

#### `AppConfig[:db_url_redacted]`

データベース URL（データベースのユーザー名とパスワードを含む）がログに表示される方法です。既定ではユーザー名とパスワードが `REDACTED` に置き換えられるため、次のようになります:
`"user=john&password=secret123"`
は次のようになります
`"user=[REDACTED]&password=[REDACTED]"`

`AppConfig[:db_url_redacted] = proc { AppConfig[:db_url].gsub(/(user|password)=(.*?)(&|$)/, '\1=[REDACTED]\3') }`

#### `AppConfig[:demo_db_backup_schedule]`

組み込みデモデータベース（MySQL ではなく Apache Derby）を使用する場合の自動バックアップスケジュール（cron 形式）。既定では毎日午前 4 時です。

`AppConfig[:demo_db_backup_schedule] = "0 4 * * *"`

#### `AppConfig[:demo_db_backup_number_to_keep] = 7`

組み込みデモデータベースを使用する場合に保持するバックアップ数

`AppConfig[:demo_db_backup_number_to_keep] = 7`

#### `AppConfig[:allow_unsupported_database]`

MySQL または Apache Derby ベースの組み込みデモデータベース以外のデータベースを使用することを強く希望する場合は true に設定します（推奨されません）。

`AppConfig[:allow_unsupported_database] = false`

#### `AppConfig[:allow_non_utf8_mysql_database]`

MySQL テーブルの文字エンコーディングが UTF8 に設定されているかの標準検証を省略するには true に設定します（推奨されません）。

`AppConfig[:allow_non_utf8_mysql_database] = false`

### プロキシ URL

別のドメインやポート、https、プレフィックスなどを介してユーザー向けアプリケーションを提供している場合は、これらの URL を設定に記録することを推奨します。

#### `AppConfig[:frontend_proxy_url] = proc { AppConfig[:frontend_url] }`

フロントエンド（スタッフインターフェイス）のプロキシ URL

`AppConfig[:frontend_proxy_url] = proc { AppConfig[:frontend_url] }`

#### `AppConfig[:public_proxy_url]`

パブリックインターフェイスのプロキシ URL

`AppConfig[:public_proxy_url] = proc { AppConfig[:public_url] }`

#### `AppConfig[:oai_proxy_url]`

OAI サービスのプロキシ URL（公開している場合は OAI セクションを参照）

`AppConfig[:oai_proxy_url] = 'http://your-public-oai-url.example.com'`

#### `AppConfig[:frontend_proxy_prefix]`

動作を理解している場合を除き、この設定を上書きしないでください

`AppConfig[:frontend_proxy_prefix] = proc { "#{URI(AppConfig[:frontend_proxy_url]).path}/".gsub(%r{/+$}, "/") }`

#### `AppConfig[:public_proxy_prefix]`

動作を理解している場合を除き、この設定を上書きしないでください

`AppConfig[:public_proxy_prefix] = proc { "#{URI(AppConfig[:public_proxy_url]).path}/".gsub(%r{/+$}, "/") }`

### コンポーネントアプリケーションの有効化

これらを false に設定すると、関連するアプリケーションが起動しなくなります。
移行中にメモリ関連の問題が発生しているユーザーには、フロントエンドとパブリック UI および／またはインデクサーを一時的に無効にすると役立つ場合があります。

#### `AppConfig[:enable_backend]`

`AppConfig[:enable_backend] = true`

#### `AppConfig[:enable_frontend]`

`AppConfig[:enable_frontend] = true`

#### `AppConfig[:enable_public]`

`AppConfig[:enable_public] = true`

#### `AppConfig[:enable_solr]`

`AppConfig[:enable_solr] = true`

#### `AppConfig[:enable_indexer]`

`AppConfig[:enable_indexer] = true`

#### `AppConfig[:enable_docs]`

`AppConfig[:enable_docs] = true`

#### `AppConfig[:enable_oai]`

`AppConfig[:enable_oai] = true`

### Jetty のシャットダウン

一部のユースケースでは、Jetty の ShutdownHandler を使用して Jetty サービスをシャットダウンできる必要があります。これは、特定の URI に対する POST リクエストでサーバーのシャットダウンを通知できる機能です。この URI パスのプレフィックスはパス設定の競合可能性を減らすため `/xkcd` に設定されています。したがって完全なパスは次のとおりです:

`/xkcd/shutdown?token={randomly generated password}`

ランチャーはこの用途のパスワードを作成し、データディレクトリに保存します。既定では有効になっていません。

#### `AppConfig[:use_jetty_shutdown_handler]`

`AppConfig[:use_jetty_shutdown_handler] = false`

#### `AppConfig[:jetty_shutdown_path]`

`AppConfig[:jetty_shutdown_path] = "/xkcd"`

### 複数のバックエンドインスタンスの管理

ロードバランサーの背後でバックエンドの複数インスタンスを実行している場合は、各バックエンドインスタンスの URL をここに列挙します。これは各実行中インスタンスに直接接続する必要があるリアルタイムインデックス作成で使用されます。

既定ではロードバランサーを使用していないものとして、通常のバックエンド URL に接続します。

#### `AppConfig[:backend_instance_urls]`

`AppConfig[:backend_instance_urls] = proc { [AppConfig[:backend_url]] }`

### テーマ

テーマのカスタマイズについては https://docs.archivesspace.org/customization/theming/ を参照してください。

#### `AppConfig[:frontend_theme]`

スタッフ UI で使用するテーマ名

`AppConfig[:frontend_theme] = "default"`

#### `AppConfig[:public_theme]`

パブリック UI で使用するテーマ名

`AppConfig[:public_theme] = "default"`

### セッション有効期限

#### `AppConfig[:session_expire_after_seconds]`

期限切れ可能とマークされたセッションは、指定した秒数の非アクティブ状態後にタイムアウトします

`AppConfig[:session_expire_after_seconds] = 3600`

#### `AppConfig[:session_nonexpirable_force_expire_after_seconds]`

期限切れ不可とマークされたセッションも最終的には期限切れになりますが、より長い期間後です。

`AppConfig[:session_nonexpirable_force_expire_after_seconds] = 604800`

### システムユーザー名

バックエンド API にアクセスするため、インデクサー、PUI、スタッフ UI が使用する非表示のシステムユーザー（スタッフ UI のユーザー管理には表示されません）が自動作成されます。

#### `AppConfig[:search_username]`

インデクサーがバックエンド API にアクセスするために使用する非表示システムユーザーのユーザー名
`AppConfig[:search_username] = "search_indexer"`

#### `AppConfig[:public_username]`

PUI がバックエンド API にアクセスするために使用する非表示システムユーザーのユーザー名

`AppConfig[:public_username] = "public_anonymous"`

#### `AppConfig[:staff_username]`

スタッフ UI がバックエンド API にアクセスするために使用する非表示システムユーザーのユーザー名

`AppConfig[:staff_username] = "staff_system"`

### 認証ソース

ArchivesSpace には独自のユーザー管理機能がありますが、1つ以上の [LDAP ディレクトリ](../customization/ldap) に対して認証するよう設定することもできます。OAuth 認証は [aspace-oauth プラグイン](https://github.com/lyrasis/aspace-oauth) を使用できます。

`AppConfig[:authentication_sources] = []`

### その他のバックログとスナップショット設定

#### `AppConfig[:realtime_index_backlog_ms]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:realtime_index_backlog_ms] = 60000`

### 通知設定

内部通知メカニズムを使用して、バックエンド API へのリクエストを最小限に抑えながら、ユーザー設定、列挙（制御値リスト）値、リポジトリ情報などを UI 内で最新に保ちます。

#### `AppConfig[:notifications_backlog_ms]`

このミリ秒数より古い通知は期限切れとみなされ、以後通知されません。

`AppConfig[:notifications_backlog_ms] = 60000`

#### `AppConfig[:notifications_poll_frequency_ms]`

通知をアナウンスする間隔。

`AppConfig[:notifications_poll_frequency_ms] = 1000`

#### `AppConfig[:max_usernames_per_source]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:max_usernames_per_source] = 50`

#### `AppConfig[:demodb_snapshot_flag]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:demodb_snapshot_flag] = proc { File.join(AppConfig[:data_directory], "create_demodb_snapshot.txt") }`

### レポート設定

#### `AppConfig[:report_page_layout]`

CSS3 @page ディレクティブの size プロパティで有効な値を使用します:
http://www.w3.org/TR/css3-page/#page-size-prop

`AppConfig[:report_page_layout] = "letter"`

#### `AppConfig[:report_pdf_font_paths]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:report_pdf_font_paths] = proc { ["#{AppConfig[:backend_url]}/reports/static/fonts/dejavu/DejaVuSans.ttf"] }`

#### `AppConfig[:report_pdf_font_family]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:report_pdf_font_family] = "\"DejaVu Sans\", sans-serif"`

### プラグインディレクトリ

#### `AppConfig[:plugins_directory]`

既定では、プラグインディレクトリは ASpace Home 内にあります。
これを上書きする場合は、絶対パスで更新します。

`AppConfig[:plugins_directory] = "plugins"`

### フィードバック

#### `AppConfig[:feedback_url]`

フィードバックリンクの送信先 URL。
値を空にするとフッターから削除できます。

`AppConfig[:feedback_url] = "http://archivesspace.org/contact"`

### ユーザー登録

#### `AppConfig[:allow_user_registration]`

未認証ユーザーによるアカウント作成を許可します

`AppConfig[:allow_user_registration] = true`

### ヘルプ設定

#### `AppConfig[:help_enabled]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:help_enabled] = true`

#### `AppConfig[:help_url]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:help_url] = "https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/overview"``

#### `AppConfig[:help_topic_base_url]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:help_topic_base_url] = "https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/"``

### 共有ストレージ

#### `AppConfig[:shared_storage]`

`AppConfig[:shared_storage] = proc { File.join(AppConfig[:data_directory], "shared") }`

### バックグラウンドジョブ

#### `AppConfig[:job_file_path]`

以前は :import_job_path と呼ばれていました

> TODO - 詳細なドキュメントが必要

`AppConfig[:job_file_path] = proc { AppConfig.has_key?(:import_job_path) ? AppConfig[:import_job_path] : File.join(AppConfig[:shared_storage], "job_files") }`

#### `AppConfig[:job_poll_seconds]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:job_poll_seconds] = proc { AppConfig.has_key?(:import_poll_seconds) ? AppConfig[:import_poll_seconds] : 5 }`

#### `AppConfig[:job_timeout_seconds]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:job_timeout_seconds] = proc { AppConfig.has_key?(:import_timeout_seconds) ? AppConfig[:import_timeout_seconds] : 300 }`

#### `AppConfig[:jobs_cancelable]`

既定では、MySQL で実行している場合にのみジョブのキャンセルを許可します（ロールバックできるため）

`AppConfig[:jobs_cancelable] = proc { (AppConfig[:db_url] != AppConfig.demo_db_url).to_s }`

### ロケーション

#### `AppConfig[:max_location_range]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:max_location_range] = 1000`

### スキーマ情報チェック

#### `AppConfig[:ignore_schema_info_check]`

ASpace バックエンドは、データベースの schema_info バージョンがこの ASPACE バージョンに対して正しく設定されていない場合、起動しません。これはアプリケーション開始前にすべての移行が実行され完了していることを確認するためです。このチェックはここで上書きできます。自己責任で実行してください。

`AppConfig[:ignore_schema_info_check] = false`

### デモデータ

#### `AppConfig[:demo_data_url]`

テスト、教育などに使用できるデモデータを指す URL。使用するには OS 環境変数 ASPACE_DEMO = true を設定します。

`AppConfig[:demo_data_url] = "https://s3-us-west-2.amazonaws.com/archivesspacedemo/latest-demo-data.zip"`

### 外部 ID

#### `AppConfig[:show_external_ids]`

フロントエンドで外部 ID を公開します

`AppConfig[:show_external_ids] = false`

### Jetty リクエスト／レスポンスバッファ

Jetty が受け付けるリクエスト／レスポンスヘッダーの許可サイズを設定します（それより大きいと 403 エラーになります）。このサイズを増やす場合は、Nginx／Apache を使用しているならそちらも設定する必要があります。

#### `AppConfig[:jetty_response_buffer_size_bytes]`

`AppConfig[:jetty_response_buffer_size_bytes] = 64 * 1024`

#### `AppConfig[:jetty_request_buffer_size_bytes]`

`AppConfig[:jetty_request_buffer_size_bytes] = 64 * 1024`

### コンテナ管理設定フィールド

#### `AppConfig[:container_management_barcode_length]`

グローバルおよびリポジトリレベルのバーコード検証（長さのみを検証）を定義します。
値がないバーコード、または :min と :max の間の値を持つバーコードは保存時に検証を通過します。
グローバル制約は :system_default で設定し、リポジトリレベルの制約には repo_code 値を使用します。
:system_default は可能な場合に常にその値を継承することに注意してください。

`AppConfig[:container_management_barcode_length] = {:system_default => {:min => 5, :max => 10}, 'repo' => {:min => 9, :max => 12}, 'other_repo' => {:min => 9, :max => 9} }`

#### `AppConfig[:container_management_extent_calculator]`

数量計算ツールの動作をグローバルに定義します。
:report_volume (true/false) を使用して、空間を立方単位または線形単位で報告するかを定義します。
:unit (:feet, :inches, :meters, :centimeters) を使用して、計算ツールが数量を報告する単位を定義します。
:decimal_places を使用して、計算ツールが返す小数点以下桁数を定義します。

例:

`AppConfig[:container_management_extent_calculator] = { :report_volume => true, :unit => :feet, :decimal_places => 3 }`

### パブリックインターフェイスでのレコード継承

#### `AppConfig[:record_inheritance]`

レコード自体に値がない場合に祖先から継承するレコードタイプのフィールドを定義します。
これは common/record_inheritance.rb で使用され、新しいパブリック UI アプリケーションをサポートするために開発されました。
注: record_inheritance 設定を変更した場合は、変更を有効にするために pui レコードの再インデックスが必要です。これを行うには indexer_pui_state からファイルを削除します。

```ruby
AppConfig[:record_inheritance] = {
  :archival_object => {
    :inherited_fields => [
      {
        :property => 'title',
        :inherit_directly => true
      },
      {
        :property => 'component_id',
        :inherit_directly => false
      },
      {
        :property => 'language',
        :inherit_directly => true
      },
      {
        :property => 'dates',
        :inherit_directly => true
      },
      {
        :property => 'extents',
        :inherit_directly => false
      },
      {
        :property => 'linked_agents',
        :inherit_if => proc {|json| json.select {|j| j['role'] == 'creator'} },
        :inherit_directly => false
      },
      {
        :property => 'notes',
        :inherit_if => proc {|json| json.select {|j| j['type'] == 'accessrestrict'} },
        :inherit_directly => true
      },
      {
        :property => 'notes',
        :inherit_if => proc {|json| json.select {|j| j['type'] == 'scopecontent'} },
        :inherit_directly => false
      },
      {
        :property => 'notes',
        :inherit_if => proc {|json| json.select {|j| j['type'] == 'langmaterial'} },
        :inherit_directly => false
      },
    ]
  }
}
```

複合識別子を有効にすると、マージされたレコードの `\_composite_identifier` プロパティに追加されます。

ここに示す `:include_level` と `:identifier_delimiter` の値は既定値です。

`:include_level` が true の場合、記述レベルの値（例: Series）が `\_composite_identifier` に含められます。

`:identifier_delimiter` はリソースの4部構成識別子を結合する際に使用します。

```ruby
AppConfig[:record_inheritance][:archival_object][:composite_identifiers] = {
  :include_level => false,
  :identifier_delimiter => ' '
}
```

継承する要素を追加設定するには、設定で次のパターンを使用します。

```ruby
AppConfig[:record_inheritance][:archival_object][:inherited_fields] <<
  {
    :property => 'linked_agents',
    :inherit_if => proc {|json| json.select {|j| j['role'] == 'subject'} },
    :inherit_directly => true
  }
```

…または、次のパターンを使用して多数の新しい要素を一度に追加できます。

```ruby
AppConfig[:record_inheritance][:archival_object][:inherited_fields].concat(
  [
    {
      :property => 'subjects',
      :inherit_if => proc {|json|
        json.select {|j|
          ! j['_resolved']['terms'].select { |t| t['term_type'] == 'topical'}.empty? }
        },
      :inherit_directly => true
    },
    {
      :property => 'external_documents',
      :inherit_directly => false
    },
    {
      :property => 'rights_statements',
      :inherit_directly => false
    },
    {
      :property => 'instances',
      :inherit_directly => false
    },
  ])
```

既定ルールを変更する場合は、既定の record_inheritance 設定全体をコメント解除して変更する方法が最も安全です。
たとえば、scopecontent 注記が file または item レコードに継承されないようにするには、上記の record_inheritance 既定設定全体をコメント解除し、次のように scopecontent ルールに skip_if 節を追加します:

```ruby
  {
    :property => 'notes',
    :skip_if => proc {|json| ['file', 'item'].include?(json['level']) },
    :inherit_if => proc {|json| json.select {|j| j['type'] == 'scopecontent'} },
    :inherit_directly => false
  },
```

### PUI 設定

#### `AppConfig[:pui_search_results_page_size]`

`AppConfig[:pui_search_results_page_size] = 10`

#### `AppConfig[:pui_branding_img]`

`AppConfig[:pui_branding_img] = 'archivesspace.small.png'`

#### `AppConfig[:pui_block_referrer]`

`AppConfig[:pui_block_referrer] = true # patron privacy; blocks full 'referer' when going outside the domain`

#### `AppConfig[:pui_max_concurrent_pdfs]`

同時に（バックグラウンドで）生成する PDF の数。

PDF の生成は大規模コレクションではメモリを多く消費することがあるため、既定値は比較的低く設定されています。

`AppConfig[:pui_max_concurrent_pdfs] = 2`

#### `AppConfig[:pui_pdf_timeout]`

タイムアウトを防ぐには nil またはゼロに設定できます

`AppConfig[:pui_pdf_timeout] = 600`

#### `AppConfig[:pui_hide]`

`AppConfig[:pui_hide] = {}`

次の設定は、メインの水平メニューに表示する「タブ」を決定します:

```ruby
AppConfig[:pui_hide][:repositories] = false
AppConfig[:pui_hide][:resources] = false
AppConfig[:pui_hide][:digital_objects] = false
AppConfig[:pui_hide][:accessions] = false
AppConfig[:pui_hide][:subjects] = false
AppConfig[:pui_hide][:agents] = false
AppConfig[:pui_hide][:classifications] = false
AppConfig[:pui_hide][:search_tab] = false
```

次の設定は、リポジトリページに各種「バッジ」を表示するかをグローバルに決定します。
リポジトリレベルで上書きできます（例:
`AppConfig[:repos][{repo_code}][:hide][:counts] = true`

```ruby
AppConfig[:pui_hide][:resource_badge] = false
AppConfig[:pui_hide][:record_badge] = true # hide by default
AppConfig[:pui_hide][:digital_object_badge] = false
AppConfig[:pui_hide][:accession_badge] = false
AppConfig[:pui_hide][:subject_badge] = false
AppConfig[:pui_hide][:agent_badge] = false
AppConfig[:pui_hide][:classification_badge] = false
AppConfig[:pui_hide][:counts] = false
```

次の設定は、リソース／コレクションページで「コンテナ目録」ナビゲーションタブ／ピルを非表示にするかをグローバルに決定します。

```
AppConfig[:pui_hide][:container_inventory] = false
```

#### `AppConfig[:pui_requests_permitted_for_types]`

リクエストボタンを表示するタイミングを決定します

`AppConfig[:pui_requests_permitted_for_types] = [:resource, :archival_object, :accession, :digital_object, :digital_object_component]`

#### `AppConfig[:pui_requests_permitted_for_containers_only]`

最上位コンテナがない場合に無効にする場合は 'true' に設定します

`AppConfig[:pui_requests_permitted_for_containers_only] = false`

#### `AppConfig[:pui_repos]`

リポジトリ固有の例。{repo_code} をリポジトリコード（例: 'foo'）に置き換えます。小文字であることに注意してください。

`AppConfig[:pui_repos] = {}`

例:

特定リポジトリについて、特定のレコードタイプのみリクエストを有効にします（この設定はリポジトリの AppConfig[:pui_requests_permitted_for_types] を上書きします）。

```ruby
AppConfig[:pui_repos]['foo'][:requests_permitted_for_types] = [:resource, :archival_object, :accession, :digital_object, :digital_object_component]
```

特定リポジトリでリクエストを無効にします

```ruby
AppConfig[:pui_repos]['foo'][:requests_permitted_for_containers_only] = true
```

リポジトリのリクエスト送信先メールアドレスを設定します:

```ruby
AppConfig[:pui_repos]['foo'][:request_email] = {email address}
```

> TODO - ここには詳細なドキュメントが必要

```ruby
AppConfig[:pui_repos]['foo'][:hide] = {}
AppConfig[:pui_repos]['foo'][:hide][:counts] = true
```

#### `AppConfig[:pui_display_deaccessions]`

> TODO - 詳細なドキュメントが必要

`AppConfig[:pui_display_deaccessions] = true`

#### `AppConfig[:pui_page_actions_cite]`

PUI のリソース／アーカイバルオブジェクトページの 'cite' アクションを有効／無効にします

`AppConfig[:pui_page_actions_cite] = true`

#### `AppConfig[:pui_page_actions_bookmark]`

PUI のリソース／アーカイバルオブジェクトページの 'bookmark' アクションを有効／無効にします

`AppConfig[:pui_page_actions_bookmark] = true`

#### `AppConfig[:pui_page_actions_request]`

PUI のリソース／アーカイバルオブジェクトページの 'request' アクションを有効／無効にします

`AppConfig[:pui_page_actions_request] = true`

#### `AppConfig[:pui_page_actions_print]`

PUI のリソース／アーカイバルオブジェクトページの 'print' アクションを有効／無効にします

`AppConfig[:pui_page_actions_print] = true`

#### `AppConfig[:pui_enable_staff_link]`

ユーザーが認証されている場合、指定レコードからスタッフインターフェイスへのリンクを追加します

`AppConfig[:pui_enable_staff_link] = true`

#### `AppConfig[:pui_staff_link_mode]`

既定では、スタッフリンクはレコードをスタッフインターフェイスの編集モードで開きます。
読み取り専用モードで開くには 'readonly' に変更します。

`AppConfig[:pui_staff_link_mode] = 'edit'`

#### `AppConfig[:pui_page_custom_actions]`

設定によるページアクションを追加します

`AppConfig[:pui_page_custom_actions] = []`

JavaScript アクションの例:

```ruby
AppConfig[:pui_page_custom_actions] << {
  'record_type' => ['resource', 'archival_object'], # the jsonmodel type to show for
  'label' => 'actions.do_something', # the I18n path for the action button
  'icon' => 'fa-paw', # the font-awesome icon CSS class
  'onclick_javascript' => 'alert("do something grand");',
}
```

ハイパーリンクアクションの例:

```ruby
AppConfig[:pui_page_custom_actions] << {
  'record_type' => ['resource', 'archival_object'], # the jsonmodel type to show for
  'label' => 'actions.do_something', # the I18n path for the action button
  'icon' => 'fa-paw', # the font-awesome icon CSS class
  'url_proc' => proc {|record| 'http://example.com/aspace?uri='+record.uri},
}
```

Form-POST アクションの例:

```ruby
AppConfig[:pui_page_custom_actions] << {
  'record_type' => ['resource', 'archival_object'], # the jsonmodel type to show for
  'label' => 'actions.do_something', # the I18n path for the action button
  'icon' => 'fa-paw', # the font-awesome icon CSS class
  # 'post_params_proc' returns a hash of params which populates a form with hidden inputs ('name' => 'value')
  'post_params_proc' => proc {|record| {'uri' => record.uri, 'display_string' => record.display_string} },
  # 'url_proc' returns the URL for the form to POST to
  'url_proc' => proc {|record| 'http://example.com/aspace?uri='+record.uri},
  # 'form_id' as string to be used as the form's ID
  'form_id' => 'my_grand_action',
}
```

ERB アクションの例:

```ruby
AppConfig[:pui_page_custom_actions] << {
  'record_type' => ['resource', 'archival_object'],
  # the jsonmodel type to show for
  # 'erb_partial' returns the path to an erb template from which the action will be rendered
  'erb_partial' => 'shared/my_special_action',
}
```

#### `AppConfig[:pui_email_enabled]`

PUI メール設定（無効時はメールを記録）

`AppConfig[:pui_email_enabled] = false`

#### `AppConfig[:pui_email_override]`

リポジトリメールの上書き設定については、上記の AppConfig[:pui_repos][{repo_code}][:request_email] を参照してください。
テスト用の 'pui_email_override' は、送信するすべてのメールの宛先アドレスになります。

`AppConfig[:pui_email_override] = 'testing@example.com'`

#### `AppConfig[:pui_request_email_fallback_to_address]`

独自のメールアドレスを定義していないリポジトリ用の 'to' メールアドレス

`AppConfig[:pui_request_email_fallback_to_address] = 'testing@example.com'`

#### `AppConfig[:pui_request_email_fallback_from_address]`

独自のメールアドレスを定義していないリポジトリ用の 'from' メールアドレス

`AppConfig[:pui_request_email_fallback_from_address] = 'testing@example.com'`

#### `AppConfig[:pui_request_use_repo_email]`

リクエストにリポジトリレコードのメールアドレスを使用します（設定のメールアドレスを上書き）

`AppConfig[:pui_request_use_repo_email] = false`

#### `AppConfig[:pui_email_delivery_method]`

`AppConfig[:pui_email_delivery_method] = :sendmail`

#### `AppConfig[:pui_email_sendmail_settings]`

```ruby
AppConfig[:pui_email_sendmail_settings] = {
  location: '/usr/sbin/sendmail',
  arguments: '-i'
}
```

#### `AppConfig[:pui_email_smtp_settings]`

`AppConfig[:pui_email_delivery_method]` が `:smtp` に設定されている場合に適用します。

SMTP 設定の例:

```ruby
AppConfig[:pui_email_smtp_settings] = {
  address: 'smtp.gmail.com',
  port: 587,
  domain: 'gmail.com',
  user_name: '<username>',
  password: '<password>',
  authentication: 'plain',
  enable_starttls_auto: true,
}
```

#### `AppConfig[:pui_email_perform_deliveries]`

`AppConfig[:pui_email_perform_deliveries] = true`

#### `AppConfig[:pui_email_raise_delivery_errors]`

`AppConfig[:pui_email_raise_delivery_errors] = true`

#### `AppConfig[:pui_readmore_max_characters]`

注記に 'Read More' リンクを表示する前に切り捨てる文字数

`AppConfig[:pui_readmore_max_characters] = 450`

#### `AppConfig[:pui_expand_all]`

レコードページ下部の追加情報ブロックを既定ですべて展開するか。`true` はすべて展開、`false` はすべて折りたたみます。

`AppConfig[:pui_expand_all] = false`

#### `AppConfig[:max_search_columns]`

検索または閲覧時に表示する最大列数を指定します

`AppConfig[:max_search_columns] = 7`

#### `AppConfig[:iiif_viewer]`

AppConfig[:iiif_viewer] は、IIIF マニフェストとフラグ付けされたデジタルオブジェクトファイルバージョンを埋め込むために使用するビューアーを選択します。設定可能な値は次のとおりです:

- `universal_viewer` - バンドルされた Universal Viewer を提供します（https://universalviewer.io）。
- `mirador` - バンドルされた Mirador を提供します（https://projectmirador.org）。
- `none` - 埋め込みビューアーを完全に無効にします。
- URL `String` - 外部ホストのビューアーを埋め込みます。マニフェスト URI が URL に追加されるため、マニフェスト URI を配置する位置で終了します。例: 'https://viewer.example.com/?manifest='。
- `Proc` - 単純な追加では対応できないビューアー URL 用。Proc はマニフェスト URI を受け取り、完全な URL を返します。

バンドルされたビューアーはどちらも ArchivesSpace 自体から提供されます。例:

- `AppConfig[:iiif_viewer] = 'universal_viewer'`
- `AppConfig[:iiif_viewer] = 'mirador'`
- `AppConfig[:iiif_viewer] = 'none'`
- `AppConfig[:iiif_viewer] = 'https://viewer.example.com/?manifest='`
- `AppConfig[:iiif_viewer] = proc { |manifest_uri| "https://viewer.example.com/?m=#{CGI::escape(manifest_uri)}&other_param=value" }`

リポジトリごとに選択するには、repo_code をキーとし、:default フォールバックを持つ `Hash` を使用します。各値には上記のいずれの形式も指定できます。例:

```
AppConfig[:iiif_viewer] = {
   :default => 'universal_viewer',
   'myrepo' => 'mirador',
   'otherrepo' => 'https://viewer.example.com/?manifest=',
 }
```

外部ホストのビューアーの多くは、マニフェスト URI を次の 2 つの形式のいずれかで受け付けます:

1. IIIF Content State API の `iiif-content` クエリパラメータ。Mirador と Clover（https://github.com/samvera/clover-iiif）の両方が読み取ります: 'https://mirador.example.com/embed/?iiif-content='

2. ハッシュフラグメントパラメータ。Universal Viewer が読み取ります。バンドル版ではなく外部ホストの UV を指定する場合に使用します: 'https://uv.example.com/uv.html#?manifest='

上記のホスト例はプレースホルダーです。独自ホストを使用するか、バンドルされたビューアーを使用してください。外部ホストのビューアーは ArchivesSpace と同じスキームで提供する必要があります（https に対して https）。https ページに埋め込まれた http ビューアーはブラウザーによってブロックされます。バンドルされたビューアーではこの問題を回避できます。

埋め込み IIIF ビューアーを表示するために必要なデジタルオブジェクトファイルバージョンのメタデータ設定については、ArchivesSpace Help Center を参照してください。
