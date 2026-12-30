---
title: Unix デーモンとして実行する
description: 起動スクリプトを使用して ArchivesSpace をデーモンとしてバックグラウンドで実行する手順、および起動／init 設定の構成に関する追加情報。
---

`archivesspace.sh` 起動スクリプトは、init スクリプトとしても使用できます。次を実行すると:

```
archivesspace.sh start
```

ArchivesSpace はデーモンとしてバックグラウンドで実行されます（以前と同様に、デフォルトでは
`logs/archivesspace.out` にログを記録します）。次のコマンドでシャットダウンできます:

```
archivesspace.sh stop
```

シンボリックリンクを作成することで、システム全体の init スクリプトとしてインストールすることもできます:

```
cd /etc/init.d
ln -s /path/to/your/archivesspace/archivesspace.sh archivesspace
```

注: デフォルトでは、ArchivesSpace は再起動時にログファイルを上書きします。
`archivesspace.sh` を変更し、ダブルの大なり記号を含めるように `$startup_cmd`
を変更すると、これを変更できます:

```
$startup_cmd &>> \"$ARCHIVESSPACE_LOGS\" &
```

その後、ご使用のディストリビューションに適したツールを使用して、
ランレベルのシンボリックリンクを設定します（RedHat 向けの `chkconfig`、
Debian ベースのディストリビューション向けの `update-rc.d` など）。

なお、システムが実行するアカウント、JVM オプションなどを設定するために、
archivesspace.sh を編集したい場合があります。

systemd を使用するシステムでは、ArchivesSpace 用の systemd ユニットファイルを使用するとよいでしょう

次のような内容で動作するはずです:

```
[Unit]
Description=ArchivesSpace Application
After=syslog.target network.target
[Service]
Type=forking
ExecStart=/path/to/your/archivesspace/archivesspace.sh start
ExecStop=/path/to/your/archivesspace/archivesspace.sh stop
PIDFile=/path/to/your/archivesspace/archivesspace.pid
User=archivesspace
Group=archivesspace
[Install]
WantedBy=multi-user.target
```
