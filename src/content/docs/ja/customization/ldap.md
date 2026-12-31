---
title: LDAP 認証
description: 1つ以上の LDAP ディレクトリの管理および認証方法について説明します。
---

ArchivesSpace は独自のユーザーディレクトリを管理できますが、アプリケーションの設定ファイルでディレクトリを指定することで、1つ以上の LDAP ディレクトリに対して認証を行うように設定することもできます。ユーザーがログインを試みると、各認証ソースが順に試行され、一致するソースが見つかるまで処理が続けられます。

以下は、LDAP 設定の最小限の例です。

```ruby
AppConfig[:authentication_sources] = [{
                                        :model => 'LDAPAuth',
                                        :hostname => 'ldap.example.com',
                                        :port => 389,
                                        :base_dn => 'ou=people,dc=example,dc=com',
                                        :username_attribute => 'uid',
                                        :attribute_map => {:cn => :name},
}]
```

この設定では、ArchivesSpace は `ldap://ldap.example.com:389/` に接続し、匿名バインドを行い、`ou=people,dc=example,dc=com` のツリーで `uid = <username>` を検索することで認証を実行します。

ユーザーが見つかった場合、ArchivesSpace は指定されたパスワードを使用してバインドし、そのユーザーを認証します。最後に、`:attribute_map` エントリは、LDAP 属性を ArchivesSpace のユーザー属性にどのようにマッピングするかを指定します（上記の例では、LDAP の `cn` を ArchivesSpace の `name` にマッピングしています）。

多くの LDAP ディレクトリは匿名バインドをサポートしていません。このようなディレクトリと連携するには、ディレクトリへの接続および他のユーザーの検索を行う権限を持つユーザーのユーザー名とパスワードを指定する必要があります。この場合に前の例を変更すると、次のようになります。

```ruby
AppConfig[:authentication_sources] = [{
                                        :model => 'LDAPAuth',
                                        :hostname => 'ldap.example.com',
                                        :port => 389,
                                        :base_dn => 'ou=people,dc=example,dc=com',
                                        :username_attribute => 'uid',
                                        :attribute_map => {:cn => :name},
                                        :bind_dn => 'uid=archivesspace_auth,ou=system,dc=example,dc=com',
                                        :bind_password => 'secretsquirrel',
}]
```

最後に、一部の LDAP ディレクトリでは SSL 暗号化の使用が強制されています。ArchivesSpace を LDAPS 経由で接続するよう設定するには、ポートを適切に変更し、`encryption` オプションを指定します。

```ruby
AppConfig[:authentication_sources] = [{
                                        :model => 'LDAPAuth',
                                        :hostname => 'ldap.example.com',
                                        :port => 636,
                                        :base_dn => 'ou=people,dc=example,dc=com',
                                        :username_attribute => 'uid',
                                        :attribute_map => {:cn => :name},
                                        :bind_dn => 'uid=archivesspace_auth,ou=system,dc=example,dc=com',
                                        :bind_password => 'secretsquirrel',
                                        :encryption => :simple_tls,
}]
```
