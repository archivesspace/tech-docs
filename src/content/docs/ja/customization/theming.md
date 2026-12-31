---
title: テーマ設定
description: プラグインまたはテーマの完全再構築を使用して ArchivesSpace の外観と操作感をカスタマイズし、パブリックインターフェイスとスタッフインターフェイスの両方でロゴ、CSS、およびレイアウト要素を変更する手順を説明するガイド。
---

## 小規模な変更

サイトのテーマに小規模な変更を加える場合は、プラグインを使用するのが最も簡単です。プラグインを使用すると、ソースコード全体を再構築することなく、デフォルトのビュー、コントローラー、モデルなどを上書きできます。変更する行の先頭にある `#` は必ず削除してください。`#` で始まる行はすべて無視されます。

たとえば、パブリックインターフェイスのブランドロゴを変更したい場合は、`config.rb` ファイルで簡単に変更できます。

```ruby
AppConfig[:pui_branding_img]
```

この設定は、`public/app/views/shared/_header.html.erb` にあるファイルで使用され、PUI 側のロゴを表示します。このファイルを変更する必要はありません。変更するのは `config.rb` ファイル内の設定のみです。

画像は `plugins/local/public/assets/images/logo.png` に保存できます。ディレクトリを 1 つ以上作成する必要がある場合があります。

`AppConfig[:pui_branding_img]` の設定は、次のようになります。

```ruby
AppConfig[:pui_branding_img] = '/assets/images/logo.png'
```

PUI のブランド画像の代替テキストも、次のように指定できます。また、指定することを推奨します。

```ruby
AppConfig[:pui_branding_img_alt_text] = 'My alt text'
```

変更する行の先頭にある `#` は必ず削除してください。`#` で始まる行はすべて無視されます。

PUI の画像を別の場所へのリンクにしたい場合は、`public/app/views/shared/_header.html.erb` ファイルを変更する必要があります。ロゴを作成する行に `a href` を追加するだけです。また、画像がリンクとして機能することを明確にするため、`AppConfig[:pui_branding_img_alt_text]` も変更してください（例: `AppConfig[:pui_branding_img_alt_text] = 'Back to Example College Home'`）。最終的には、次のようになります。

```erb
<div class="col-sm-3 hidden-xs"><a href="https://example.com"><img class="logo" src="<%= asset_path(AppConfig[:pui_branding_img]) %>" alt="<%= AppConfig[:pui_branding_img_alt_text] %>" /></a></div>
```

スタッフ側のロゴには小規模なプラグインファイルが必要で、`config.rb` ファイルで設定することはできません。`plugins/local/frontend/views/site/_branding.html.erb` ファイルで変更する必要があります。ディレクトリを 1 つ以上作成する必要がある場合があります。次に、その `_branding.html.erb` ファイルを作成し、次のコードを貼り付けます。

```erb
<div class="container-fluid navbar-branding">
  <%= image_tag "archivesspace/archivesspace.small.png", :class=>"img-responsive", :alt=>"My image alt text" %>
</div>
```

`"archivesspace/archivesspace.small.png"` を画像のパス `/assets/images/logo.png` に変更し、ロゴを `plugins/local/frontend/assets/images/` ディレクトリに配置してください。ディレクトリを 1 つ以上作成する必要がある場合があります。

**注:** プラグインディレクトリに追加したものは Rails asset pipeline によってプリコンパイルされないため、`img_tag` のような一部のタグヘルパーは使用できません。これは、これらのヘルパーが asset pipeline によって管理されるアセットを前提としているためです。

アプリケーションを再起動すると、デフォルトビューにロゴが表示されます。

## CSSルールの追加

プラグインシステムを使用して CSS をカスタマイズすることもできます。新しいプラグイン全体を作成したくない場合は、ArchivesSpace に付属する「local」プラグインを変更するのが最も簡単です（このプラグインは、この種のサイト固有の変更を目的としています）。`AppConfig[:plugins]` リストに「local」が表示されている限り、変更内容が反映されます。

そのために、スタッフ側には `archivesspace/plugins/local/frontend/views/layout_head.html.erb`、パブリック側には `archivesspace/plugins/local/public/views/layout_head.html.erb` というファイルを作成します。次に、サイトに CSS を読み込むための行を追加します。

```erb
<%= stylesheet_link_tag "#{@base_url}/assets/custom.css" %>
```

次に、CSS を次のファイルに配置します。

     スタッフ側:
     archivesspace/plugins/local/frontend/assets/custom.css
     またはパブリック側:
     archivesspace/plugins/local/public/assets/custom.css

これにより、各ページで読み込まれます。

メインインデックスページ、ヘッダー、およびフッターにも変更を加えることができます。これらの上書きは、サイトのパブリック側では次の場所に配置します。

    archivesspace/plugins/local/public/views/welcome/show.html.erb
    archivesspace/plugins/local/public/views/shared/_header.html.erb
    archivesspace/plugins/local/public/views/shared/_footer.html.erb

## 大規模なテーマ変更

サイトを大幅にカスタマイズしたい場合は、上記の上書きメソッドを使用してプラグインで実現できますが、いくつか大きな欠点があります。第 1 に、アセットは Rails asset pipeline によってコンパイルされません。第 2 に、フレームワークとして Bootstrap と Less が提供する変数と mixin を利用できず、アセットを整理して管理する上で非常に役立つ機能を活用できません。

より適切な方法は、ArchivesSpace コードのコピーを取得し、新しいテーマを構築することです。この方法については、[この動画](https://www.youtube.com/watch?v=Uny736mZVnk) が役立ちます。
この動画ではスタッフフロントエンド UI を扱っていますが、同じ手順をパブリック UI にも適用できます。

また、[ビルドシステムの手順](/development/dev)についても簡単に理解しておいてください。

まず、git を使用して ArchivesSpace の新しいコピーを取得し、使用中または使用予定のバージョンに一致するタグをチェックアウトしてください。

```shell
$ git clone https://github.com/archivesspace/archivesspace.git
$ git checkout v2.5.2
```

次のコマンドを実行すると、アプリケーション開発サーバーを起動できます。

```shell
$ ./build/run bootstrap
$ ./build/run backend:devserver
$ ./build/run frontend:devserver
$ ./build/run public:devserver
```

**注:** これらのコマンドを毎回すべて実行する必要はありません。bootstrap コマンドは、コードを初めて取得したときに一度だけ実行する必要がありますが、実行には時間がかかります。また、これらのインターフェイスで作業していない場合は、frontend または public を起動する必要もありません。public または frontend インターフェイスのいずれかを動作させるには、backend を起動する必要があります。）

動画の手順に従って、新しいテーマを作成してください。既存のデフォルトテーマを新しいフォルダーにコピーして更新を開始する方法が適しています。Less ファイルで設定された既存の変数を活用し、アセットを整理して管理してください。

テーマを更新して動作するようになったら、アプリケーションをパッケージ化できます。./scripts/build_release を使用して完全に新しい AS 配布版をビルドできますが、UI に軽微な変更を加えただけの場合は、この操作は不要です。代わりに、"./build/run public:war " を使用してアセットをコンパイルし、war ファイルをパッケージ化できます。この public.war ファイルを取得し、ASpace 配布版の war ファイルと置き換えることができます。

config.rb ファイルのテーマ設定を更新し、ASpace を再起動してください。
