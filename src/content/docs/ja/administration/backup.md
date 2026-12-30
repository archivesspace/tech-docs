---
title: バックアップと復旧
description: ArchivesSpace MySQL データベースと Solr インデックスの設定手順、コマンド、およびアドバイス。バックアップにより、エラーまたは障害が発生した場合の復旧が可能になります。
---

## Docker 設定パッケージを使用する

### データベースのバックアップ

[Docker 設定パッケージ](/administration/docker)には、MySQL データベースの定期バックアップを実行する仕組みが含まれており、
次のツールを使用します：[databacker/mysql-backup](https://github.com/databacker/mysql-backup)。既定では、
2 時間ごとにダンプを実行するように設定されています。その他のオプションについては[設定](https://github.com/databacker/mysql-backup/blob/master/docs/configuration.md)を参照してください。

自動作成されたバックアップは、Docker 設定パッケージの [`backups` ディレクトリ](/administration/docker/)に保存されます。

#### Docker を使用する場合

Docker コンテナの実行中に、ホストシステムのシェルで次のコマンドを使用すると、Docker 化されたデータベースのダンプを明示的に作成できます。

```shell
docker exec mysql mysqldump -u root -p123456 archivesspace | gzip > /tmp/db.$(date +%F.%H%M%S).sql.gz
```

#### Docker Desktop を使用する場合

Docker コンテナの実行中に、MySQL コンテナの "Exec" タブで次のコマンドを使用すると、Docker 化されたデータベースのダンプを明示的に作成できます。

```shell
docker exec mysql mysqldump -u root -p123456 archivesspace | gzip > /tmp/db.$(date +%F.%H%M%S).sql.gz
```

作成したデータベースダンプは、その後、MySQL コンテナの "Files" タブを使用して `/tmp` ディレクトリからエクスポートできます。

## 独自のバックアップを管理する

MySQL データベースの定期バックアップを実行することは非常に重要です。ArchivesSpace は
すべてのレコードデータをデータベースに保存するため、データベースのバックアップがあれば、
エラーや障害から常に復旧できます。

MySQL を実行している場合、`mysqldump` ユーティリティを使用してデータベース
スキーマとデータをファイルにダンプできます。バックアップ実行中にデータベーステーブルが
ロックされるのを避けるため、`--single-transaction` オプションを指定して実行することをお勧めします。
また、バックアップに関数とストアドプロシージャを含める `--routines`
フラグを使用することも不可欠です。`mysqldump` ユーティリティは広く使用されており、
チュートリアルも多数あります。たとえば、次のようなものを `crontab` に設定すると、
データベースを 1 日 2 回バックアップできます。

```shell
# Dump archivesspace database 6am and 6pm
30 06,18 * * * mysqldump -u as -pas123 archivesspace | gzip > ~/backups/db.$(date +%F.%H%M%S).sql.gz
```

バックアップは安全な場所に保存してください。

デモデータベースを使用している場合（本番環境でデモデータベースを実行してはいけません）、
次の設定を使用して定期的なデータベーススナップショットを作成できます。

```ruby
# In this example, we create a snapshot at 4am each day and keep
# 7 days' worth of backups
#
# Database snapshots are written to 'data/demo_db_backups' by
# default.
AppConfig[:demo_db_backup_schedule] = "0 4 \* \* \*"
AppConfig[:demo\_db\_backup\_number\_to\_keep] = 7
```

Solr インデックスは、データベースの内容から常に[再作成](administration/indexes/)できます。
大規模なサイトではインデックスの再作成に時間がかかりすぎるため、[Solr インデックスのバックアップと復元](https://solr.apache.org/guide/solr/latest/deployment-guide/backup-restore.html)が可能です。
その場合、データのどの部分がすでにインデックス化されているかをインデクサーが記録するために使用するファイルもバックアップして復元する必要があります。

```
docker cp archivesspace:/archivesspace/data/indexer_state /tmp/indexer_state
docker cp archivesspace:/archivesspace/data/indexer_pui_state /tmp/indexer_pui_state
```

## 提供されているスクリプトを使用してデータベースのバックアップを作成する

ArchivesSpace は、データベースを `.zip` ファイルにバックアップするための、Windows および Unix 系システム向けの簡易スクリプトを提供しています。

### 埋め込みデモデータベースを使用する場合

注: _本番環境でデモデータベースを使用してはいけません。_ 次のコマンドを実行できます。

```shell
scripts/backup.sh --output /path/to/backup-yyyymmdd.zip
```

このスクリプトは、デモデータベースのスナップショットを含むファイルを生成します。

### MySQL を使用する場合

MySQL を使用しており、`mysqldump` がインストール済みの場合、
`--mysqldump` オプションを指定できます。このオプションは、設定ファイルから
データベース設定を読み取り、生成される `.zip` ファイルに MySQL データベースのダンプを追加します。

```shell
scripts/backup.sh --mysqldump --output ~/backups/backup-yyyymmdd.zip
```

## バックアップからの復旧

バックアップから ArchivesSpace のインストールを復旧する場合、
データベース（デモデータベースまたは MySQL）を復元する必要があります。

データベースの復元後は、[Solr インデックスの再作成](administration/indexes/)をお勧めします。

### データベースの復旧

#### 独自に管理する MySQL を使用する場合

MySQL を使用している場合、データベースの復旧には、`mysqldump` バックアップを空のデータベースに読み込むだけで済みます。上記で説明した `scripts/backup.sh` スクリプトを使用している場合、このダンプファイルはバックアップの `.zip` ファイル内で `mysqldump.sql` という名前になります。

MySQL ダンプファイルを読み込むには、_MySQL データベースの設定_
の手順に従って、適切な権限を持つ空のデータベースを作成します。その後、MySQL クライアントを使用してバックアップファイルからデータベースにデータを投入します。

```sql
`mysql -uas -p archivesspace < mysqldump.sql`, where
     `as` is the user name
     `archivesspace` is the database name
     `mysqldump.sql` is the mysqldump filename
```

パスワードの入力を求められます。

#### デモデータベースを使用する場合

デモデータベースを使用している場合、バックアップの `.zip` ファイルには
`demo_db_backups` というディレクトリが含まれています。`demo_db_backups` の各サブディレクトリには、デモデータベースのバックアップが含まれています。
バックアップから復元するには、その `archivesspace_demo_db` ディレクトリを ArchivesSpace のデータディレクトリにコピーします。例:

```shell
cp -a /unpacked/zip/demo_db_backups/demo_db_backup_1373323208_25926/archivesspace_demo_db \
/path/to/archivesspace/data/
```

#### Docker 上で実行する場合

Docker 設定パッケージを使用して ArchivesSpace を実行している場合、ホストシステムのシェルで次のコマンドを実行すると、データベースダンプを `archivesspace` MySQL データベースに復元できます。

```shell
docker exec mysql mysql -uas -pas123 archivesspace < /tmp/db.2025-02-26.164907.sql
```

##### Docker Desktop を使用する場合

Docker Desktop では、MySQL コンテナの "Files" タブを使用して SQL ファイルを `/tmp/` ディレクトリにインポートできます。その後、"Exec" タブで次のコマンドを実行します。

```shell
gunzip -c /tmp/db.2026-02-17.155254.sql.gz | mysql -u as -pas123 archivesspace
```
