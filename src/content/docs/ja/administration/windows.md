---
title: Windows サービスとして実行する
description: ArchivesSpace を Windows サービスとしてセットアップする方法についての説明です。
---

ArchivesSpace を Windows サービスとして実行するには、追加の設定が必要です。

Apache [procrun](http://commons.apache.org/proper/commons-daemon/procrun.html) を使用して、ArchivesSpace を Windows サービスとして実行するように設定できます。procrun を設定するスクリプトを用意しており、`launcher\service.bat` にある service.bat スクリプトが自動的に設定を試みます。

このスクリプトを実行するには、まず [procrun をダウンロード](http://www.apache.org/dist/commons/daemon/binaries/windows/)する必要があります。
ファイルを展開し、prunsrv.exe と prunmgr.exe を ArchivesSpace ディレクトリにコピーします。

Java のパスを確認するには、「スタート」>「コントロールパネル」>「Java」の順に選択します。「Java」タブを選択すると、パスが表示されます。パスは次のようになります：`C:\Program Files (x86)\Java`

また、Java をシステムパスに追加し、グローバル環境変数として `JAVA_HOME` を作成する必要があります。
Java をパスに追加するには、%PATH% 環境変数を編集して、Java の実行ファイルのディレクトリを含めます（パスは `C:\Program Files (x86)\Java` のようになります）。`JAVA_HOME` を追加するには、新しいシステム変数を追加し、Java がインストールされているディレクトリを指定します（パスは `C:\Program Files (x86)\Java` のようになります）。

環境変数は、「スタート」>「コントロールパネル」の順に開き、環境変数を検索することで確認できます。「システム環境変数の編集」をクリックします。「システム変数」セクションで `PATH` 環境変数を探して選択します。「編集」をクリックします。`PATH` 環境変数が存在しない場合は、「新規」をクリックします。「システム環境変数の編集」（または「新規システム変数」）ウィンドウで、`PATH` 環境変数の値を指定します。「OK」をクリックします。残りのウィンドウもすべて「OK」をクリックして閉じます。`JAVA_HOME`についても同じ手順を実行します。

ArchivesSpace サービスをセットアップする前に、[ArchivesSpace を MySQL に対して実行するように設定](/provisioning/mysql)する必要があります。
サービスセットアップスクリプトがアプリケーションの classpath に MySQL コネクターの jar ファイルを追加できるように、MySQL コネクターの jar ファイルが lib ディレクトリにあることを確認してください。

最後に、サービスを正常にシャットダウンできるようにするには、
config/config.rb の次の行のコメントを解除し、変更します：

```ruby
AppConfig[:use_jetty_shutdown_handler] = true
AppConfig[:jetty_shutdown_path] = "/xkcd"
```

これにより、シャットダウン操作が実行されたときに Jetty が応答するシャットダウンフックが有効になります。

コマンドラインから ArchivesSpace のルートディレクトリでバッチスクリプトを実行できるようになりました。実行には `launcher\service.bat` を使用します。これにより、サービスと次の 2 つの実行ファイルが設定されます：`ArchivesSpaceService.exe`（サービス）および
`ArchivesSpaceServicew.exe`（GUI モニター）

サービスを起動する方法はいくつかあります。最も簡単なのは、GUI モニターを開いて「起動」をクリックする方法です。

また、GUI モニターを起動し、次のコマンドを使用してシステムトレイに最小化することもできます：

```shell
ArchivesSpaceServicew.exe //MS//
```

コマンドラインからサービスを実行するには、次を呼び出します：

```shell
ArchivesSpaceService.exe //ES//
```

ログ出力は ArchivesSpace のログディレクトリに保存されます。

詳細については、[procrun
のドキュメント](http://commons.apache.org/proper/commons-daemon/procrun.html)を参照してください。
