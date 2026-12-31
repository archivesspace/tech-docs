---
title: プラグイン
description: コアコードを変更せずにアプリケーションの動作、インターフェイス、ブランディング、検索機能をカスタマイズするための、ArchivesSpace のプラグインの開発、構造、有効化、設定方法の概要。
---

プラグインは、アプリケーションの動作の大部分を変更できるように設計された強力な機能です。

プラグインは、コアコードベースを変更せずに機能をオーバーライドまたは拡張することで、ArchivesSpace をカスタマイズする仕組みを提供します。また、自己完結型であるため、ArchivesSpace インスタンス間でカスタマイズパッケージを容易に共有できます。

ArchivesSpace ディストリビューションには、例示用プラグイン `hello_world` が同梱されています。どのように構築、実装されているかについては、[README ファイル](https://github.com/archivesspace/archivesspace/blob/master/plugins/hello_world/README.md)を参照してください。

以下のプラグインリポジトリには、他の例があります。ArchivesSpace Program Team が公式にサポート、保守している ArchivesSpace プラグインは archivesspace-plugins (https://github.com/archivesspace-plugins) にあります。サポートされなくなったものの、将来参照できるように保持されている非推奨コードは archivesspace-deprecated (https://github.com/archivesspace-deprecated) にあります。コミュニティメンバーがコードを共有できるオープンで管理されていない GitHub リポジトリとして、archivesspace-labs (https://github.com/archivesspace-labs)があります。コミュニティが開発した ArchivesSpace API と連携するための Python ライブラリ ArchivesSnake は、archivesspace-labs リポジトリで管理されています。

## プラグインの有効化

プラグインは、`plugins` ディレクトリに配置し、ArchivesSpace の設定ファイル `config/config.rb` で参照することで有効になります。例:

```ruby
AppConfig[:plugins] = ['local', 'hello_world', 'my_plugin']
```

この設定は、以下のディレクトリが存在することを前提としています。

    plugins
      hello_world
      local
      my_plugin

なお、`:plugins` 設定オプションにプラグインを記載する順序によって、アプリケーションがプラグインを読み込む順序が決まります。

## プラグインの構造

プラグイン内のディレクトリ構造は、コアアプリケーションの構造と似ています。以下は、サポートされているプラグイン構造を示しています。これらのディレクトリに含まれるファイルを使用して、コアアプリケーションの動作をオーバーライドまたは拡張できます。

    backend
      controllers ......... backend エンドポイント
      model ............... データベースマッピングモデル
      converters .......... データインポート用クラス
      job_runners ......... バックグラウンドジョブ定義用クラス
      plugin_init.rb ...... 存在する場合、backend の初回起動時に読み込まれる
      lib/bulk_import ..... 一括インポートプロセッサ
    frontend
      assets .............. スタッフインターフェイスの静的アセット（画像、JavaScript など）
      controllers ......... スタッフインターフェイスのコントローラー
      locales ............. スタッフインターフェイスのロケール翻訳
      views ............... スタッフインターフェイスのテンプレート
      plugin_init.rb ...... 存在する場合、スタッフインターフェイスの初回起動時に読み込まれる
    public
      assets .............. パブリックインターフェイスの静的アセット（画像、JavaScript など）
      controllers ......... パブリックインターフェイスのコントローラー
      locales ............. パブリックインターフェイスのロケール翻訳
      views ............... パブリックインターフェイスのテンプレート
      plugin_init.rb ...... 存在する場合、パブリックインターフェイスの初回起動時に読み込まれる
    migrations ............ データベースマイグレーション
    schemas ............... JSONModel スキーマ定義
    search_definitions.rb . 高度な検索フィールド

**注意**: `backend/lib/bulk_import` は、プラグインマネージャーによって読み込まれる `backend/lib/` 内の唯一のディレクトリです。`backend/lib/` 内のその他のファイルは、起動時に読み込まれません。

**注意**: コアモデルとコントローラーの動作をオーバーライドまたは拡張するには、対応するディレクトリパスに同じ名前の置換ファイルを単純に配置するだけでは不十分です。コアモデルとコントローラーは、`plugin_init.rb` に `after_initialize` ブロックを追加することでオーバーライドできます（例: [aspace-hvd-pui](https://github.com/harvard-library/aspace-hvd-pui/blob/master/public/plugin_init.rb#L43)）。

## 動作のオーバーライド

一般的なルールとして、動作を拡張するのではなくオーバーライドする場合は、オーバーライド対象の動作を含むファイルへのパスに一致させます。

プラグインにこれらのディレクトリをすべて含める必要はありません。たとえば、スタッフインターフェイスのロケールファイルの一部をオーバーライドするには、ローカルプラグインに次の構造を追加するだけです。

    plugins/local/frontend/locales/en.yml

ロケールファイルのオーバーライドに関する詳細情報は、[ArchivesSpace のテキストのカスタマイズ](/customization/locales)にあります。

## 視覚的（Web）プレゼンテーションのオーバーライド

コアアプリケーション内の任意のビューファイルは、対応するパスに同名の erb ファイルを配置することで直接オーバーライドできます。
たとえば、パブリックユーザーインターフェイスの「Welcome」[ホーム]ページの外観をオーバーライドする場合は、`show.html.erb` ファイルに変更を加え、`plugins/my_fine_plugin/public/views/welcome/show.html.erb` に配置します（_my_fine_plugin_ はプラグインの名前です）。

### 広く適用されるスタイルまたは JavaScript の変更の実装

テンプレートを 1、2 個だけ使用する場合にインラインスタイルまたは JavaScript を記述する場合を除き、ベストプラクティスは `plugins/my_fine_plugin/public/views/layout_head.html.erb` または `plugins/my_fine_plugin/frontend/views/layout_head.html.erb` を作成し、そのテンプレートの `<HEAD>` 要素に JavaScript または CSS を組み込むための HTML 文を記述することです。例を次に示します。

- パブリックインターフェイスでは、ユーザーがカーソルを合わせるときに、すべてのリンクのテキストサイズを変更します。
  - `plugins/my_fine_plugin/public/assets/my.css` を作成します。
    ```css
    a:hover {
      font-size: 2em;
    }
    ```
  - `plugins/my_fine_plugin/public/views/layout_head.html.erb` を作成し、次を挿入します。
    ```ruby
    <%= stylesheet_link_tag "#{@base_url}/assets/my.css", media: :all %>
    ```
- パブリックインターフェイスでは、ユーザーがリスト項目にカーソルを合わせるとアスタリスクが表示される JavaScript 動作を追加します。
  - `plugins/my_fine_plugin/public/assets/my.js` を作成します。
    ```javascript
    $(function () {
      $('li').hover(
        function () {
          $(this).append($('<span> ***</span>'))
        },
        function () {
          $(this).find('span:last').remove()
        }
      )
    })
    ```
  - `plugins/my_fine_plugin/public/views/layout_head.html.erb` に次を追加します。
    ```ruby
    <%= javascript_include_tag "#{@base_url}/assets/my.js" %>
    ```

## 独自のブランディングの追加

別の例として、スタッフインターフェイスのブランディングをオーバーライドするには、次の場所に独自のテンプレートを追加します。

    plugins/local/frontend/views/site/\_branding.html.erb

画像、スタイルシート、PDF などのファイルは、有効なプラグインの `assets` ディレクトリに配置することで、静的リソースとして利用できるようになります。たとえば、次のファイルは、

    plugins/local/frontend/assets/my_logo.png

次の URL から利用できます。

    http://your.frontend.domain.and:port/assets/my_logo.png

たとえば、カスタムブランディングファイルからこのロゴを参照するには、次のようなマークアップを使用します。

```erb
     <div class="container branding">
       <img src="<%= #{AppConfig[:frontend_proxy_prefix]} %>assets/my_logo.png" alt="My logo" />
     </div>
```

## favicon のカスタマイズ

favicon は、ブラウザーやオペレーティングシステムが Web ページに関連付けて表示するアイコンです（ブラウザーのアドレスバーやタブ、ブックマークリスト内の Web ページ名の横など）。

### デフォルト画像

ArchivesSpace の favicon は、frontend アプリケーションと public アプリケーションの最上位の `public/` ディレクトリに保存されています。

1. `frontend/public/favicon-AS.png`
2. `frontend/public/favicon-AS.svg`
3. `public/public/favicon-AS.png`
4. `public/public/favicon-AS.svg`

### マークアップ

favicon のマークアップは、各アプリケーションの favicon partial テンプレートにあります。

1. `frontend/app/views/site/\_favicon.html.erb`
2. `public/app/views/shared/\_favicon.html.erb`

### 設定

favicon は、デフォルトで `config.rb` の設定オプション（開発環境では `common/config/config-defaults.rb`）によって表示されます。favicon を表示しない場合は、それぞれのオプションを `false` に設定します。

```rb
# config.rb
AppConfig[:pui_show_favicon] = true # whether or not to show a favicon
AppConfig[:frontend_show_favicon] = true # whether or not to show a favicon
```

### プラグイン例

プラグインでデフォルトの favicon を独自のものに置き換えます。

:::caution[予約済みの favicon ファイル名]
デフォルトの favicon をオーバーライドするには、カスタム favicon ファイルの名前を `favicon-AS.png` と `favicon-AS.svg`以外の名前にしてください。
:::

#### Frontend

Frontend プラグインには、次のディレクトリ構造が必要です。

```
plugins/local/frontend/
├── assets
│   ├── favicon.png
│   └── favicon.svg
└── views
    └── site
        └── _favicon.html.erb
```

Frontend favicon テンプレートは、概ね次のようになります。

```erb
<!-- plugins/local/frontend/views/site/_favicon.html.erb -->
<link rel="icon" type="image/png" href="<%= AppConfig[:frontend_proxy_prefix] %>assets/favicon.png">
<link rel="icon" type="image/svg+xml" href="<%= AppConfig[:frontend_proxy_prefix] %>assets/favicon.svg">
```

#### Public

Public プラグインには、次のディレクトリ構造が必要です。

```
plugins/local/public/
├── assets
│   ├── favicon.png
│   └── favicon.svg
└── views
    └── shared
        └── _favicon.html.erb
```

Public favicon テンプレートは、概ね次のようになります。

```erb
<!-- plugins/local/public/views/shared/_favicon.html.erb -->
<link rel="icon" type="image/png" href="<%= asset_path('favicon.png', skip_pipeline: true) %>">
<link rel="icon" type="image/svg+xml" href="<%= asset_path('favicon.svg', skip_pipeline: true) %>">
```

## プラグイン設定

プラグインには、任意で `plugins/[plugin-name]/config.yml` に設定ファイルを含めることができます。
この設定ファイルでは、次のオプションを使用できます。

    system_menu_controller
      System ツールバーの Plugins メニューからアクセス可能なコントローラーの名前
    repository_menu_controller
      Repository ツールバーの Plugins メニューからアクセス可能なコントローラーの名前
    parents
      [record-type]
        name
        cardinality
      ...

`system_menu_controller` と `repository_menu_controller` は、それぞれ system ツールバーと repository ツールバーからアクセス可能な frontend コントローラーの名前を指定します。有効なプラグインがこれらの設定オプションを宣言している場合、ツールバーに `Plugins` ドロップダウンが表示されます。コントローラー名は標準の命名規則に従います。たとえば、

```ruby
repository_menu_controller: hello_world
```

は、`HelloWorldController` というコントローラークラスを実装する `plugins/hello_world/frontend/controllers/hello_world_controller.rb` にあるコントローラーファイルを指します。ユーザーがメニュー項目を選択すると、コントローラーで `index` アクションが呼び出されます。

プラグインコントローラーの URL は `plugins` 配下にスコープされるため、上記の例の URL は次のようになります。

    http://your.frontend.domain.and:port/plugins/hello_world

また、`Plugins` ドロップダウンメニュー内のプラグイン名の翻訳は、プラグインの `frontend/locales` ディレクトリ内のロケールファイルで指定されます。たとえば、`hello_world` の例には、英語のロケールファイルが次の場所にあります。

    plugins/hello_world/frontend/locales/en.yml

`Plugins` ドロップダウンメニュー内のプラグイン名の翻訳は、プラグイン配下のキー `label` で指定されます。次のようになります。

```yaml
en:
  plugins:
    hello_world:
      label: Hello World
```

この例のロケールファイルには、プラグインのユーザーインターフェイスの一部として表示されるテキストの翻訳を指定する他のキーも含まれています。誤って他のインターフェイス要素の翻訳をオーバーライドしないように、プラグインの翻訳は、必ず例と同様に `plugins.[your_plugin_name]` 配下に配置してください。上記の例では、`label` キーの翻訳は、erb ビューファイル内で次のように直接参照できます。

```ruby
<%= I18n.t("plugins.hello_world.label") %>
```

`parents` 配下の各エントリは、このプラグインが新しいサブレコードを提供するレコードタイプを指定します。`[record-type]` は既存のレコードタイプの名前で、たとえば `accession` です。`name` は、この親のサブレコードとしてのプラグインの名前で、たとえば `hello_worlds` です。`cardinality` はプラグインレコードのカーディナリティを指定します。現在サポートされている値は `zero-to-many` と `zero-to-one` です。

## 検索動作の変更

プラグインは、プラグインディレクトリの最上位に `search_definitions.rb` ファイルを含めることで、高度な検索インターフェイスにフィールドを追加できます。このファイルには、次のような定義を記述できます。

```ruby
AdvancedSearch.define_field(:name => 'payment_fund_code', :type => :enum, :visibility => [:staff], :solr_field => 'payment_fund_code_u_utext')
AdvancedSearch.define_field(:name => 'payment_authorizers', :type => :text, :visibility => [:staff], :solr_field => 'payment_authorizers_u_utext')
```

定義した各フィールドは、高度な検索インターフェイスに検索可能なフィールドとして表示されます。`:visibility` オプションは、フィールドをスタッフインターフェイスまたはパブリックインターフェイス（または両方）で表示するかを制御し、`:type` パラメーターは実行される検索の種類を決定します。有効な値は `:text:`、`:boolean`、`:date`、`:enum` です。最後に、`:solr_field` パラメーターは、基礎となるインデックスから使用するフィールドを制御します。

## カスタムレポートの追加

カスタムレポートは、プラグインの `plugins/[plugin-name]/backend/model/` に `AbstractReport` のサブクラスとして新しいレポートモデルを追加し、該当モデルの翻訳を `plugins/[plugin-name]/frontend/locales/[language].yml` に追加することで、プラグインに追加できます。レポートモデルの構造化方法については、ArchivesSpace ベースディレクトリの reports サブディレクトリにある既存のレポートを参照してください。

プラグインにレポートを追加する場合にはいくつかの制限があります。プラグインのレポートは汎用レポートテンプレートのみを使用できます。ArchivesSpace はプラグインディレクトリではなく、ArchivesSpace ベースディレクトリの reports サブディレクトリでレポートテンプレートを検索します。カスタムテンプレートを使用するカスタムレポートを実装する場合は、`archivesspace/plugins/[plugin-name]/backend/model/` ではなく `archivesspace/reports/` にレポートを追加することを検討してください。

## Frontend 固有のフック

プラグインを使用してレコードフォームに新しいレコードフィールドやセクションを追加しやすくするため、ArchivesSpace frontend は `frontend/config/initializers/plugin.rb` モジュールを介して一連のフックを提供します。これらは次のとおりです。

- `Plugins.add_search_base_facets(*facets)` - すべてのレコード検索と一覧ページで追加のファセットを含めるため、ベースファセットリストに追加します。

- `Plugins.add_search_facets(jsonmodel_type, *facets)` - 特定の JSONModel タイプのファセットを追加し、そのレコードタイプの検索と一覧ページに含めます。

- `Plugins.add_resolve_field(field_name)` - 新しいフィールドまたは関連を追加し、API からレコードを取得したときに解決する必要がある場合に使用します。

- `Plugins.register_edit_role_for_type(jsonmodel_type, role)` - 新しい最上位 JSONModel を追加した場合、一覧ビューでユーザーに「Edit」ボタンを表示できるかを判定できるように、その JSONModel と編集ロールを登録します。

- `Plugins.register_note_types_handler(proc)`（proc はパラメーター `jsonmodel_type, note_types, context` を処理）- プラグインが特定の JSONModel タイプについて表示する注記タイプをカスタマイズできるようにします。たとえば、自機関に該当しない注記を除外できます。

- `Plugins.register_plugin_section(section)` - 指定された JSONModel レコードのセクションとして挿入するテンプレートを定義できるようにします。セクションは、ソース `plugin`、セクション `name`、セクションを表示する `jsonmodel_types`、およびレンダリング時にテンプレートが必要とする任意の `opts` を定義する `Plugins::AbstractPluginSection` 型です。これらの新しいセクション（読み取り専用、編集、サイドバーの追加）は、`PluginHelper` のレンダリングメソッドの一部として出力されます。

  `Plugins::AbstractPluginSection` はサブクラス化して任意の HTML を柔軟に含めることができます。ArchivesSpace には次の 2 つの例があります。
  - `Plugins::PluginSubRecord` - `shared/subrecord` partial を使用して、標準スタイルの ArchivesSpace セクションを出力します。`opts` には jsonmodel フィールドを定義する必要があります。

  - `Plugins::PluginReadonlySearch` - `search/embedded` partial を使用して、検索一覧をセクションとして出力します。`opts` にはこの検索のカスタムフィルター条件を定義する必要があります。

## 詳細情報

**プラグインが ArchivesSpace アプリケーションに予期しない影響を与える可能性があるため、プラグインを徹底的にテストしてください。**
