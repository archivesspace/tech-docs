---
title: API
description: APIなどを介してバックエンドセッションに接続する際の認証方法と、データの取得および送信に関する一般的なリクエストの例を説明します。
---

:::note
より詳細なドキュメントについては、[API セクション](/api/index)を参照してください。
:::

## 認証

バックエンドに対するほとんどの操作では、適切な権限を持つユーザーとしてログインする必要があります。次のようなリクエストを送信すると：

```
POST /users/admin/login?password=login
```

認証リクエストが検証され、リクエストの JSON レスポンスにセッショントークンが返されます。認証を維持するには、後続のリクエストでこのトークンを `X-ArchivesSpace-Session` ヘッダーに指定します。例：

```
X-ArchivesSpace-Session: 8e921ac9bbe9a4a947eee8a7c5fa8b4c81c51729935860c1adfed60a5e4202cb
```

## CRUD

ArchivesSpace API は、複数の異なる「トップレベル」レコードタイプについて、CRUD 形式の操作を提供します。レコードの操作は、一般的なパターンに従います：

```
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
```
