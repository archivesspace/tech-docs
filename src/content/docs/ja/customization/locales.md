---
title: テキストのカスタマイズ
description: ロケールファイルを使用して ArchivesSpace のテキストをカスタマイズし、Rails I18n API を介してラベル、メッセージ、ツールチップ、プレースホルダーを上書きする方法を説明します。
---

ArchivesSpace は、すべてのラベル、メッセージ、ツールチップをアプリケーションから切り離し、
[Rails Internationalization (I18n)](http://guides.rubyonrails.org/i18n.html) API の一部である
ロケールファイルに格納しています。このディレクトリ内のロケールは、
すべての Archives Space アプリケーションで使用する翻訳の基礎を表します。その後、
各アプリケーションは、独自のロケールファイルを使用してこれらの値を追加または上書きできます。

「i18n」ファイルの管理ガイドについては、http://guides.rubyonrails.org/i18n.html を参照してください。

[スタッフフロントエンドアプリケーション](https://github.com/archivesspace/archivesspace/tree/master/frontend/config/locales) と
[パブリックアプリケーション](https://github.com/archivesspace/archivesspace/tree/master/public/config/locales)
のソースファイルを確認できます。また、ArchivesSpace の各アプリケーションで使用される
一部の値については、[共通ロケールファイル](https://github.com/archivesspace/archivesspace/blob/master/common/locales/en.yml) もあります。

基本翻訳は次のように分割されています。

- 最上位のファイル「en.yml」には、すべてのレコードラベル、メッセージ、ツールチップの英語の翻訳が含まれています
- 「enums/en.yml」には、動的列挙コードのエントリが含まれています。列挙コードをインポートした後、このファイルに翻訳を追加してください

これらの値は、I18n.t() メソッドを使用してビューに取り込まれます（例：I18n.t("brand.welcome_message")）。

上書きする値が共通ロケールファイル（たとえば「デジタルオブジェクトのタイトル」フィールドラベル）にある場合は、
ArchivesSpace ディストリビューションのホームディレクトリにある locales/en.yml を編集するだけで変更できます。
変更を反映するには再起動が必要です。

変更する値が public または staff 固有の en.yml ファイルにある場合は、
plugins ディレクトリを使用してこれらの値を上書きできます。たとえば、public frontend のウェルカムメッセージを変更する場合は、
ArchivesSpace ディストリビューション内に 'plugins/local/public/locales/en.yml' というファイルを作成し、
次の値を記述します。

```yaml
en:
  brand:
  title: My Archive
  home: Home

welcome_message: HEY HEY HEY!!
```

ArchivesSpace を再起動すると、これらの値が有効になります。

新しい値を追加する場合は、Staff Frontend Application の「システム」ドロップダウンメニューをクリックし、
統制値リストの管理を選択することで、値を追加する必要があります。リストを選択して値を追加してください。
ArchivesSpace を再起動すると、yml ファイルに設定した翻訳値が表示されます。

別の言語を使用する場合は、en.yml を他のファイル（たとえば fr.yml）に置き換え、
config.rb ファイルの locale 設定を更新してください（例：AppConfig[:locale] = :fr）。

## ツールチップ

レコードラベルにツールチップを追加するには、ラベルのコードに "\_tooltip" を付加した
新しいエントリを追加します。たとえば、アクセッションのタイトルフィールドにツールチップを追加するには、
次のようにします。

```yaml
en:
  accession:
    title: Title
    title_tooltip: |
      <p>The title assigned to an accession or resource. The accession title
      need not be the same as the resource title. Moreover, a title need not
      be expressed for the accession record, as it can be implicitly
      inherited from the resource record to which the accession is
      linked.</p>
```

## プレースホルダー

テキストフィールドまたはテキストエリアでは、フィールドが空の場合にプレースホルダー
テキストを表示できます（詳細については
http://www.w3.org/html/wg/drafts/html/master/forms.html#the-placeholder-attribute を参照してください）。
なお、最新のブラウザーリリースの多くはこの機能をサポートしていますが、
旧バージョンではサポートされません。

レコードのテキストフィールドにプレースホルダーを追加するには、ラベルのコードに
"_placeholder" を付加した新しいエントリを追加します。たとえば、次のようにします。

```yaml
en:
  accession:
    title: Title
    title_placeholder: See DACS 2.3.18-2.3.22
```
