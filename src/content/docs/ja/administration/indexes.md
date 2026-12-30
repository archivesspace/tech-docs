---
title: インデックスの再作成
description: 内部Solrおよび外部Solrのソフト再インデックスとフル再インデックスを実行する手順。
---

ArchivesSpaceの再インデックスには、次の2つの方法があります。

- ソフト再インデックス
- フル再インデックス

## ソフト再インデックス

ソフト再インデックスは、ファイルシステム上の実際のインデックスドキュメントに直接
触れることなく、Solrの既存ドキュメントを更新します。システムの稼働中に実行でき、
ほとんどのユースケースに適しています。

ソフト再インデックスを実行する一般的な方法は次の2つです。

1. インデクサーの状態ファイルを削除する

ArchivesSpaceは、`data/indexer_state`および（PUI用の）
`data/indexer_pui_state`の下にあるファイルを使用して、インデックスが作成された対象を記録しています。

これらのファイルがない場合、インデクサーは何もインデックス化されていないものとして扱い、
すべてを再インデックスします。ArchivesSpaceですべてのレコードを強制的に再インデックスするには、
`/path/to/archivesspace/data/indexer_state`および
`/path/to/archivesspace/data/indexer_pui_state`内のファイルを削除するだけです。

レコードタイプごとに選択的に実行することもできます。たとえば、リポジトリ2のアクセッションを再インデックスするには、
`2_accession.dat`というファイルを削除します。

2. データベースの`system_mtime`値を更新する

レコードの`system_mtime`を更新すると、そのレコードが再インデックスの対象になります。

```sql
#reindex all resources
UPDATE resource SET system_mtime = NOW();
#reindex resource 1
UPDATE resource SET system_mtime = NOW() WHERE id = 1;
```

## フル再インデックス

フル再インデックスは、データベースからインデックスを完全に再構築する処理です。
インデクサーに問題がある場合、インデックスが破損している場合、または
ArchivesSpaceのSolr設定の変更に伴うアップグレードで必要とされる場合に必要になることがあります。

フル再インデックスを実行するには、次の手順を行います。

### ArchivesSpace <= 3.1.0（組込みSolr）

- ArchivesSpaceをシャットダウンします
- 次のディレクトリを削除します。
  - `rm -rf /path/to/archivesspace/data/indexer_state/`
  - `rm -rf /path/to/archivesspace/data/indexer_pui_state/`
  - `rm -rf /path/to/archivesspace/data/solr_index/`
- ArchivesSpaceを再起動します

### ArchivesSpace > 3.1.0（外部Solr）

外部Solrには、再インデックスの手順をすべて実行できるプラグインがあります：[aspace-reindexer](https://github.com/lyrasis/aspace-reindexer)

手動で実行する手順：

- ArchivesSpaceをシャットダウンします
- 次のディレクトリを削除します。
  - `rm -rf /path/to/archivesspace/data/indexer_state/`
  - `rm -rf /path/to/archivesspace/data/indexer_pui_state/`
- Solrで全件削除クエリを実行します。
  - `curl -X POST -H 'Content-Type: application/json' --data-binary '{"delete":{"query":"*:*" }}' http://${solrUrl}:${solrPort}/solr/archivesspace/update?commit=true`
  - Windows PowerShell:
    ```
    Invoke-RestMethod -Uri "http://localhost:8983/solr/archivesspace/update?commit=true"
    -Method Post
    -ContentType "application/json"
    -Body '{"delete":{"query":"*:*"}}'
    ```
- ArchivesSpaceを再起動します

---

[ArchivesSpaceのインデックス作成のヒント](https://www.youtube.com/watch?v=yFJ6yAaPa3A)YouTube動画でこれらの手順の実行状況を確認できます。

---
