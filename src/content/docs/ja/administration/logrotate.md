---
title: ログローテーション
description: ArchivesSpaceのログファイルが過度に肥大化しないようにするログローテーションの設定例を説明します。
---

ArchivesSpaceのログファイルが過度に肥大化するのを防ぐため、ログローテーションを設定できます。ログローテーションの設定方法は機関ごとに異なりますが、ここではlogrotateの設定ファイルの例と、その動作の説明を示します。

`/etc/logrotate.d/`

```
  /<install location>/archivesspace/logs/archivesspace.out {
          daily
          rotate 7
          compress
          notifempty
          missingok
          copytruncate
   }
```

この設定ファイルの例では、次の処理を行います。

- ログを毎日ローテーションします
- 7日分のログを保存します
- ログを圧縮して使用領域を減らします
- 空のログを無視します
- ログファイルが存在しない場合でもエラーを報告しません
- 元のログファイルの内容を切り詰める前に、ローテーション用のコピーを作成します
