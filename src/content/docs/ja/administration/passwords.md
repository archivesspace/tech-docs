---
title: パスワードのリセット
description: ArchivesSpace 内でユーザーのパスワードをリセットするスクリプトの実行方法。
---

`scripts` ディレクトリには、ユーザーのパスワードをリセットできるスクリプトがあります。
次のように実行できます。

```
scripts/password-reset.sh theusername newpassword  # or password-reset.bat under Windows
```

MySQL を使用している場合は、システムの実行中にこのコマンドを使用して
パスワードを設定できます。デモデータベースを使用している場合は、
このスクリプトを実行する前に ArchivesSpace をシャットダウンする必要があります。
