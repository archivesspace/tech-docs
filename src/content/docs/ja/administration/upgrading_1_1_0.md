---
title: 1.1.0へのアップグレード
description: 外部Solrインスタンスのオプションを含む、ArchivesSpace 1.0.9以前から1.1.0へアップグレードする際の特別な考慮事項。
---

このリリース固有の追加のアップグレードに関する考慮事項です。すべての場合に適用される標準的な手順については、[アップグレードに関するドキュメント](/administration/upgrading)を参照してください。

## 外部Solr

---

ArchivesSpace 1.0.9では、デフォルトのポート構成は次のとおりでした。

```ruby
AppConfig[:backend_url] = "http://localhost:8089"
AppConfig[:frontend_url] = "http://localhost:8080"
AppConfig[:solr_url] = "http://localhost:8090"
AppConfig[:public_url] = "http://localhost:8081"
```

[外部Solrインスタンスを任意で使用する](/provisioning/solr)機能が導入されたことに伴い、構成は次のように更新されました。

```ruby
AppConfig[:backend_url] = "http://localhost:8089"
AppConfig[:frontend_url] = "http://localhost:8080"
AppConfig[:solr_url] = "http://localhost:8090"
AppConfig[:indexer_url] = "http://localhost:8091" # NEW TO 1.1.0
AppConfig[:public_url] = "http://localhost:8081"
```

ほとんどの場合、`indexer_url`のデフォルト値は問題なくシームレスに使用できるため、特別な操作は必要ありません。ただし、`config.rb`ファイル内の元の値を変更している場合は、更新が必要になることがあります。例:

**異なるポート番号の順序を使用する場合**

```ruby
AppConfig[:indexer_url] = "http://localhost:9091"
```

**単一ホストで複数のArchivesSpaceインスタンスを実行する場合**

このようなデプロイメント構成では、各`config.rb`ファイル内の一部（またはすべて）のインスタンスのポート番号を変更しているため、上記のように各インスタンスの`indexer_url`を設定します。

**ホスト名を含める場合**

```ruby
AppConfig[:indexer_url] = "http://yourhostname:8091"
```

## クラスタリング

---

クラスタ構成では、`instance_[server hostname].rb`ファイルを編集する必要がある場合があります。

```ruby
{
  ...
  :indexer_url => "http://[localhost|yourhostname]:8091",
}
```

---
