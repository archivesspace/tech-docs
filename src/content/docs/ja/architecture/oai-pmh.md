---
title: OAI-PMH インターフェイス
description: ArchivesSpace における OAI-PMH の設定方法と、OAI-PMH を使用したデータ収集方法について、サンプルリンクと追加情報を交えて説明します。
---

ArchivesSpace の OAI-PMH レスポンダーを使用すると、設定に基づいて
他のシステムがレコードを収集できます。

デフォルトでは、OAI-PMH インターフェイスはポート 8082 で動作します。サンプルリクエストページは
http://localhost:8082/sample で利用できます。（アクセスするには、AppConfig[:oai_proxy_url]
を適切に設定しておく必要があります。）

このシステムは、GetRecord、Identify、ListIdentifiers、ListMetadataFormats、
ListRecords、ListSets を含む多数の標準 OAI-PMH リクエストに応答します。
非公開および非表示のレコードと要素は、いずれの OAI-PMH 応答にも
含まれません。

一部の応答には、URL パラメータ metadataPrefix が必要です。利用できるメタデータ応答は
5 種類あります。

- EAD -- oai_ead（EAD のリソース）
- Dublin Core -- oai_dc（Dublin Core のアーカイバルオブジェクトおよびリソース）
- extended DCMI Terms -- oai_dcterms（DCMI Metadata Terms形式のアーカイバルオブジェクトおよびリソース）
- MARC -- oai_marc（MARC のアーカイバルオブジェクトおよびリソース）
- MODS -- oai_mods（MODS のアーカイバルオブジェクトおよびリソース）

リソースの EAD 応答と、リソースおよびアーカイバルオブジェクトの MARC 応答には、
組み込みエクスポーターのリソース用マッピングが使用されます。OAI EAD
オプションは `AppConfig[:oai_ead_options]` で設定できます。リソースおよび
アーカイバルオブジェクトの DC、DCMI Terms、MODS 応答には、コミュニティが提案した
マッピングが使用されます。

OAI オプションは、[`AppConfig`](https://docs.archivesspace.org/customization/configuration/#oai-configuration-options) とスタッフインターフェイス（システムメニュー > OAI-PMH 設定の管理）の
両方で設定します。

これらのリクエストには、次のサンプル URL とその他の情報があります。

**GetRecord** – レコード識別子と metadataPrefix が必要です
ArchivesSpace v3.5.1 以前では、OAI 識別子は次の形式です。

`http://localhost:8082/oai?verb=GetRecord&identifier=oai:archivesspace//repositories/2/resources/138&metadataPrefix=oai_ead`

ArchivesSpace v4.0.0 以降では、OAI 識別子は新しい形式になります（識別子の
`oai:archivesspace` 名前空間部分の後にコロンがあることに注意してください）。

`http://localhost:8082/oai?verb=GetRecord&identifier=oai:archivesspace:/repositories/2/resources/138&metadataPrefix=oai_ead`

関連情報: https://github.com/code4lib/ruby-oai/releases/tag/v1.0.0

**Identify**

`http://localhost:8082/oai?verb=Identify`

**ListIdentifiers** – metadataPrefix が必要です

`http://localhost:8082/oai?verb=ListIdentifiers&metadataPrefix=oai_dc`

**ListMetadataFormats**

`http://localhost:8082/oai?verb=ListMetadataFormats`

**ListRecords** – metadataPrefix が必要です

`http://localhost:8082/oai?verb=ListRecords&metadataPrefix=oai_dcterms`

**ListSets**

`http://localhost:8082/oai?verb=ListSets`

セットを指定せずに ArchivesSpace OAI-PMH サーバーから収集すると、
すべてのリポジトリにわたる公開済みレコードが取得されます。

定義済みセットには set パラメータを使用してアクセスできます。セットから
レコードを取得するには、URL に set パラメータと DC metadataPrefix を含めます。たとえば、
"&set=collection&metadataPrefix=oai_dc" のように指定します。これらのセットには、
上記のように設定されたセットに加えて、次の記述レベルのセットがあります。

- Class -- class
- Collection -- collection
- File -- file
- Fonds -- fonds
- Item -- item
- Other_Level -- otherlevel
- Record_Group -- recordgrp
- Series -- series
- Sub-Fonds -- subfonds
- Sub-Group -- subgrp
- Sub-Series -- subseries

記述レベルに基づくセットに加えて、リポジトリコードおよび／または
スポンサーに基づくセットを定義できます。これらの設定は、アプリケーションの
OAI-PMH 設定の管理領域で利用できます。認識されない setSpec は
noRecordsMatch を返すことに注意してください。空の &set= は set 引数なしとして扱われるため、
特定のセットに絞り込まれていないすべてのレコードが返されます。

このインターフェイスは、結果をページ分割するための再開トークンを実装しています。
たとえば、ListRecords リクエストの結果をページ間で移動するには、
次の URL 形式を使用してください。

`http://localhost:8082/oai?verb=ListRecords&metadataPrefix=oai_ead`

再開トークンを使用します。

`http://localhost:8082/oai?verb=ListRecords&resumptionToken=eyJtZXRhZGF0YV9wcmVmaXgiOiJvYWlfZWFkIiwiZnJvbSI6IjE5NzAtMDEtMDEgMDA6MDA6MDAgVVRDIiwidW50aWwiOiIyMDE3LTA3LTA2IDE3OjEwOjQxIFVUQyIsInN0YXRlIjoicHJvZHVjaW5nX3JlY29yZHMiLCJsYXN0X2RlbGV0ZV9pZCI6MCwicmVtYWluaW5nX3R5cGVzIjp7IlJlc291cmNlIjoxfSwiaXNzdWVfdGltZSI6MTQ5OTM2MTA0Mjc0OX0=`

注: 再開トークンを使用する場合は、metadataPrefix を使用しません

ArchivesSpace OAI-PMH サーバーは永続的な削除をサポートしているため、
ハーベスターには、前回収集した時点以降に削除されたレコードが通知されます。

Dublin Core、dcterms、MARC、MODS のフィールド出力から、OAI-PMH 応答内の
混合コンテンツが削除されます（たとえば、DC の description フィールドにマッピングされた
スコープノートには、`<p>`、`<abbr>`、`<address>`、`<archref>`、`<bibref>`、`<blockquote>`、
`<chronlist>`、`<corpname>`、`<date>`、`<emph>`、`<expan>`、`<extptr>`、`<extref>`、
`<famname>`、`<function>`、`<genreform>`、`<geogname>`、`<lb>`、`<linkgrp>`、`<list>`、
`<name>`、`<note>`、`<num>`、`<occupation>`、`<origination>`、`<persname>`、`<ptr>`、`<ref>`、`<repository>`、`<subject>`、`<table>`、`<title>`、`<unitdate>`、`<unittitle>` が含まれません）。

コンポーネントレベルのレコードには、検索手段の上位階層レベルから継承された
データが含まれます。要素の継承は、パブリックユーザーインターフェイス（PUI）に実装されている
組織のシステム設定（config/config.rb ファイルで編集可能）によって
決定されます。

2.7.0 以降では、リソースおよびアーカイバルオブジェクトのエクスポートまたは
OAI-PMH ハーベストで、内部または外部の Archival Resource Keys（ARK）を
使用するオプションがあります。
