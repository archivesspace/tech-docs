---
title: zip 配布版を使用する場合のアップグレード
description: ArchivesSpace の更新方法についての説明です。
---

Docker 構成パッケージを使用して ArchivesSpace をインストールした場合は、[Docker を使用したアップグレード](/administration/docker/#upgrading)を参照してください。zip 配布版を使用して ArchivesSpace をインストールした場合は、このまま読み進めてください。（違いがわからない場合は、[入門ページ](/administration/getting_started/#two-ways-to-get-up-and-running)を参照してください）。

一般的な手順を使用すると、ほとんどの ArchivesSpace バージョンからより新しいバージョンへアップグレードできます。通常、特定のバージョンに固有の注意事項がない限り、より新しいバージョンへ移行するために ArchivesSpace の中間バージョンを順に経る必要はありません。これらのバージョンに固有の注意事項は、ここおよびリリースノートに記載されています。

- **[v1.1.0へのアップグレード時の特別な注意事項](/administration/upgrading_1_1_0)**
- **[v1.1.1へのアップグレード時の特別な注意事項](/administration/upgrading_1_1_1)**
- **[v1.4.2から1.5.xへのアップグレード時の特別な注意事項（これらの注意事項は、v1.4.2から2.0.1までの任意のバージョンへのアップグレードにも適用されます）](/administration/upgrading_1_5_0)**
- **[2.1.0へのアップグレード時の特別な注意事項](/administration/upgrading_2_1_0)**
- **[3.0より前のバージョンから3.0.0～4.2.1へのアップグレード時にエージェントの日付が失われる問題](/administration/upgrading_3_0_0)**
- **[3.2.0以降のバージョンへのアップグレード時に外部 Solrへ切り替える方法](https://docs.archivesspace.org/provisioning/solr/)。**

## ArchivesSpace インスタンスのバックアップを作成する

アップグレードを試みる前に、ArchivesSpace のインストール環境について、正常に動作するバックアップがあることを確認してください。そのためには、[バックアップと復旧のセクション](/administration/backup)の手順に従ってください。

## 新しいバージョンを展開する

アップグレード先の ArchivesSpace バージョンの新しいコピーを展開することをおすすめします。これにより、最新バージョンのすべてのファイルを実行できます。以下の例では、小文字の x をアップグレード先のバージョン番号に置き換えてください。たとえば、1.5.2 または 1.5.3です。

たとえば、Mac OS X または Linuxの場合：

```shell
$ mkdir archivesspace-1.5.x
$ cd archivesspace-1.5.x
$ curl -LJO https://github.com/archivesspace/archivesspace/releases/download/v1.5.x/archivesspace-v1.5.x.zip
$ unzip -x archivesspace-v1.5.x.zip
```

（curl の手順は任意で、単に配布ファイルを GitHubからダウンロードします。ブラウザーで zip ファイルをダウンロードし、そのディレクトリにコピーするだけでも構いません）

Windowsでは、Windows Explorerで新しいフォルダーを作成し、そのフォルダーに ArchivesSpace を展開することで同じ操作を行えます。

## ArchivesSpace インスタンスをシャットダウンする

一貫性のあるコピーを確実に取得するには、現在実行中の ArchivesSpace インスタンスをシャットダウンする必要があります。

## 設定ファイルとデータファイルをコピーする

元の ArchivesSpace インストール環境から、次のファイルおよびディレクトリを新しいインストール環境へ持ち込む必要があります：

- `data` ディレクトリ（以下の**インデックスに関する注意**を参照）
- `config` ディレクトリ（以下の**設定に関する注意**を参照）
- `lib/mysql-connector*.jar` ファイル（MySQL を使用する場合）
- `plugins` ディレクトリにインストールしたプラグインとローカルの変更

たとえば、Mac OS X または Linuxの場合：

```shell
$ cd archivesspace-1.5.x/archivesspace
$ cp -a /path/to/archivesspace-1.4.2/archivesspace/data/* data/
$ cp -a /path/to/archivesspace-1.4.2/archivesspace/config/* config/
$ cp -a /path/to/archivesspace-1.4.2/archivesspace/lib/mysql-connector* lib/
$ cp -a /path/to/archivesspace-1.4.2/archivesspace/plugins/local plugins/
$ cp -a /path/to/archivesspace-1.4.2/archivesspace/plugins/wonderful_plugin plugins/
```

または Windowsの場合：

```
$ cd archivesspace-1.5.x\archivesspace
$ xcopy \path\to\archivesspace-1.4.2\archivesspace\data\* data /i /k /h /s /e /o /x /y
$ xcopy \path\to\archivesspace-1.4.2\archivesspace\config\* config /i /k /h /s /e /o /x /y
$ xcopy \path\to\archivesspace-1.4.2\archivesspace\lib\mysql-connector* lib /i /k /h /s /e /o /x /y
$ xcopy \path\to\archivesspace-1.4.2\archivesspace\plugins\local plugins\local /i /k /h /s /e /o /x /y
$ xcopy \path\to\archivesspace-1.4.2\archivesspace\plugins\wonderful_plugin plugins\wonderful_plugin /i /k /h /s /e /o /x /y
```

以前のインストール環境のログファイル（デフォルトでは `logs/archivesspace.out`）は、後で参照する必要が生じた場合に備えて保持しておくことをおすすめします。

### 設定に関する注意

新しい ArchivesSpace リリースでは、以前のリリースには存在しなかった新しい設定項目が導入される場合があります。配布版の `config/config.rb` を元のバージョンのファイルで置き換える前に、配布版のファイルを確認し、関心のある新しい設定項目があるかどうかを確認することをおすすめします。

アップグレードノートでは通常、明示的に設定する必要がある設定項目について注意が促されますが、新しく追加された便利な機能を見つけることがあるかもしれません。古いバージョンを使用し続けると、ドキュメントでコメント解除を推奨されている設定項目がファイルに存在しない場合があります。

### インデックスに関する注意

新しい ArchivesSpace リリースでは、データディレクトリ内の内容を新しいリリースへコピーせずに、完全な再インデックスが必要になる場合があります。データディレクトリには、Solr が作成したインデックスが含まれています。再インデックスに関する詳細は新しいバージョンのリリースノートと、インデックスの再作成手順についての[インデックスの再作成セクション](/administration/indexes/)を確認してください。

## ロケールデータを移す

ロケールファイル（ `en.yml` ）のラベル、タイトル、ツールチップなどをカスタマイズして変更した場合は、それらの変更を新しいロケールファイルへ移す必要があります。

そのための簡単な方法は、Notepad++、TextMate、または Linux の diff コマンドなどの Diff ツールを使用することです：

```shell
$ diff /path/to/archivesspace-1.4.2/locales/en.yml /path/to/archivesspace-1.5.x/archivesspace/locales/en.yml
$ diff /path/to/archivesspace-1.4.2/locales/enums/en.yml /path/to/archivesspace-v1.5.x/archivesspace/locales/enums/en.yml
```

これにより、現在使用しているロケールファイルと、新しいバージョンのロケールファイルの差分、および新しいバージョンのロケールファイルに追加された項目が表示されます。古い ArchivesSpace のロケールファイルから保持したい値を、新しい ArchivesSpace のロケールファイルへコピーしてください。/provisioning/solr/#copy-the-config-files

## データベースの移行を実行する

すべてをコピーした後の最後の手順は、データベースの移行を実行することです。これにより、アップグレードの一環として必要なスキーマ変更およびデータ移行が適用されます。これを行うには、使用しているプラットフォーム用の `setup-database` スクリプトを使用します。たとえば、Mac OS X または Linuxの場合：

```shell
$ cd archivesspace-1.5.x/archivesspace
$ scripts/setup-database.sh
```

または Windowsの場合：

```shell
$ cd archivesspace-1.5.x\archivesspace
$ scripts\setup-database.bat
```

## Solr 設定の更新

アップグレード先のリリースに Solr スキーマまたはその他の設定ファイルの更新が含まれている場合（リリースノートを参照）、かつ外部 Solr を使用している場合（バージョン 3.2.0以降で必須）、リリースパッケージから外部 Solr の設定へ、[Solr 設定ファイルをコピーする方法](/provisioning/solr/#copy-the-config-files)に従って、Solr スキーマと設定ファイルを適宜更新する必要があります。また、[ArchivesSpaceで外部Solrを使用するための完全な手順](/provisioning/solr)も参照してください。

## Tomcat にデプロイした場合

Tomcat にデプロイする手順は、基本的に [archivesspace_tomcat](https://github.com/archivesspace-labs/archivesspace_tomcat)の手順と同じです。

ただし、setup-tomcat スクリプトを実行する前に、以前の ASpace バージョンからのライブラリを Tomcat のクラスパスから確実に削除する必要があります。

     1. Tomcat を停止する
     2. ArchivesSpace の新しいバージョンを展開する
     3. config.rb に MySQL データベースを設定する（インストール手順と同じ）
     4. ほかのすべてのローカル設定が config.rb に含まれていることを確認する（現在の設定については、Tomcat の conf/config.rb ファイルを確認する）
     5. lib ディレクトリに MySQL connector jar があることを確認する
     6. setup-database スクリプトを実行してデータベースを移行する
     7. Tomcat の lib ディレクトリにあるすべての ASpace 関連の jar ライブラリを削除する。これには、"gems" フォルダー、common.jar、および[その他のライブラリ](https://github.com/archivesspace/archivesspace/tree/master/common/lib)が含まれます。これにより、新しい ASpace バージョンで使用する依存ライブラリの正しいバージョンが実行されるようになります。Apache Tomcat のライブラリは削除しないように注意してください。
     8. setup-tomcat スクリプトを実行する（インストール手順と同じ）。これにより、すべてのファイルが Tomcat にコピーされます。
     9. Tomcat を起動する

## 以上です！

これで、新しい ArchivesSpace バージョンを通常どおり起動できます。
