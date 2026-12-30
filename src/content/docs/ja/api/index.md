---
title: API の利用
description: 認証、GET リクエスト、POST リクエストの例を含む、API の利用に関する一般的な情報。
---

:::tip
このドキュメントでは、API の利用に関する一般的な情報を説明します。特定のエンドポイントに関する詳細なドキュメントについては、個別に管理されている [API リファレンス](http://archivesspace.github.io/archivesspace/api/) を参照してください。
:::

## 認証

バックエンドに対するほとんどの操作では、適切な権限を持つユーザーとしてログインしている必要があります。
次のようなリクエストを送信すると：

     POST /users/admin/login?password=login

認証リクエストが検証され、リクエストの JSON レスポンスでセッショントークンが返されます。
認証を維持するには、後続のリクエストでこのトークンを `X-ArchivesSpace-Session` ヘッダーに指定します。たとえば：

     X-ArchivesSpace-Session: 8e921ac9bbe9a4a947eee8a7c5fa8b4c81c51729935860c1adfed60a5e4202cb

すべてのバックエンド／API エンドポイントで認証が必要なわけではないため、ポート 8089 へのアクセスは信頼できる IP アドレスだけに制限することを推奨します。
ファイアウォールを使用して、ArchivesSpace API エンドポイントを呼び出せる IP アドレスの範囲を指定してください。
これは一般にホワイトリスト登録または許可リスト登録と呼ばれます。

### CURL を使用したリクエスト例

認証用のリクエストを送信します：

```shell
curl -s -F password="admin" "http://localhost:8089/users/admin/login"
```

次のような内容を含む JSON レスポンスが返されます：

<!-- prettier-ignore -->
```json
{
   "session":"9528190655b979f00817a5d38f9daf07d1686fed99a1d53dd2c9ff2d852a0c6e",
   ....
}
```

後続のリクエストで使用できるように、セッションキーを環境変数として保存することを推奨します：

```shell
#Mac/Unix terminal
export SESSION="9528190655b979f00817a5d38f9daf07d1686fed99a1d53dd2c9ff2d852a0c6e"

#Windows Command Prompt
set SESSION="9528190655b979f00817a5d38f9daf07d1686fed99a1d53dd2c9ff2d852a0c6e"

#Windows PowerShell
$env:SESSION="9528190655b979f00817a5d38f9daf07d1686fed99a1d53dd2c9ff2d852a0c6e"
```

これで、次のようなリクエストを実行できます：

```shell
curl -H "X-ArchivesSpace-Session: $SESSION" "http://localhost:8089/repositories/2/resources/1
```

## CRUD

ArchivesSpace API は、複数の異なる「トップレベル」レコードタイプに対して CRUD 形式の操作を提供します。
レコードを扱う場合は、概ね次の標準的なパターンに従います：

     # Get a paginated list of accessions from repository '123'
     GET /repositories/123/accessions?page=1

     # Create a new accession, returning the ID of the new record
     POST /repositories/123/accessions
     {... a JSON document satisfying JSONModel(:accession) here ...}

     # Get a single accession (returned as a JSONModel(:accession) instance) using the ID returned by the previous request
     GET /repositories/123/accessions/456

     # Update an existing accession
     POST /repositories/123/accessions/456
     {... a JSON document satisfying JSONModel(:accession) here ...}

## API リクエストの実行

### GET リクエスト

#### 関連レコードの解決

`:resolve` パラメーターは、これらの参照に完全なオブジェクトを付加するよう ArchivesSpace に指示するための方法です。
このパラメーターは、返される JSON で「プリフェッチ」するキーの配列として渡されます。
オブジェクトは、参照内の `_resolved` キーに含まれます。

たとえば、ref_id でアーカイバルオブジェクトを検索し、見つかったアーカイバルオブジェクトを返すには、
リクエスト内で `resolve[]: "archival_objects"` を指定します。

##### Shell の例

> ```shell
> curl -s -F password="admin" "http://localhost:8089/users/admin/login"
> # Replace "admin" with your password and "http://localhost:8089/users/admin/login" with your ASpace API URL
> # followed by "/users/{your_username}/login"
>
> set SESSION="session_id"
> # If using a unix-like shell, replace set with export
>
> curl -H "X-ArchivesSpace-Session: $SESSION" //
> "http://localhost:8089/repositories/:repo_id:/find_by_id/archival_objects?ref_id[]=hello_im_a_ref_id;resolve[]=archival_objects"
> # Replace "http://localhost:8089" with your ASpace API URL, :repo_id: with the repository ID,
> # "hello_im_a_ref_id" with the ref ID you are searching for, and only add
> # "resolve[]=archival_objects" if you want the JSON for the returned record - otherwise, it will return the
> # record URI only
> ```

##### Python の例

> ```python
> from asnake.client import ASnakeClient  # import the ArchivesSnake client
>
> client = ASnakeClient(baseurl="http://localhost:8089", username="admin", password="admin")
> # Replace "http://localhost:8089" with your ArchivesSpace API URL and "admin" for your username and password
>
> client.authorize()  # authorizes the client
>
> find_ao_refid = client.get("repositories/:repo_id:/find_by_id/archival_objects",
>                            params={"ref_id[]": "hello_im_a_ref_id",
>                            "resolve[]": "archival_objects"})
> # Replace :repo_id: with the repository ID, "hello_im_a_ref_id" with the ref ID you are searching for, and only add
> # "resolve[]": "archival_objects" if you want the JSON for the returned record - otherwise, it will return the
> # record URI only
>
> print(find_ao_refid.json())
> # Output (dict): {'archival_objects': [{'ref': '/repositories/2/archival_objects/708425', '_resolved':...}]}
> ```

#### ページネーションされた結果のリクエスト

単一オブジェクトではなくオブジェクトのグループを表すエンドポイントは、一般にページネーションされています。
ページネーションされたエンドポイントはドキュメント内で特別なものとして示され、次の内容の一種が表示されます：
このエンドポイントはページネーションされています。:page、:id_set、または :all_ids が必要です

    Integer page – 返すページセット
    Integer page_size – 返すセットのサイズ（任意。AppConfig で設定された既定値）
    Comma separated list id_set – 解決済みオブジェクトをリクエストする ID のリスト（既定の page_size より小さい必要があります）
    Boolean all_ids – すべてのオブジェクト ID のリストを返します

これらのエンドポイントは、次の一部またはすべてをサポートします：

    :page によるオブジェクトへのページ単位のアクセス
    :all_ids による一致するすべての ID の一覧表示
    :id_set によるデータベース ID が既知の特定オブジェクトの取得

##### Shell の例

> ```shell
> curl -s -F password="admin" "http://localhost:8089/users/admin/login"
> # Replace "admin" with your password and "http://localhost:8089/users/admin/login" with your ASpace API URL
> # followed by "/users/{your_username}/login"
>
> set SESSION="session_id"
> # If using a unix-like shell, replace set with export
>
> # For all archival objects, use all_ids
> curl -H "X-ArchivesSpace-Session: $SESSION" //
> "http://localhost:8089/repositories/2/archival_objects?all_ids=true"
>
> # For a set of archival objects, use id_set
> curl -H "X-ArchivesSpace-Session: $SESSION" //
> "http://localhost:8089/repositories/2/archival_objects?id_set=707458&id_set=707460&id_set=707461"
>
> # For a page of archival objects, use page and page_size
> "http://localhost:8089/repositories/2/archival_objects?page=1&page_size=10"
> ```

> Python の例が必要です

#### 大きな結果セットの操作

page および page_size パラメーターを使用して検索結果を扱う場合、多数の結果が返されることがあり、
それらの結果を管理するのが困難になる場合があります。
ページネーションされた結果セットを大きく取得し、アーカイバルオブジェクトを検索するために反復処理する方法を示す
以下の Python の例を参照してください。

##### Python の例

> ```python
> from asnake.client import ASnakeClient  # import the ArchivesSnake client
>
> client = ASnakeClient(baseurl="http://localhost:8089", username="admin", password="admin")
> # Replace http://localhost:8089 with your ArchivesSpace API URL and admin for your username and password
>
> client.authorize()  # authorizes the client
>
> # To get a page of archival objects with a set page size, use "page" and "page_size" parameters
> get_repo_aos_pages = client.get("repositories/2/archival_objects", params={"page": 1, "page_size": 10})
> # Replace 2 for your repository ID. Find this in the URI of your archival object on the bottom right of the
> # Basic Information section in the staff interface
>
> print(get_repo_aos_pages.json())
> # Output (dictionary): {'first_page': 1, 'last_page': 26949, 'this_page': 1, 'total': 269488,
> # 'results': [{'lock_version': 1, 'position': 0,...]...}
>
> result_count = len(get_repo_aos_pages.json())  # Get us the count of results back
> for result in get_repo_aos_pages.json():
>     json_info = json.loads(result["json"])
>     for key, value in json_info.items():
>         id_match = id_field_regex.match(key)
> ```

#### 検索リクエスト

ArchivesSpace API の一部のルートは、アプリケーション内のレコードの全体または一部を対象にコンテンツを検索するよう設計されています。
これらのルートでは Solr を使用します。Solr は ArchivesSpace にバンドルされているコンポーネントで、
レコードに対する全文検索を提供します。

現時点でアプリケーションに存在する検索ルートは次のとおりです：

- このアーカイブ内を検索
- リポジトリ全体を検索
- このリポジトリ内を検索
- 主題全体を検索
- トップコンテナを検索
- 場所プロファイル全体を検索

検索ルートは多数の異なるパラメーターを受け取りますが、その多くは Solr のクエリパラメーターに直接対応しています。
理解すべき最も重要なパラメーターは q で、これは Solr に送信するクエリです。
このクエリは Lucene クエリ構文で記述します。
関連するドキュメントは Solr Ref Guide の [The Standard Query Parser](https://solr.apache.org/guide/6_6/the-standard-query-parser.html#the-standard-query-parser) ページにあります。

特定のタイプまたは複数のタイプのレコードだけに検索を限定するには、`'type'` パラメーターを使用できます。
これは、特定のタイプに限定されていない検索エンドポイントでのみ使用できます。
なお、type は、関心があるタイプが 1 種類だけの場合でも、タイプのリストとして指定する必要があります。

##### 検索ルートと結果に関する注記

ArchivesSpace はレコードを JSONModel オブジェクトとして表現します。
これは、システムとの間で送受信するものです。

SOLR はこれらのレコードを取得し、検索可能なインデックス内に、これらの JSONModel オブジェクトに基づく「ドキュメント」を保存します。

検索ルートは、データベースに保存され、JSONModel で表現されたレコード自体ではなく、
これらのドキュメントに対してクエリを実行します。

JSONModel オブジェクトと SOLR ドキュメントは、いくつかの点で似ています：

- SOLR ドキュメントと JSONModel オブジェクトの両方は JSON で表現されます
- 一般に、ドキュメントには、表現する JSONModel オブジェクトのサブセットが常に含まれます

ただし、両者には重要な違いも多数あります：

- SOLR ドキュメントには、JSONModel オブジェクトのすべてのフィールドが含まれるとは限りません
- SOLR ドキュメントには、ネストされた JSONModel オブジェクトが自動的に含まれるわけではありません
- SOLR ドキュメントには、関連レコードのフィールドの任意の「検索表現」、
  またはレコード内のフィールドの組み合わせとして定義されたフィールドを含めることができます
- SOLR ドキュメントには jsonmodel_type フィールドがありません。レコードの jsonmodel_type は、SOLR 内で primary_type として保存されます

検索ドキュメントから実際の JSONModel を取得するにはどうすればよいですか？

ArchivesSpace の SOLR ドキュメントにはすべて、ドキュメントが表す JSONModel オブジェクトを文字列として含む json フィールドがあります。
たとえば Python の json ライブラリなど、JSON ライブラリを使用して、このフィールドから文字列を解析できます。

##### Shell の例

> ```shell
>
> # auto-generated example
> curl -H "X-ArchivesSpace-Session: $SESSION" \
>   "http://localhost:8089/search/repositories?q=&aq=%7B%22jsonmodel_type%22%3D%3E%22advanced_query%22%2C+%22query%22%3D%3E%7B%22jsonmodel_type%22%3D%3E%22boolean_query%22%2C+%22op%22%3D%3E%22AND%22%2C+%22subqueries%22%3D%3E%5B%7B%22jsonmodel_type%22%3D%3E%22date_field_query%22%2C+%22negated%22%3D%3Efalse%2C+%22comparator%22%3D%3E%22empty%22%2C+%22field%22%3D%3E%22QSUC205%22%2C+%22value%22%3D%3E%222018-03-26%22%7D%5D%7D%7D&type%5B%5D=&sort=&facet%5B%5D=&facet_mincount=1&filter=%7B%22jsonmodel_type%22%3D%3E%22advanced_query%22%2C+%22query%22%3D%3E%7B%22jsonmodel_type%22%3D%3E%22boolean_query%22%2C+%22op%22%3D%3E%22AND%22%2C+%22subqueries%22%3D%3E%5B%7B%22jsonmodel_type%22%3D%3E%22date_field_query%22%2C+%22negated%22%3D%3Efalse%2C+%22comparator%22%3D%3E%22empty%22%2C+%22field%22%3D%3E%22QSUC205%22%2C+%22value%22%3D%3E%222018-03-26%22%7D%5D%7D%7D&filter_query%5B%5D=&exclude%5B%5D=&hl=BooleanParam&root_record=&dt=&fields%5B%5D="
>
> # auto-generated example
> curl -H 'Content-Type: text/json' -H "X-ArchivesSpace-Session: $SESSION" \
>   "http://localhost:8089/search/repositories" \
>   -d '{
>   "aq": {
>     "jsonmodel_type": "advanced_query",
>     "query": {
>       "jsonmodel_type": "boolean_query",
>       "op": "AND",
>       "subqueries": [
>         {
>           "jsonmodel_type": "date_field_query",
>           "negated": false,
>           "comparator": "empty",
>           "field": "QSUC205",
>           "value": "2018-03-26"
>         }
>       ]
>     }
>   },
>   "facet_mincount": "1",
>   "filter": {
>     "jsonmodel_type": "advanced_query",
>     "query": {
>       "jsonmodel_type": "boolean_query",
>       "op": "AND",
>       "subqueries": [
>         {
>           "jsonmodel_type": "date_field_query",
>           "negated": false,
>           "comparator": "empty",
>           "field": "QSUC205",
>           "value": "2018-03-26"
>         }
>       ]
>     }
>   },
>   "hl": "BooleanParam"
> }'
> ```

### POST リクエスト

#### 既存レコードの更新

既存のレコードを更新する場合は、最初に更新対象のレコードに対して GET リクエストを実行することを推奨します。
これにより、更新するデータが最も正確であることが保証され、以前に存在していたデータが後続の更新に含められなかった場合に、
意図せずそのデータを削除してしまう可能性が低くなります。
元のレコードデータを取得したら、必要に応じて更新し、更新済みデータを含む POST リクエストを実行できます。
更新済みデータは JSON 形式であり、`-d` または `--data` パラメーター、または ArchivesSnake を使用する場合は `json` パラメーターで渡す必要があります。

##### Shell の例

> ```shell
> curl -s -F password="admin" "http://localhost:8089/users/admin/login"
> # Replace "admin" with your password and "http://localhost:8089" with your ASpace API URL followed by
> # "/users/{your_username}/login"
>
> set SESSION="session_id"
> # If using a unix-like shell, replace set with export
>
> curl -H 'Content-Type: text/json' -H "X-ArchivesSpace-Session: $SESSION" \\
> "http://localhost:8089/repositories/:repo_id:/groups/:group_id:" \\
> -d '{"group_code": "test-group_managers",
>        "lock_version": 4,
>        "description": "Test group managers of the Manuscripts repository",
>        "jsonmodel_type": "group",
>        "member_usernames": [
>            "manager", "advance"]}'
> # Replace http://localhost:8089 with your ArchivesSpace API URL, :repo_id: with the repository ID number,
> # :group_id: with the group ID number you want to update, and the data found after -d with the data you want
> # updating the group. Be sure to include "lock_version" and the most recent number for it. You can find the
> # most recent lock_version by submitting a get request, like so: curl -H "X-ArchivesSpace-Session: $SESSION" \
> # "http://localhost:8089/repositories/:repo_id:/groups/:group_id:"
>
> # Output:
> # {"status":"Updated","id":23,"lock_version":5,"stale":null,"uri":"/repositories/2/groups/23","warnings":[]}
> ```

##### Python の例

> ```python
> from asnake.client import ASnakeClient  # import the ArchivesSnake client
> client = ASnakeClient(baseurl="http://localhost:8089", username="admin", password="admin")
> # replace http://localhost:8089 with your ArchivesSpace API URL and admin for your username and password
>
> client.authorize()  # authorizes the client
>
> get_user_group = client.get("repositories/:repo_id:/groups/:group_id:").json()
> # Retrieve the data from the group you are trying to update. Replace :repo_id: with the repository ID number and
> # :group_id: with the group ID number you want to update
>
> get_user_group["member_usernames"].append("advance")
> # An example of how to modify a group record. For a list of all the fields you can update,
> # print(get_user_group). Here we append a new user 'advance' to the list of users associated with this group.
>
> update_user_group = get_user_group
> # Assign the newly updated get_user_group to update_user_group - to help make it clearer to see.
>
> update_status = client.post("repositories/:repo_id:/groups/:group_id:", json=update_user_group)
> # Replace :repo_id: with the repository ID number and :group_id: with the group ID number you want to update
>
> print(update_status.json())
> # Output:
> # {'status': 'Updated', 'id': 48, 'lock_version': 1, 'stale': None, 'uri': '/repositories/2/groups/48',
> # 'warnings': []}
> ```

#### 新しいレコードの作成

新しいレコードを作成する場合は、作成対象のレコードタイプに対して GET リクエストを実行することを推奨します。
この例のレコードは、その特定のレコードタイプに含まれるフィールドを確認するのに役立ちます。
すべてのフィールドが必須というわけではありません。たとえば、`created` フィールドと `modified` フィールドは、
新しいレコードの作成時には不要です。これらのフィールドは自動的に処理されるためです。
一方、`title` および `jsonmodel_type` などは必須です。

既存のレコードを参照用に確認したら、JSON 形式のデータを作成し、POST リクエストを実行します。
新しいレコードは、`-d` または `--data` パラメーター、または ArchivesSnake を使用する場合は `json` パラメーターで渡す必要があります。

##### Shell の例

> ```shell
> # Create a new user group within the SHELL
> curl -s -F password="admin" "http://localhost:8089/users/admin/login"
> # Replace "admin" with your password and "http://localhost:8089" with your ASpace API URL followed by
> # "/users/{your_username}/login"
>
> set SESSION="session_id"
> # If using a unix-like shell, replace set with export
>
> curl -H "X-ArchivesSpace-Session: $SESSION" "http://localhost:8089/repositories/:repo_id:/groups/" \\
> -d '{"group_code": "test-group_managers",
>      "description": "Test group managers of the Manuscripts repository",
>      "jsonmodel_type": "group"}'
> # Replace "http://localhost:8089" with your ASpace API URL, :repo_id: with the repository ID, and
> # the data found in -d with the metadata you want to create the new user group.
>
> # Output
> # {"status":"Created","id":24,"lock_version":0,"stale":null,"uri":"/repositories/2/groups/24","warnings":[]}
> ```

##### Python の例

> ```python
> # Create a new user group using Python and ArchivesSnake
> from asnake.client import ASnakeClient  # import the ArchivesSnake client
>
> client = ASnakeClient(baseurl="http://localhost:8089", username="admin", password="admin")
> # replace http://localhost:8089 with your ArchivesSpace API URL and admin for your username and password
>
> client.authorize()  # authorizes the client
>
> new_group = {
>   "group_code": "test-group_managers",
>   "description": "Test group managers of the Manuscripts repository",
>   "jsonmodel_type": "group",
>   "member_usernames": [
>     "manager"
>   ],
>   "grants_permissions": [
>     "cancel_job",
>     "manage_enumeration_record"]
> }
> # This is a sample user group that exceeds the minimum requirements. The minimum requirements are:
> # jsonmodel_type, description, and group_code. grants_permissions is optional, these values can be looked up in
> # the ASpace database within the permissions table
>
> post_user_group = client.post("repositories/:repo_id:/groups", json=new_group)
> # Replace :repo_id: with the ArchivesSpace repository ID and new_group with the json data to create a new user
> # group
>
> print(post_user_group.json())
> # Output:
> # {'status': 'Created', 'id': 23, 'lock_version': 0, 'stale': None, 'uri': '/repositories/2/groups/23',
> # 'warnings': []}
> ```

### DELETE リクエスト

API を使用した DELETE リクエストは、スタッフインターフェイス内の場合と同様に、レコードを完全に削除します。
注意してください！レコード全体を削除してよいか確認してください。
レコードの一部（たとえば一部の注記やフィールド）を削除する場合は、
[既存レコードの更新](####Updating existing records) を参照してください。

レコードを削除するには、ArchivesSpace が生成したレコードの ID を取得し、SHELL では `DELETE` コマンド、
ArchivesSnake Python ライブラリを使用する場合は `client.delete` を使用します。

##### Shell の例

> ```shell
> # Delete a user group within the SHELL
> curl -s -F password="admin" "http://localhost:8089/users/admin/login"
> # Replace "admin" with your password and "http://localhost:8089" with your ASpace API URL followed by
> # "/users/{your_username}/login"
>
> set SESSION="session_id"
> # If using a unix-like shell, replace set with export
>
> curl -H "X-ArchivesSpace-Session: $SESSION" \\
> -X DELETE "http://localhost:8089/repositories/:repo_id:/groups/:group_id:"
> # Replace "http://localhost:8089" with your ASpace API URL, :repo_id: with the repository ID, and
> # :group_id: with the ID of the group you want to delete (usually found in the URL of the user group when
> # viewing in the staff interface). Deleting is permanent so make sure to test this first!
>
> # Output: {"status":"Deleted","id":47}
> ```

##### Python の例

> ```python
> # Delete a user group from a repository using Python and ArchivesSnake
> from asnake.client import ASnakeClient  # import the ArchivesSnake client
>
> client = ASnakeClient(baseurl="http://localhost:8089", username="admin", password="admin")
> # replace http://localhost:8089 with your ArchivesSpace API URL and admin for your username and password
>
> client.authorize()  # authorizes the client
>
> delete_user_group = client.delete("repositories/:repo_id:/groups/:group_id:")
> # Replace :repo_id: with the ArchivesSpace repository ID and :group_id: with the ArchivesSpace ID of the
> # user group you want to delete. Deleting is permanent so make sure to test this first!
>
> print(delete_user_group.json())
> # Output: {'status': 'Deleted', 'id': 23}
> ```
