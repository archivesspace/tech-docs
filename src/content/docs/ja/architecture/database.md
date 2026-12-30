---
title: データベース
description: メインレコード、補助レコード、サブレコード、関連、列挙、ユーザー設定・権限、ジョブ、システムの各テーブルを分類し、各テーブルのフィールドについても説明します。
---

ArchivesSpace データベースには、ArchivesSpace インスタンス内で作成されたすべてのデータが保存されます。このドキュメントの他の節で説明しているように、バックエンドコード、特にモデル層と `ASModel_crud.rb` ファイルでは、基盤となるデータとシステムの他のコンポーネント間でやり取りされる JSON オブジェクトを結び付けるために `Sequel` データベースツールキットを使用します。

多くの場合、データベースを直接照会することが、ArchivesSpace からデータを取得するための最も効率的かつ強力な方法です。また、生の SQL クエリを使用して、スタッフインターフェイスでユーザーが実行できるカスタムレポートを作成することもできます。カスタムレポートの作成について詳しくは、このドキュメントの[カスタムレポート](/customization/reports)の節を参照してください。

<!-- .See this [plugin](link-to-plugin) for an example. Also  -->

本番環境では、同梱のデモデータベースではなく MySQL を使用して ArchivesSpace を実行することを推奨します。ArchivesSpace を MySQL で実行するための設定手順は[こちら](/provisioning/mysql)にあります。

この節の例は MySQL 用に記載されています。MySQL のクエリ構文や機能に不慣れな方には、インターネット上に多数の無料チュートリアルがあります。

**注**：以下のドキュメントは、データベーススキーマバージョン 129、アプリケーションバージョン 2.7.1 を対象としています。

## データベースの概要

ArchivesSpace データベーススキーマと、システムの他の部分で使用される JSONModel オブジェクトへの対応は、`common/schemas` および `backend/models` ディレクトリ内のファイルで定義されています。データベース自体は、`scripts` ディレクトリ内の `setup-database` スクリプトによって作成されます。このスクリプトは、`common/db/migrations` ディレクトリ内のマイグレーションを実行します。

ArchivesSpace データベースのテーブルは、いくつかの一般的なカテゴリに分類できます。

