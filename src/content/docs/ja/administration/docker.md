---
title: Dockerでの実行
description: Dockerを使用したArchivesSpaceインストールのセットアップ、実行、および管理に関する手順。
---

## Dockerイメージ

v4.0.0以降、ArchivesSpaceは、[Docker](https://www.docker.com/)を稼働させるための最も簡単な方法として公式にサポートしています。Dockerにより、ArchivesSpaceのインストール、アップグレード、起動、停止が容易になります。また、再起動のたびに自動的に開始されるシステムサービスとしてArchivesSpaceをセットアップすることも簡単になります。

Dockerを使用したくない場合は、ArchivesSpaceを稼働させる別の方法（より手間がかかります）として、最新の[配布用`.zip`ファイル](/getting_started/zip_distribution)をインストールする方法があります。

ArchivesSpace Dockerイメージは[Docker Hub](https://hub.docker.com/u/archivesspace)で利用できます。

- メインアプリケーションイメージは[このDockerfile](https://github.com/archivesspace/archivesspace/blob/master/Dockerfile)からビルドされています
- solrイメージは[このDockerfile](https://github.com/archivesspace/archivesspace/blob/master/solr/Dockerfile)からビルドされています

## インストール

### システム要件

Docker上のArchivesSpaceは、Ubuntu Linux、Mac OS X、およびWindowsでテストされています。少なくとも1024 MBのRAMが必要です。最適なパフォーマンスを得るためには、少なくとも2 GBを使用することを推奨します。

### ソフトウェアの依存関係

Dockerを使用する場合、唯一のソフトウェア依存関係は[Docker](https://www.docker.com/)そのものです。[手順](https://docs.docker.com/get-started/get-docker/)に従ってDocker Engineをインストールしてください。
任意で[Docker Desktop](https://www.docker.com/products/docker-desktop/)をインストールすると、Dockerコンテナの管理、起動、停止をグラフィカルに行え、コンテナログなども簡単に確認できます。

### 設定パッケージのダウンロード

DockerでArchivesSpaceを実行するには、まず最新リリースのArchivesSpace Docker設定パッケージを[GitHub](https://github.com/archivesspace/archivesspace/releases)からダウンロードします（最新リリースページの「Assets」セクションまでスクロールし、`archivesspace-docker-${VERSION}.zip`という名前のzipファイルを探してください）。

ダウンロードした設定パッケージには、単一のコンピューターで実行するための、シンプルでありながら設定可能かつ本番環境に対応したDockerベースのセットアップが含まれています。

### 設定パッケージの内容

ダウンロードしたファイルを展開すると、次の内容を含む`archivesspace`ディレクトリが作成されます。

```
.
├── backups
├── config
│   └── config.rb
├── locales
├── plugins
├── proxy-config
│   └── default.conf
├── sql
├── docker-compose.yml
├── stylesheets
└── .env
```

- `backups`ディレクトリは、アプリケーションの起動後に初めて作成され、データベースの自動バックアップが格納されます。[自動バックアップのセクション](#automated-database-backups)を参照してください。
- `config/config.rb`ファイルには、ArchivesSpaceの[主な設定](/customization/configuration/)が含まれています。
- `locales`ディレクトリでは、[UIテキストのカスタマイズ](/customization/locales/)を行えます。
- `plugins`ディレクトリは、追加のArchivesSpace[プラグイン](/customization/plugins/)を配置するためのものです。デフォルトでは、[`local`](/customization/plugins/#adding-your-own-branding)プラグインと[`lcnaf`](https://github.com/archivesspace-plugins/lcnaf)プラグインが含まれています。
- `proxy-config/default.conf`には、バンドルされた`nginx`の設定が含まれています。詳細は[プロキシ設定](#proxy-configuration)も参照してください。
- `sql`ディレクトリには、新しいデータベースを初期化するための`.sql`データベースダンプファイルを配置できます。詳細は[次のセクション](migrating-from-the-zip-distribution-to-docker)を参照してください。
- `stylesheets`ディレクトリには、PDFおよびその他のファイルを作成するために使用されるファイルが含まれています。
- `docker-compose.yml`には、ArchivesSpaceのビルドと実行にDockerが必要とするすべての情報が含まれています。
- `.env`には、Dockerコンテナの設定が含まれています。この設定には次のものが含まれます。
  - archivespaceがMySQLデータベースにアクセスするために使用する認証情報。デフォルトのrootパスワードとユーザーパスワードは、より安全なものに変更することを推奨します。
  - 上記の手順でデータベースユーザーのパスワードを更新した後、[それに合わせて更新する必要がある](/customization/configuration/#database-config)データベース接続URI。

## zip配布版からDockerへの移行

現在、zipファイル配布版を使用してArchivesSpaceを実行している場合、代わりにDockerを使用し始めることができます。

### ArchivesSpaceインスタンスのデータベースのバックアップを作成する

`mysqldump`を使用して、MySQLデータベースのダンプを作成します。

```shell
mysqldump -uroot -p123456 -h 127.0.0.1 archivesspace > /tmp/db.$(date +%F.%H%M%S).sql
```

MySQLデータベースのバックアップ方法に関する詳細が必要な場合は、[バックアップと復旧](/administration/backup/)セクションの手順に従ってください。

### Docker上でデータベースを初期化して移行する

上記で作成した`.sql`データベースダンプファイルを、展開したDocker設定パッケージの`sql`ディレクトリにコピーします。ファイル名には必ず`.sql`拡張子を含めてください。このファイルはプレーンテキスト形式である必要があります（zip形式ではありません）。
Dockerは初回起動時にこのファイルを検出し、ダンプを新しいデータベースに復元します。

以前のArchivesSpaceバージョンでダンプを作成した場合、システムは保留中のデータベース移行をすべて適用し、Docker上で現在実行しているArchivesSpaceバージョンにデータベースをアップグレードします。

初回実行後は、展開したDocker設定パッケージの`sql`ディレクトリからその`.sql`ファイルを削除してください。

Docker設定パッケージには、MySQL用の設定可能なデータベースバックアップ機能がすでに含まれています。詳細は[バックアップと復旧セクション](/administration/backup/#using-the-docker-configuration-package)を参照してください。

## 実行

### リソース制限

最適なパフォーマンスを得るため、コンテナごとに少なくとも2 GBを割り当てることを推奨します。ホストインスタンスがArchivesSpaceの実行専用の場合、Dockerコンテナにメモリ制限を設定しないことを推奨します。

Docker Desktopを使用する場合、ホストのメモリの50%がデフォルトのメモリ制限として設定されています。Docker DesktopでRAMやその他のリソース制限を増やすには、[ドキュメント](https://docs.docker.com/desktop/settings-and-maintenance/settings/#resources)を参照してください。

Docker Desktopを使用せずにDockerを使用する場合、デフォルトではメモリ制限は設定されません。ArchivesSpaceコンテナで使用するリソースの制限を設定する必要がある場合は、[Dockerのドキュメント](https://docs.docker.com/engine/containers/resource_constraints/)を参照してください。

### zip配布版からの移行に関する注意

zip配布版からDockerへ移行する場合、ローカルのMySQLインスタンスとSolrインスタンスが稼働している可能性が非常に高いです。DockerでArchivesSpaceを開始すると、DockerベースのMySQLインスタンスとSolrインスタンスが開始されます。ポートバインドの競合を避けるため、続行する前にローカルのMySQLインスタンスとSolrインスタンスを停止してください。

### 開始

ターミナルを開き、`docker-compose.yml`ファイルを含む`archivespace`ディレクトリに移動して、次を実行します。

```shell
docker compose up --detach
```

DockerでArchivesSpaceを初めて開始する場合、コンテナイメージがダウンロードされ、データベースのセットアップやsolrインデックスの初期化などの設定手順が自動的に実行されます。
マシンの性能とインターネット接続速度によっては、プロセス全体に10分以上かかることも想定してください。**注意** zip配布版からDockerへ移行し、データベースのダンプをすでに`sql`ディレクトリにコピーしている場合、データベースの初期化とsolrへのインデックス作成には、データ量によっては非常に長い時間がかかることがあります。

`--detach`オプションを指定して開始すると、ArchivesSpaceを停止せずにターミナルを閉じることができます。実行中のArchivesSpaceコンテナのログは、[Docker Desktop](https://www.docker.com/products/docker-desktop/)またはターミナルで次のコマンドを使用して確認できます。

```shell
docker compose logs --follow
```

ログでウェルカムメッセージを確認します。

```
2024-12-04 18:42:17 archivesspace  | ************************************************************
2024-12-04 18:42:17 archivesspace  |   Welcome to ArchivesSpace!
2024-12-04 18:42:17 archivesspace  |   You can now point your browser to http://localhost:8080
2024-12-04 18:42:17 archivesspace  | ************************************************************
```

デフォルトのプロキシ設定を使用すると、パブリックユーザーインターフェイスはhttp://localhost/で、スタッフユーザーインターフェイスはhttp://localhost/staff/で利用できます（デフォルトのログイン情報：admin / admin）。

実行中のコンテナのステータスは、次のコマンドで確認できます。

```
docker ps
```

このコマンドを実行すると、次のような一覧が表示されます。

```
CONTAINER ID   IMAGE                               COMMAND                  CREATED        STATUS                    PORTS                                                  NAMES
6cd7114c1796   nginx:1.21                          "/docker-entrypoint.…"   26 hours ago   Up 29 minutes             0.0.0.0:80->80/tcp, :::80->80/tcp                      proxy
9ed453c46a9f   archivesspace/archivesspace:4.0.0   "/archivesspace/star…"   26 hours ago   Up 29 minutes (healthy)   8080-8081/tcp, 8089-8090/tcp, 8092/tcp                 archivesspace
ec71dd3030b7   databack/mysql-backup:latest        "/entrypoint dump"       26 hours ago   Up 29 minutes                                                                    db-backup
8b74aa374ec8   archivesspace/solr:4.0.0            "docker-entrypoint.s…"   26 hours ago   Up 29 minutes             0.0.0.0:8983->8983/tcp, :::8983->8983/tcp              solr
d2cf634744fe   mysql:8                             "docker-entrypoint.s…"   26 hours ago   Up 29 minutes             0.0.0.0:3306->3306/tcp, :::3306->3306/tcp, 33060/tcp   mysql
```

[Docker Desktop](https://www.docker.com/products/docker-desktop/)もインストールしている場合は、コンテナを初めて作成した後にDocker Desktopを使用してArchivesSpaceコンテナの起動、停止、および管理を行えます。Docker Desktopには、Dockerコマンドを実行できる組み込みのターミナルウィンドウがあります。

### 停止

次のコマンドは、`docker-compose.yml`ファイルを含む`archivespace`ディレクトリから実行する必要があります。実行中のコンテナは、次のコマンドで停止できます（削除はされません）。

```shell
docker compose stop
```

再度起動するには、次のコマンドを実行します。

```shell
docker compose up --detach
```

### コンテナ内でシェルを開始し、提供されているスクリプトを実行する

archivespaceアプリケーションが実行されているコンテナで`bash`シェルを取得し、scriptsディレクトリ内の任意のスクリプトを実行できます。

```shell
$ docker exec -it archivesspace bash
archivesspace@9ed453c46a9f:/$ cd archivesspace/scripts/
archivesspace@9ed453c46a9f:/archivesspace/scripts$ ls
backup.bat  backup.sh  ead_export.bat  ead_export.sh  find-base.sh  initialize-plugin.bat  initialize-plugin.sh  password-reset.bat  password-reset.sh  rb  setup-database.bat  setup-database.sh
archivesspace@9ed453c46a9f:/archivesspace/scripts$ ./setup-database.sh
NOTE: Picked up JDK_JAVA_OPTIONS: --add-opens java.base/sun.nio.ch=ALL-UNNAMED --add-opens java.base/java.io=ALL-UNNAMED
Loading ArchivesSpace configuration file from path: /archivesspace/config/config.rb
Loading ArchivesSpace configuration file from path: /archivesspace/config/config.rb
Loading ArchivesSpace configuration file from path: /archivesspace/config/config.rb
Detected MySQL connector 8+
Running migrations against jdbc:mysql://db:3306/archivesspace?useUnicode=true&characterEncoding=UTF-8&user=[REDACTED]&password=[REDACTED]&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
All done.
```

### データディレクトリとの間でファイルをコピーする

archivespaceの`data`ディレクトリは、Docker設定パッケージでは公開されていません（`locales`、`config`、および`locales`が公開され、簡単にアクセスできるようになっている場合とは異なります）。これは、Dockerボリュームではなく`data`ディレクトリを公開した場合にWindowsで発生した問題によるものです。

`data`ディレクトリまたはarchivespaceインストールのその他のディレクトリとの間でファイルをコピーする必要がある場合は、次の例のように[`docker cp`](https://docs.docker.com/reference/cli/docker/container/cp/)コマンドを使用できます。

```shell
docker cp archivesspace:/archivesspace/data/indexer_state /tmp/indexer_state
docker cp ~/Desktop/test.png archivesspace:/archivesspace/data
```

## データベースの自動バックアップ

Docker設定パッケージには、MySQLデータベースを定期的にバックアップする機能が含まれています。詳細は[バックアップと復旧](/administration/backup/#backups-when-using-the-docker-configuration-package)を参照してください。

## プロキシ設定

Docker設定パッケージには、デフォルトでホストマシンのポート80にバインドする`nginx`ベースのプロキシが含まれています（`.env`ファイルの`NGINX_PORT`変数を参照）。その他の設定オプションについては、`proxy-config/default.conf`と[nginx Dockerページ](https://hub.docker.com/_/nginx)を参照してください。

## アップグレード

すでにDocker設定パッケージを使用していて、ArchivesSpaceの新しいバージョンにアップグレードする場合は、最新バージョンのDocker設定パッケージを[ダウンロードして展開](#downloading-the-configuration-package)します。

### solr設定またはスキーマに変更がある場合

アップグレード先のArchivesSpaceバージョンにsolr設定またはスキーマの変更が含まれる場合（[リリースノート](https://github.com/archivesspace/archivesspace/releases)を参照）、solrコアを再作成して再インデックスする必要があります。新しくダウンロードして展開したDocker設定パッケージがある`archivespace`ディレクトリに移動し、次を実行します。

```shell
docker compose down solr app
docker volume rm archivesspace_app-data archivesspace_solr-data
docker compose pull
docker compose up -d --build --force-recreate
```

### solr設定またはスキーマに変更がない場合

solr設定またはスキーマの変更が含まれない場合は、展開した`architecture`ディレクトリに移動して、次を実行します。

```shell
docker compose pull
docker compose up -d --build --force-recreate
```
