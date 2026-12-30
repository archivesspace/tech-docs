---
title: JSONModel
description: アーカイブ記録の各種タイプに適用されるルールを表現する JSONModel クラスの規則と構造について説明します。JSONModel インスタンスは、ArchivesSpace の主要なデータ交換機構です。
---

ArchivesSpace システムは、さまざまなタイプのアーカイブ記録を管理することを目的としています。
各記録は、ネストされたキーと値のペアの集合として表現できます。
また、各記録タイプには、そのタイプの記録が有効であるための条件を定める
多数のルールが関連付けられています。

- 一部のフィールドは必須で、他は任意である
- 一部のフィールドは特定の型しか取れない
- 一部のフィールドは制約された集合からしか値を取れない
- 一部のフィールドは他のフィールドに依存する
- 一部の記録タイプは他の記録タイプ内にネストできる
- 一部の記録タイプは階層を介して他の記録タイプと関連付けられる
- 一部の記録タイプは他の記録タイプと関係グラフを形成する

JSONModel クラスは、アプリケーションのすべての部分で共有できる、
これらのルールを表現するための共通言語を提供します。
システム内の記録タイプごとに JSONModel クラスのインスタンスが存在するため、
次のコードは次のようになります。

```ruby
JSONModel(:digital_object)
```

これは、プロパティのハッシュを受け取り、それらのプロパティがデジタルオブジェクトの仕様に
適合していることを確認する方法を知るクラスです。

```ruby
JSONModel(:digital_object).from_hash(myhash)
```

検証に合格すると、新しい `JSONModel(:digital_object)` インスタンスが返されます。
このインスタンスは値にアクセスするためのアクセサーを提供し、
JSON ドキュメントと通常の Ruby ハッシュの間での往復変換機能を提供します。

```ruby
obj = JSONModel(:digital_object).from_hash(myhash)

obj.title  # or obj['title']
obj.title = 'a new title'  # or obj['title'] = 'a new title'

obj.\_exceptions  # Validates the object and reports any issues

obj.to_hash  # Turn the JSONModel object back into a regular hash
obj.to_json  # Serialize the JSONModel object into JSON
```

JSONModel によって実行される検証の多くは、
`common/schemas` ディレクトリに列挙された JSON スキーマ定義によって提供されています。
JSON スキーマは、記録に含めることができるプロパティと含めることができないプロパティ、
およびそれらの型やその他の制約を宣言する標準的な方法を提供します。
ArchivesSpace はこれらのスキーマを使用し、各記録タイプを定義する検証ルールを
宣言的かつ比較的自己文書化された方法で取り込みます。

JSONModel インスタンスは、ArchivesSpace システムの主要なデータ交換機構です。
API は JSONModel インスタンスを（JSON 形式で）受け取り、生成します。
また、ユーザーインターフェイスの処理の多くは、
フォームを JSONModel インスタンスに変換し、それをバックエンドに送信することに費やされています。

## JSONModel::Client -- ArchivesSpace バックエンドと対話するための高レベル API

多数の HTTP リクエスト処理を不要にするため、ArchivesSpace は
一般的な CRUD 形式の操作を簡略化する `JSONModel::Client` と呼ばれるモジュールを
同梱しています。このモジュールを含めるには、
JSONModel の初期化時に追加のパラメーターを渡すだけです。

```ruby
JSONModel::init(:client_mode => true, :url => @backend_url)
include JSONModel
```

単一のリポジトリに対して作業する場合は、
後続の操作のデフォルトとして設定すると便利です。

```ruby
JSONModel.set_repository(123)
```

その後、JSONModel の追加メソッドをいくつか使用できるようになります。

```ruby
# As before, get a paginated list of accessions (GET)
JSONModel(:accession).all(:page => 1)

# Create a new accession (POST)
obj = JSONModel(:accession).from_hash(:title => "A new accession", ...)
obj.save

# Get a single accession by ID (GET)
obj = JSONModel(:accession).find(123)

# Update an existing accession (POST)
obj = JSONModel(:accession).find(123)
obj.title = "Updated title"
obj.save
```