- [データベースの概要](#database-overview)
- [メインレコードテーブル](#main-record-tables)
- [補助レコードテーブル](#supporting-record-tables)
- [サブレコードテーブル](#subrecord-tables)
- [関連テーブル](#relationship-tables)
- [列挙](#enumerations)
- [ユーザー、設定、権限テーブル](#user-setting-and-permission-tables)
- [ジョブテーブル](#job-tables)
- [システムテーブル](#system-tables)
- [親子関係と順序付け](#parent-child-relationships-and-sequencing)
  - [リポジトリスコープのレコード](#repository-scoped-records)
  - [親子関係](#parentchild-relationships)
  - [順序付け](#sequencing)
- [ブール型フィールド](#boolean-fields)
- [読み取り専用フィールド](#read-only-fields)

ArchivesSpace インスタンスのすべてのテーブルと列を表示する方法の一つとして、MySQL クライアントで次のクエリを実行します。

```sql
SELECT TABLE_SCHEMA
	, TABLE_NAME
	, COLUMN_NAME
	, ORDINAL_POSITION
	, IS_NULLABLE
	, COLUMN_TYPE
	, COLUMN_KEY
FROM INFORMATION_SCHEMA.COLUMNS
#change the following value to whatever your database is named
WHERE TABLE_SCHEMA Like 'archivesspace'
```

さらに、ArchivesSpace 開発チームおよび ArchivesSpace User Advisory Council Reports チームのメンバーにより、[ArchivesSpace データ辞書](https://github.com/archivesspace/data-dictionary-initial)の BETA版が作成されています。

## メインレコードテーブル

これらのテーブルには、ArchivesSpace の主要なレコードタイプに関するデータが保存されています。メインレコードタイプは、データベース識別子／主キーに対応する独自の永続 URI を持ち、スタッフインターフェイス、パブリックインターフェイス、API を介して参照できるという点でサブレコードと区別されます。また、システム内でユーザーが操作する主要な記述レコードタイプであるという点で、補助レコードとも区別されます。

アーカイバルオブジェクトを除くこれらのレコードはすべて、他のレコードから独立して作成できます。アーカイバルオブジェクトレコードはより大きなエンティティの構成要素を表すため、ルート親としてリソースレコードを持つ必要があります。データベースにおける階層関係の表現について詳しくは、[親子関係](#parent-child-relationships-and-sequencing)の節を参照してください。

いくつかの共通フィールドが複数のメインレコードテーブルに含まれています。これらの類似フィールドは、`common/schemas` ディレクトリ内の親スキーマで定義されています。

| 列名                                            | テーブル                                                                                  |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `title`                                         | `accession`, `archival_object`, `digital_object`, `digital_object_component`, `resource` |
| `identifier`/`component_id`/`digital_object_id` | `accession`, `resource`/`archival_object`, `digital_object_component`/`digital_object`   |
| `other_level`                                   | `archival_object`, `resource`                                                            |
| `repository_processing_note`                    | `archival_object`, `resource`                                                            |

<!-- Booleans -->

すべてのメインレコードには、レコードがパブリックユーザーインターフェイスで公開されているか、スタッフインターフェイスで抑制されているか、または何らかの適用可能な制限があるかを示すブール値（`0` または `1`）を保存するフィールドが含まれています。ただし、`repository` テーブルには制限用のブール値はありませんが、`hidden` ブール値があります。`accession` テーブルには、制限に関連する複数のブール値があります。ブール型フィールドの詳細については、以下の節を参照してください。

バージョン 2.6.0 以降、メインレコードテーブル（および一部の補助レコード。後述）には、Archival Resource Key（ARK）および人間が読める URL（slug）に関するデータを保持するフィールドも含まれています。

| 列名               | テーブル                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| `slug`             | `accession`, `archival_object`, `digital_object`, `digital_object_component`, `repository`, `resource` |
| `external_ark_url` | `archival_object`, `resource`                                                                          |

これらのテーブルとすべての他のテーブルには、列挙値と、制御値を保存する `enumeration_value` テーブル内のデータベース識別子に対応する外部キーも保存されています。詳細は後述の列挙の節を参照してください。

メインレコードまたは補助レコードに関連するすべてのサブレコードデータタイプ（日付、数量、インスタンスなど）は、専用のテーブルに保存され、サブレコードテーブル内の外部キー参照によってメインレコードまたは補助レコードに関連付けられます。詳細は後述のサブレコードの節を参照してください。

メインレコードテーブル内の残りのデータはテキストであり、各テーブル固有です。

| TABLE_NAME                 | COLUMN_NAME                     | IS_NULLABLE | COLUMN_TYPE  | COLUMN_KEY |
| -------------------------- | ------------------------------- | ----------- | ------------ | ---------- |
| `accession`                | `content_description`           | YES         | text         |            |
| `accession`                | `condition_description`         | YES         | text         |            |
| `accession`                | `disposition`                   | YES         | text         |            |
| `accession`                | `inventory`                     | YES         | text         |            |
| `accession`                | `provenance`                    | YES         | text         |            |
| `accession`                | `general_note`                  | YES         | text         |            |
| `accession`                | `accession_date`                | YES         | date         |            |
| `accession`                | `retention_rule`                | YES         | text         |            |
| `accession`                | `access_restrictions_note`      | YES         | text         |            |
| `accession`                | `use_restrictions_note`         | YES         | text         |            |
| `archival_object`          | `ref_id`                        | NO          | varchar(255) | MUL        |
| `digital_object_component` | `label`                         | YES         | varchar(255) |            |
| `repository`               | `repo_code`                     | NO          | varchar(255) | UNI        |
| `repository`               | `name`                          | NO          | varchar(255) |            |
| `repository`               | `org_code`                      | YES         | varchar(255) |            |
| `repository`               | `parent_institution_name`       | YES         | varchar(255) |            |
| `repository`               | `url`                           | YES         | varchar(255) |            |
| `repository`               | `image_url`                     | YES         | varchar(255) |            |
| `repository`               | `contact_persons`               | YES         | text         |            |
| `repository`               | `description`                   | YES         | text         |            |
| `repository`               | `oai_is_disabled`               | YES         | int          |            |
| `repository`               | `oai_sets_available`            | YES         | text         |            |
| `resource`                 | `ead_id`                        | YES         | varchar(255) |            |
| `resource`                 | `ead_location`                  | YES         | varchar(255) |            |
| `resource`                 | `finding_aid_title`             | YES         | text         |            |
| `resource`                 | `finding_aid_filing_title`      | YES         | text         |            |
| `resource`                 | `finding_aid_date`              | YES         | varchar(255) |            |
| `resource`                 | `finding_aid_author`            | YES         | text         |            |
| `resource`                 | `finding_aid_language_note`     | YES         | varchar(255) |            |
| `resource`                 | `finding_aid_sponsor`           | YES         | text         |            |
| `resource`                 | `finding_aid_edition_statement` | YES         | text         |            |
| `resource`                 | `finding_aid_series_statement`  | YES         | text         |            |
| `resource`                 | `finding_aid_note`              | YES         | text         |            |
| `resource`                 | `finding_aid_subtitle`          | YES         | text         |            |

<!-- おそらく最上位コンテナをここに置くか、デジタルオブジェクトを補助レコードに置くべき -->

## 補助レコードテーブル

上記のメインレコードタイプと同様に、補助レコードも他のレコードから独立して作成でき、独自の URI を介してスタッフインターフェイスと API から参照できます。ただし、それらは主にメインレコードタイプ（場合によっては他の補助レコードタイプ）との多対多の関連によって意味を持ちます。通常、これらのレコードは主要レコードタイプに関する追加情報を提供するか、主要レコードタイプを補強します。いくつかの補助レコードタイプ（たとえば `term` テーブル内のレコード）は、他の補助レコードタイプを補強するために使用されます。

| 補助モジュールテーブル            | リンク先                                            |
| --------------------------------- | --------------------------------------------------- |
| `agent_corporate_entity`          |
| `agent_family`                    |
| `agent_person`                    |
| `agent_software`                  |
| `assessment`                      |
| `classification`                  | `accession`, `resource`                             |
| `classification_term`             | `classification`, `accession`, `resource`           |
| `container_profile`               | `top_container`                                     |
| `event`                           |
| `location`                        |
| `location_profile`                | `location`                                          |
| `subject`                         | `resource`, `archival_object`                       |
| `term`                            | `subject`                                           |
| `top_container`                   |
| `vocabulary`                      | `subject`, `term`                                   |
| `assessment_attribute_definition` | `assessment_attribute`, `assessment_attribute_note` |

<!-- is this the appropriate place for the assessment attribute def? Vocabulary? -->

## サブレコードテーブル

<!-- link to ### Nested records section of the backend readme -->

サブレコードはメインレコードまたは補助レコードに関連付ける必要があり、独立して作成することはできません。そのため、サブレコードには独自の URI がなく、関連付けられているトップレベルレコードを取得することで API からのみアクセスできます。スタッフインターフェイスでは、これらのレコードはメインレコードまたは補助レコードの表示画面に埋め込まれています。APIでは、サブレコードデータはメインレコードまたは補助レコード内の配列に含まれています。

各サブレコードタイプには専用のデータベーステーブルがあります。サブレコードタイプ固有のデータに加えて、これらのテーブルにはメインレコードまたは補助レコードのデータベース識別子を保持する外部キー列も含まれています。サブレコードテーブルの外部キーフィールドのいずれかには値が必要です。サブレコードの中には、別のサブレコードを親に持つものがあります（たとえば、`sub_container` サブレコードは外部キー列として `instance_id` を持ちます）。

サブレコードと親レコードは一対多の関係にあるため、レコードの `id` がサブレコードテーブル内に複数回出現することがあります（たとえば、リソースレコードに 2 つの日付が関連付けられている場合）。

サブレコード自体が変更されたかどうかにかかわらず、関連付けられているメインレコードまたは補助レコードが保存されるたびに、サブレコードは削除されて再作成される点に注意する必要があります。つまり、保存するたびにデータベース識別子が削除されて再割り当てされます。

| サブレコードテーブル        | 外部キー                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent_contact`             | `agent_person_id`, `agent_family_id`, `agent_corporate_entity_id`, `agent_software_id`                                                                                                                                                                                                                                                       |
| `date`                      | `accession_id`, `deaccession_id`, `archival_object_id`, `resource_id`, `event_id`, `digital_object_id`, `digital_object_component_id`, `related_agents_rlshp_id`, `agent_person_id`, `agent_family_id`, `agent_corporate_entity_id`, `agent_software_id`, `name_person_id`, `name_family_id`, `name_corporate_entity_id`, `name_software_id` |
| `extent`                    | `accession_id`, `deaccession_id`, `archival_object_id`, `resource_id`, `digital_object_id`, `digital_object_component_id`                                                                                                                                                                                                                    |
| `external_document`         | `accession_id`, `archival_object_id`, `resource_id`, `subject_id`, `agent_person_id`, `agent_family_id`, `agent_corporate_entity_id`, `agent_software_id`, `rights_statement_id`, `digital_object_id`, `digital_object_component_id`, `event_id`                                                                                             |
| `external_id`               | `subject_id`, `accession_id`, `archival_object_id`, `collection_management_id`, `digital_object_id`, `digital_object_component_id`, `event_id`, `location_id`, `resource_id`                                                                                                                                                                 |
| `file_version`              | `digital_object_id`, `digital_object_component_id`                                                                                                                                                                                                                                                                                           |
| `instance`                  | `resource_id`, `archival_object_id`, `accession_id`                                                                                                                                                                                                                                                                                          |
| `name_authority_id`         | `name_person_id`, `name_family_id`, `name_software_id`, `name_corporate_entity_id`                                                                                                                                                                                                                                                           |
| `name_corporate_entity`     | `agent_corporate_entity_id`                                                                                                                                                                                                                                                                                                                  |
| `name_family`               | `agent_family_id`                                                                                                                                                                                                                                                                                                                            |
| `name_person`               | `agent_person_id`                                                                                                                                                                                                                                                                                                                            |
| `name_software`             | `agent_software_id`                                                                                                                                                                                                                                                                                                                          |
| `note`                      | `resource_id`, `archival_object_id`, `digital_object_id`, `digital_object_component_id`, `agent_person_id`, `agent_corporate_entity_id`, `agent_family_id`, `agent_software_id`, `rights_statement_act_id`, `rights_statement_id`                                                                                                            |
| `note_persistent_id`        | `note_id`, `parent_id`                                                                                                                                                                                                                                                                                                                       |
| `revision_statement`        | `resource_id`                                                                                                                                                                                                                                                                                                                                |
| `rights_restriction`        | `resource_id`, `archival_object_id`                                                                                                                                                                                                                                                                                                          |
| `rights_restriction_type`   | `rights_restriction_id`                                                                                                                                                                                                                                                                                                                      |
| `rights_statement`          | `accession_id`, `archival_object_id`, `resource_id`, `digital_object_id`, `digital_object_component_id`, `repo_id`                                                                                                                                                                                                                           |
| `rights_statement_act`      | `rights_statement_id`                                                                                                                                                                                                                                                                                                                        |
| `sub_container`             | `instance_id`                                                                                                                                                                                                                                                                                                                                |
| `telephone`                 | `agent_contact_id`                                                                                                                                                                                                                                                                                                                           |
| `user_defined`              | `accession_id`, `resource_id`, `digital_object_id`                                                                                                                                                                                                                                                                                           |
| `ark_name`                  | `archival_object_id`, `resource_id`                                                                                                                                                                                                                                                                                                          |
| `assessment_attribute_note` | `assessment_id`                                                                                                                                                                                                                                                                                                                              |
| `assessment_attribute`      | `assessment_id`                                                                                                                                                                                                                                                                                                                              |
| `lang_material`             | `archival_object_id`, `resource_id`, `digital_object_id`, `digital_object_component_id`                                                                                                                                                                                                                                                      |
| `language_and_script`       | `lang_material_id`                                                                                                                                                                                                                                                                                                                           |
| `collection_management`     | `accession_id`, `resource_id`, `digital_object_id`                                                                                                                                                                                                                                                                                           |
| `location_function`         | `location_id`                                                                                                                                                                                                                                                                                                                                |

<!-- appropriate place for collection management and deaccession stuff? what about location function? all the rights statement stuff? Is there a specific thing that defines a subrecord as a subrecord? -->

## 関連テーブル

これらのテーブルは、メインレコードと補助レコードをリンクするために存在します。サブレコードテーブルとは異なり、補助レコードテーブルにはメインレコードテーブルにリンクする外部キーが含まれないため、関連テーブルが必要になります。

ほとんどの関連テーブルの名前には `_rlshp` 接尾辞があります。通常、リンク先テーブルの主キーだけが含まれますが、一部のテーブルには 2 つのレコードタイプ間の関連固有のフィールドが含まれています。

| 関連／リンクテーブル                | リンク先テーブル                                                                                                                                                                                                                                                                                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `assessment_reviewer_rlshp`         | `assessment` から `agent_person` へ                                                                                                                                                                                                                                                                                                                          |
| `assessment_rlshp`                  | `assessment` から `accession`、`archival_object`、`resource`、または `digital_object` へ                                                                                                                                                                                                                                                                       |
| `classification_creator_rlshp`      | `classification` から `agent_person`、`agent_family`、`agent_corporate_entity`、または `agent_software` へ                                                                                                                                                                                                                                                  |
| `classification_rlshp`              | `classification` または `classification_term` から `resource` または `accession` へ                                                                                                                                                                                                                                                                             |
| `classification_term_creator_rlshp` | `classification_term` から `agent_person`、`agent_family`、`agent_corporate_entity`、または `agent_software` へ                                                                                                                                                                                                                                             |
| `event_link_rlshp`                  | `event` から `accession`、`resource`、`archival_object`、`digital_object`、`digital_object_component`、`agent_person`、`agent_family`、`agent_corporate_entity`、`agent_software`、または `top_container` へ。`role_id` テーブルも含まれ、`enumeration_value` テーブルと結合してイベントの役割（source、outcome、transfer、context）を取得できます |
| `instance_do_link_rlshp`            | `digital_object` から `instance` へ                                                                                                                                                                                                                                                                                                                          |
| `linked_agents_rlshp`               | `agent_person`、`agent_software`、`agent_family`、または `agent_corporate_entity` から `accession`、`archival_object`、`digital_object`、`digital_object_component`、`event`、または `resource` へ。`role_id` テーブルと `relator_id` テーブルも含まれ、`enumeration_value` テーブルと結合できます |
| `location_profile_rlshp`            | `location` から `location_profile` へ                                                                                                                                                                                                                                                                                                                        |
| `owner_repo_rlshp`                  | `location` から `repository` へ                                                                                                                                                                                                                                                                                                                              |
| `related_accession_rlshp`           | `accession` テーブル内の行を別の `accession` テーブル内の行にリンクします。また、`relator` および関連タイプのフィールドを含みます。                                                                                                                                                                                                                           |
| `related_agents_rlshp`              | `agent_person`、`agent_corporate_entity`、`agent_software`、または `agent_family` を他のエージェントテーブルまたは同じエージェントテーブル内の 2 行にリンクします。また、`relator`、`description`、および関連タイプのフィールドを含みます。                                                                                                            |
| `spawned_rlshp`                     | `accession` から `resource` へ。リソースが accession レコードから生成されていない場合でも、リンクされたすべての accession データを含みます。                                                                                                                                                                                                                  |
| `subject_rlshp`                     | `subject` から `accession`、`archival_object`、`resource`、`digital_object`、または `digital_object_component` へ                                                                                                                                                                                                                                            |
| `surveyed_by_rlshp`                 | `assessment` から `agent_person` へ                                                                                                                                                                                                                                                                                                                          |
| `top_container_housed_at_rlshp`     | `top_container` から `location` へ。`start_date`、`end_date`、`status`、および自由形式テキストの `note` のフィールドも含みます。                                                                                                                                                                                                                            |
| `top_container_link_rlshp`          | `top_container` から `sub_container` へ                                                                                                                                                                                                                                                                                                                      |
| `top_container_profile_rlshp`       | `top_container` から `container_profile` へ                                                                                                                                                                                                                                                                                                                  |
| `subject_term`                      | `subject` から `term` へ                                                                                                                                                                                                                                                                                                                                      |
| `linked_agent_term`                 | `linked_agents_rlshp` から `term` へ                                                                                                                                                                                                                                                                                                                         |

<!-- is the assessment definition thing a linking table - it pretty much only has foreign keys

Same question about one of the rights restriction tables - can't remember which one right now.
 -->

目的の結果を得るためにどの関連テーブルを使用すべきかは必ずしも明白ではありません。たとえば、特定のリソースレコードのボックス一覧を取得するには、MySQL エディターに次のクエリを入力します。

```sql
SELECT DISTINCT 	CONCAT('/repositories/', resource.repo_id, '/resources/', resource.id) as resource_uri
	, resource.identifier
	, resource.title
	, tc.barcode as barcode
	, tc.indicator as box_number
FROM sub_container sc
JOIN top_container_link_rlshp tclr on tclr.sub_container_id = sc.id
JOIN top_container tc on tclr.top_container_id = tc.id
JOIN instance on sc.instance_id = instance.id
JOIN archival_object ao on instance.archival_object_id = ao.id
JOIN resource on ao.root_record_id = resource.id
#change to your desired resource id
WHERE resource.id = 4556
```

目的の結果を取得するために多数の関連テーブルを結合する必要がある場合があります。たとえば、特定のリソースレコードのすべてのボックスとフォルダーを、コンテナプロファイルとロケーションを含めて取得するには、MySQL エディターに次のクエリを入力します。

```sql
SELECT CONCAT('/repositories/', tc.repo_id, '/top_containers/', tc.id) as tc_uri
	, CONCAT('/repositories/', resource.repo_id, '/resources/', resource.id) as resource_uri
	, CONCAT('/repositories/', resource.repo_id) as repo_uri
	, CONCAT('/repositories/', ao.repo_id, '/archival_objects/', ao.id) as ao_uri
	, resource.identifier AS resource_identifier
	, resource.title AS resource_title
  , ao.display_string AS ao_title
  , ev2.value AS level
  , tc.barcode AS barcode
	, cp.name AS container_profile
	, tc.indicator AS container_num
  , ev.value AS sc_type
  , sc.indicator_2 AS sc_num
from sub_container sc
JOIN top_container_link_rlshp tclr on tclr.sub_container_id = sc.id
JOIN top_container tc on tclr.top_container_id = tc.id
LEFT JOIN top_container_profile_rlshp tcpr on tcpr.top_container_id = tc.id
LEFT JOIN container_profile cp on cp.id = tcpr.container_profile_id
LEFT JOIN top_container_housed_at_rlshp tchar on tchar.top_container_id = tc.id
JOIN instance on sc.instance_id = instance.id
JOIN archival_object ao on instance.archival_object_id = ao.id
JOIN resource on ao.root_record_id = resource.id
LEFT JOIN enumeration_value ev on ev.id = sc.type_2_id
LEFT JOIN enumeration_value ev2 on ev2.id = ao.level_id
#change to your desired resource id
WHERE resource.id = 4223

```

 <!-- Mention the CONCAT function for creating URIs -->

## 列挙

アプリケーションで使用されるすべての制御値（ツールチップ、フロントエンド／パブリック表示値、および一部の補助レコードテーブルに保存される値を除く）は、`enumeration_values` というテーブルに保存されます。制御値は、さまざまな親列挙（個別の制御値リストの集合と考えられる）に編成され、異なるレコードタイプおよびサブレコードタイプで使用されます。親列挙データは `enumeration` テーブルに保存され、`enumeration_value` テーブルの `enumeration_id` フィールド内の外部キーで関連付けられます。レコードテーブルおよびサブレコードテーブルでは、列挙値はさまざまな外部キー列に外部キーとして表示され、通常は `_id` 接尾辞で識別されます。

ArchivesSpaceには標準の制御値セットが用意されていますが、これらの大部分はエンドユーザーがスタッフインターフェイスと API を介して変更できます。ただし、`enumeration_value` テーブル内の一部の値は読み取り専用で、アプリケーションの各部分（さまざまな注記タイプなど）で使用される用語とデータ型を定義します。

列挙 ID は、さまざまなデータベーステーブルの外部キーとして表示されます。

| table_name                 | column_name                        | enumeration_name                                   |
| -------------------------- | ---------------------------------- | -------------------------------------------------- |
| `accession`                | `acquisition_type_id`              | accession_acquisition_type                         |
| `accession`                | `resource_type_id`                 | accession_resource_type                            |
| `agent_contact`            | `salutation_id`                    | agent_contact_salutation                           |
| `archival_object`          | `level_id`                         | archival_record_level                              |
| `collection_management`    | `processing_priority_id`           | collection_management_processing_priority          |
| `collection_management`    | `processing_status_id`             | collection_management_processing_status            |
| `collection_management`    | `processing_total_extent_type_id`  | extent_extent_type_id                              |
| `container_profile`        | `dimension_units_id`               | dimension_units                                    |
| `date`                     | `calendar_id`                      | date_calendar                                      |
| `date`                     | `certainty_id`                     | date_certainty                                     |
| `date`                     | `date_type_id`                     | date_type                                          |
| `date`                     | `era_id`                           | date_era                                           |
| `date`                     | `label_id`                         | date_label                                         |
| `deaccession`              | `scope_id`                         | deaccession_scope                                  |
| `digital_object`           | `digital_oject_type_id`            | digital_object_digital_object_type                 |
| `digital_object`           | `level_id`                         | digital_object_level                               |
| `event`                    | `event_type_id`                    | event_event_type                                   |
| `event`                    | `outcome_id`                       | event_outcome                                      |
| `extent`                   | `extent_type_id`                   | extent_extent_type                                 |
| `extent`                   | `portion_id`                       | extent_portion                                     |
| `external_document`        | `identifier_type_id`               | rights_statement_external_document_identifier_type |
| `file_version`             | `checksum_method_id`               | file_version_checksum_methods                      |
| `file_version`             | `file_format_name_id`              | file_version_file_format_name                      |
| `file_version`             | `use_statement_id`                 | file_version_use_statement                         |
| `file_version`             | `xlink_actuate_attribute_id`       | file_version_xlink_actuate_attribute               |
| `file_version`             | `xlink_show_attribute_id`          | file_version_xlink_show_attribute                  |
| `instance`                 | `instance_type_id`                 | instance_instance_type                             |
| `language_and_script`      | `language_id`                      |
| `language_and_script`      | `script_id`                        |
| `location`                 | `temporary_id`                     | location_temporary                                 |
| `location_function`        | `location_function_type_id`        | location_function_type                             |
| `location_profile`         | `dimension_units_id`               | dimension_units                                    |
| `name_corporate_entity`    | `rules_id`                         | name_rule                                          |
| `name_corporate_entity`    | `source_id`                        | name_source                                        |
| `name_family`              | `rules_id`                         | name_rule                                          |
| `name_family`              | `source_id`                        | name_source                                        |
| `name_person`              | `name_order_id`                    | name_person_name_order                             |
| `name_person`              | `rules_id`                         | name_rule                                          |
| `name_person`              | `source_id`                        | name_source                                        |
| `name_software`            | `rules_id`                         | name_rule                                          |
| `name_software`            | `source_id`                        | name_source                                        |
| `repository`               | `country_id`                       | country_iso_3166                                   |
| `resource`                 | `finding_aid_description_rules_id` | resource_finding_aid_description_rules             |
| `resource`                 | `finding_aid_language_id`          |
| `resource`                 | `finding_aid_script_id`            |
| `resource`                 | `finding_aid_status_id`            | resource_finding_aid_status                        |
| `resource`                 | `level_id`                         | archival_record_level                              |
| `resource`                 | `resource_type_id`                 | resource_resource_type                             |
| `rights_restriction_type`  | `restriction_type_id`              | restriction_type                                   |
| `rights_statement`         | `jurisdiction_id`                  |
| `rights_statement`         | `other_rights_basis_id`            | rights_statement_other_rights_basis                |
| `rights_statement`         | `rights_type_id`                   | rights_statement_rights_type                       |
| `rights_statement`         | `status_id`                        |
| `rights_statement_act`     | `act_type_id`                      | rights_statement_act_type                          |
| `rights_statement_act`     | `restriction_id`                   | rights_statement_act_restriction                   |
| `rights_statement_pre_088` | `ip_status_id`                     | rights_statement_ip_status                         |
| `rights_statement_pre_088` | `jurisdiction_id`                  |
| `rights_statement_pre_088` | `rights_type_id`                   | rights_statement_rights_type                       |
| `sub_container`            | `type_2_id`                        | container_type                                     |
| `sub_container`            | `type_3_id`                        | container_type                                     |
| `subject`                  | `source_id`                        | subject_source                                     |
| `telephone`                | `number_type_id`                   | telephone_number_type                              |
| `term`                     | `term_type_id`                     | subject_term_type                                  |
| `top_container`            | `type_id`                          | container_type                                     |

<!-- need to add some rlshp tables which have enums -->

レコードテーブルおよびサブレコードテーブルに表示される列挙 ID を変換するには、`enumeration_value` テーブルを結合します。変換する値が複数ある場合はテーブルを複数回結合できますが、その場合は各テーブルに別名を使用する必要があります。例：

```sql
SELECT CONCAT('/repositories/', ao.repo_id, '/archival_objects/', ao.id) as ao_uri
  , ao.display_string as ao_title
  , date.begin
  , date.end
  , ev.value as date_label
  , ev2.value as date_type
  , ev3.value as date_calendar
FROM archival_object ao
LEFT JOIN date on date.archival_object_id = ao.id
LEFT JOIN enumeration_value ev on ev.id = date.label_id
LEFT JOIN enumeration_value ev2 on ev2.id = date.date_type_id
LEFT JOIN enumeration_value ev3 on ev3.id = date.calendar_id
```

**注**：`container_profile`、`location_profile`、`assessment_attribute_definition` レコードは、システムの他の部分から参照される制御値を保存するという点で `enumeration_value` テーブル内のレコードと似ています。ただし、それらは独自のテーブルを持ち、独自の URI を介して参照できる点で異なります。

## ユーザー、設定、権限テーブル

これらのテーブルには、ユーザーと権限の情報、ユーザー／リポジトリ／グローバルの設定、および RDE とカスタムレポートテンプレートが保存されています。

| テーブル名               | 説明                                                    |
| ------------------------ | ------------------------------------------------------- |
| `custom_report_template` | カスタムレポートテンプレート                            |
| `default_values`         | デフォルト値の設定                                      |
| `group`                  | 各リポジトリで作成された権限グループに関するデータ      |
| `group_permission`       | 権限テーブルをグループテーブルにリンクする              |
| `group_user`             | グループテーブルをユーザーテーブルにリンクする          |
| `oai_config`             | OAI-PMH ハーベスト用の設定データ                        |
| `permission`             | ユーザーに割り当てられるすべての権限タイプ              |
| `preference`             | ユーザー設定データ                                      |
| `rde_template`           | RDE テンプレート                                        |
| `required_fields`        | リポジトリで定義された必須フィールドを含む              |
| `user`                   | ユーザーデータ                                          |

## ジョブテーブル

これらのテーブルには、インポートを含むバックグラウンドジョブに関連するデータが保存されています。

| テーブル名            | 説明                                                       |
| --------------------- | ---------------------------------------------------------- |
| `job`                 | ArchivesSpace インスタンスで実行されたすべてのジョブ       |
| `job_created_record`  | バックグラウンドジョブによって作成されたレコード           |
| `job_input_file`      | バックグラウンドジョブで使用された入力ファイルに関するデータ |
| `job_modified_record` | バックグラウンドジョブによって変更されたレコード           |

## システムテーブル

これらのテーブルには、データベースに対して行われた操作（編集や削除など）、システムイベント、セッションおよび認証データ、データベース情報が記録されます。通常、これらのテーブルは他のテーブルから参照されません。

| テーブル名        | 説明                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `active_edit`     | ユーザーが現在編集中のレコード。読み取り専用システムテーブル                                     |
| `auth_db`         | ユーザーの認証データ。読み取り専用システムテーブル                                               |
| `deleted_records` | 過去 24 時間に削除されたレコード。読み取り専用システムテーブル                                  |
| `notification`    | 通知ストリーム。読み取り専用システムテーブル                                                      |
| `schema_info`     | データベーススキーマバージョンを含む。読み取り専用システムテーブル                                |
| `sequence`        | 値はアーカイバルオブジェクトの子の数から 1 を引いたもの。読み取り専用システムテーブル             |
| `session`         | 最近のセッションデータ。読み取り専用システムテーブル                                              |
| `system_event`    | システムイベントデータ。読み取り専用システムテーブル                                              |

<!--  these are subrecords -->
<!-- | subnote_metadata |
| rights_statement_pre_088  | -->

## 親子関係と順序付け

### リポジトリスコープのレコード

多くのメインレコードおよび補助レコードは、特定のリポジトリをスコープとして持ちます。これらのテーブルでは、親リポジトリは `repository` テーブル内のデータベース識別子に対応する外部キーによって識別されます。

| 列名        | 説明                                     | 例      | 使用箇所                                                                                                                                                                                                                                                                                                                       |
| ----------- | ---------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `repo_id`   | 親リポジトリのデータベース ID            | `12`    | `accession`, `archival_object`, `assessment`, `assessment_attribute_definition`, `classification`, `classification_term`, `custom_report_template`, `default_values`, `digital_object`, `digital_object_component`, `event`, `group`, `job`, `preference`, `required_fields`, `resource`, `rights_statement`, `top_container` |

### 親子関係

他のレコード間の階層関係も外部キーで表されます。

| 列名             | 説明                                                                                                                                                                                                                                     | 例                                                        | 主キーとなるテーブル                                                                                                 | 使用箇所                                                                                   |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `root_record_id` | ルート親レコードのデータベース ID                                                                                                                                                                                                       | `4566`                                                    | `resource`, `digital_object`, `classification`                                                                       | `archival_object`, `digital_object_component`, `classification_term`                       |
| `parent_id`      | 直近の親レコードのデータベース ID。子レコードと同じタイプの親レコード（たとえば、2 つのアーカイバルオブジェクトレコード）を識別するために使用します。唯一の親がルートレコードの場合、値は NULL になります。 | `1748121`                                                 | `archival_object`, `classification_term`, `digital_object_component`                                                 | `archival_object`, `classification_term`, `digital_object_component`, `note_persistent_id` |
| `parent_name`    | 直近の親レコードのデータベース ID または URI、およびレコードタイプ                                                                                                                                                                      | `144@archival_object`, `root@/repositories/2/resources/2` | `resource`, `archival_object`, `classification`, `classification_term`, `digital_object`, `digital_object_component` | `archival_object`, `classification_term`, `digital_object_component`                       |

MySQL 8 以降では、次のクエリを実行することで、アーカイバルオブジェクトのすべての親（またはリソースにリンクされたすべてのアーカイバルオブジェクト）を再帰的に取得できます。

```sql
WITH RECURSIVE ao_path AS
  (SELECT ao1.id
    , ao1.display_string
    , ao1.component_id
    , ao1.parent_id
    , ev.value as `ao_level`
    , 1 as level
   FROM archival_object ao1
   LEFT JOIN enumeration_value ev on ev.id = ao1.level_id
   WHERE ao1.id = <your ao id>
   <!-- to get all trees for a resource change to: WHERE ao1.root_record_id = <your root_record_id> -->
   UNION ALL
   SELECT ao2.id
    , ao2.display_string
    , ao2.component_id
    , ao2.parent_id
    , ev.value as `ao_level`
    , ao_path.level + 1 as level
   FROM ao_path
   JOIN archival_object ao2 on ao_path.parent_id = ao2.id
   LEFT JOIN enumeration_value ev on ev.id = ao2.level_id)
   SELECT GROUP_CONCAT(CONCAT(display_string, ' ', ' (', CONCAT(UPPER(SUBSTRING(ao_level,1,1)),LOWER(SUBSTRING(ao_level,2))), ' ', IF(component_id is not NULL, CAST(component_id as CHAR), "N/A"), ')') ORDER BY level DESC SEPARATOR ' > ') as tree
   FROM ao_path;

```

すべての子を取得する（MySQL 8+）：

親と子の両方を取得する（MySQL 8+）：

MySQL 5.7 以下でレコードのすべての親を取得するには、次のクエリを実行します。

```sql
SELECT (SELECT GROUP_CONCAT(CONCAT(display_string, ' (', ao_level, ')') SEPARATOR ' < ') as parent_path
		FROM (SELECT T2.display_string as display_string
					, ev.value as ao_level
			  FROM (SELECT @r AS _id
						, @p := @r AS previous
						, (SELECT @r := parent_id FROM archival_object WHERE id = _id) AS parent_id
						, @l := @l + 1 AS lvl
      				FROM ((SELECT @r := 1749840, @p := 0, @l := 0) AS vars,
           					archival_object h)
      					   WHERE @r <> 0 AND @r <> @p) AS T1
			  JOIN archival_object T2 ON T1._id = T2.id
			  LEFT JOIN enumeration_value ev on ev.id = T2.level_id
			  WHERE T2.id != 1749840
			  ORDER BY T1.lvl DESC) as all_parents) as p_path
	 , ao.display_string
	 , CONCAT('/repositories/', ao.repo_id, '/archival_objects/', ao.id) as uri
FROM archival_object ao
WHERE ao.id = 1749840
```

レコードのすべての子を取得する（MySQL 5.7 以下）：

```sql

```

### 順序付け

`resource`、`classification`、または `digital_object` のツリー内のレコードの並び順は `position` フィールドによって決定されます。`position` フィールドは、`enumeration_value` テーブルおよび `assessment_attribute_definition` テーブル内の値を並べ替える場合にも使用されます。

| 列名        | 説明                                                           | 例       | 使用箇所                                                                                                                     |
| ----------- | -------------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `position`  | 直近の親レコード配下におけるアーカイバルオブジェクトの位置     | `168000` | `enumeration_value`, `assessment_attribute_definition`, `classification_term`, `digital_object_component`, `archival_object` |

## ブール型フィールド

多くのレコードおよびサブレコードには、ブール値に対応する整数（`0` または `1`）を含むフィールドがあります。

| ブール型フィールド   | 説明        | 使用箇所                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `publish`            |             | `subnote_metadata`, `file_version`, `external_document`, `accession`, `classification`, `agent_person`, `agent_family`, `agent_software`, `agent_corporate_entity`, `classification_term`, `revision_statement`, `repository`, `note`, `digital_object`, `digital_object_component`, `archival_object`, `resource`                                                                                                                                                                                                                                                                                                    |
| `suppressed`         |             | `accession`, `archival_object`, `assessment_reviewer_rlshp`, `assessment_rlshp`, `classification`, `classification_creator_rlshp`, `classification_rlshp`, `classification_term`, `classification_term_creator_rlshp`, `digital_object`, `digital_object_component`, `enumeration_value`, `event`, `event_link_rlshp`, `instance_do_link_rlshp`, `linked_agents_rlshp`, `location_profile_rlshp`, `owner_repo_rlshp`, `related_accession_rlshp`, `related_agents_rlshp`, `resource`, `spawned_rlshp`, `surveyed_by_rlshp`, `top_container_housed_at_rlshp`, `top_container_link_rlshp`, `top_container_profile_rlshp` |
| `restrictions_apply` |             | `accession`, `archival_object`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

<!-- NEED TO ADD the restriction field here - the resource and dig ob recs have it -->
<!-- also add the hidden field in repo and the multiple restrictions in accession -->
<!-- I think this is good to mention because these are editable via the API but also have their own endpoints. So they are a little different. Should also mention that they are bools in the API docs. -->

## 読み取り専用フィールド

システム生成の読み取り専用フィールドが多数のテーブルに存在します。これらには、データベース識別子、レコードの作成および変更を追跡するタイムスタンプ、各レコードを作成したユーザーおよび最後に変更したユーザーのユーザー名を記録するフィールドが含まれます。

| 最も一般的な読み取り専用フィールド | 説明                                                                                                                                                            |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id` (primary key)             | 各レコードのデータベース識別子                                                                                                                                    |
| `system_mtime`                 | システムによってレコードが最後に変更された時刻                                                                                                                     |
| `created_by`                   | レコードを作成したユーザー                                                                                                                                        |
| `last_modified_by`             | レコードを最後に変更したユーザー                                                                                                                                  |
| `user_mtime`                   | ユーザーによってレコードが最後に変更された時刻                                                                                                                    |
| `create_time`                  | レコードが作成された時刻                                                                                                                                          |
| `lock_version`                 | レコードが更新されるたびにインクリメントされるフィールドです。これにより、更新の追跡と、異なるユーザーによるほぼ同時の編集の管理が可能になります。 |
| `json_schema_version`          | JSON スキーマバージョン                                                                                                                                           |
| `aspace_relationship_position` | リンクされたレコードが他のリンクレコードのリスト内で占める位置                                                                                                     |
| `is_slug_auto`                 | slug が自動生成されたかどうかを示すブール値                                                                                                                       |
| `system_generated`             | フィールドがシステム生成されたかどうかを示すブール値                                                                                                              |
| `display_string`               | アーカイバルオブジェクトレコードの title フィールドと date フィールドを連結するシステム生成フィールド                                                               |

**注**：サブレコードテーブルではこれらのフィールドに予期しないデータが保存される場合があります。メインレコードまたは補助レコードが保存されるたびにサブレコードが削除されて再作成されるため、サブレコードの作成時刻と変更時刻も再作成され、サブレコード自体の元の作成日を反映しません。リソースレコードについては、タイムスタンプにはリソース自体が変更された時刻のみが記録され、構成要素のいずれかが最後に変更された時刻は記録されません。

<!-- ## Querying the ArchivesSpace Database -->
