---
title: アーキテクチャとコンポーネント
description: ArchivesSpace の各コンポーネントが相互にどのように作用するかを簡潔に説明し、各セクションへのリンクを示します。
---

ArchivesSpace は、REST API を介してシステムの主要なワークフローとデータ型を公開するバックエンド、スタッフインターフェイス、パブリックインターフェイス、および Solr とインデクサーアプリケーションで構成される検索システムという、いくつかのコンポーネントに分かれています。

これらのコンポーネントは、JSON データを交換することで相互に作用します。このデータの形式は、JSONModel と呼ばれるクラスによって定義されています。

- [概要](./overview)
- [JSONModel -- 検証済みの ArchivesSpace レコード](./jsonmodel)
- [ArchivesSpace バックエンド](./backend)
- [ArchivesSpace スタッフインターフェイス](./frontend)
- [バックグラウンドジョブ](./jobs)
- [検索インデックス作成](./search)
- [ArchivesSpace パブリックユーザーインターフェイス](./public)
- [OAI-PMH インターフェイス](./oai-pmh)
- [API](./api)
- [データベース](./database)
- [ディレクトリ構造](./directories)
- [依存関係](./languages)
