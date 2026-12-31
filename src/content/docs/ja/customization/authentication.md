---
title: 追加の認証
description: プラグインを介してカスタム認証ハンドラーをインストールおよび設定する方法。
---

ArchivesSpace は標準で LDAP ベースの認証をサポートしていますが、独自の認証ハンドラーを定義してプラグインを作成し、ArchivesSpace インスタンスでそれを使用するよう設定することで、その他のパスワードベースのユーザーディレクトリに対して認証を行うこともできます。独自のハンドラーを作成したくない場合は、OAUTH ユーザー認証を使用する[プラグイン](https://github.com/lyrasis/aspace-oauth)を ArchivesSpace のインストール環境に追加できます。

## プラグインで使用する新しい認証ハンドラークラスの作成

認証ハンドラーは、いくつかの主要なメソッドを実装するクラスにすぎません。

- `initialize(opts)` -- システムの設定で指定された設定ブロックを受け取るオブジェクトコンストラクター。
- `name` -- ハンドラーのインスタンスを識別する文字列を返すだけの引数なしメソッド。この文字列の形式は重要ではありません。これは、ユーザーが最後に正常に認証した認証ソースを判別できるようにするため、（ArchivesSpace データベース内の）ユーザー属性として保存されるだけです。
- `authenticate(username, password)` -- `username` に対する `password` が正しいかどうかを確認するメソッド。パスワードが正しい場合は `JSONModel(:user)` のインスタンスを返します。それ以外の場合は `nil` を返します。

ログイン試行ごとにハンドラーの新しいインスタンスが作成されるため、実装で並行処理を扱う必要はありません。

`authenticate` メソッドは、指定されたパスワードが正しいかどうかを確認するために必要な処理を任意に実行できます。ただし、`nil` または `JSONModel(:user)` のインスタンスのいずれかを返すという制約があります。

`JSONModel(:user)` クラス（JSON スキーマは `common/schemas/user.rb` に定義）は、システムがユーザーに必要とするプロパティのセットを定義します。`JSONModel(:user)` オブジェクトを返すと、その値が使用され、ArchivesSpace ユーザーが作成されます（同じ名前のユーザーがまだ存在しない場合）、または既存のユーザーが更新されます（既に登録されている場合）。

**注**: `The JSONModel(:user)` クラスは、指定された値を JSON スキーマに照らして検証し、問題がある場合は `JSONModel::ValidationException` をスローします。ハンドラー内でこれが発生した場合、例外がログに記録され、認証リクエストは失敗します。

### 骨格実装

ArchivesSpace にログインできるユーザーを格納したテーブルを含むデータベースが既にあるものとします。以下は、このデータベースに接続して認証に使用する認証ハンドラーの概略です。

```ruby
# For this example we'll use the Sequel database toolkit.  Note that
# this isn't necessary--you could use whatever database library you
# like here.
require 'sequel'

class MyDatabaseAuth

  # For easy access to the JSONModel(:user) class
  include JSONModel


  def initialize(definition)
    # Store the database connection details for use at
    # authentication time.
    @db_url = definition[:db_url] or raise "Need a value for :db_url"
  end


  # Just for informational purposes.  Return a string containing our
  # database URL.
  def name
    "MyDatabaseAuth - #{@db_url}"
  end


  def authenticate(username, password)
    # Open a connection to the database
    Sequel.connect(@db_url) do |db|

      # Check whether we have an entry for the given username
      # and password in our database's "users" table
      user = db[:users].filter(:username => username,
                                :password => password).
                        first

      if !user
        # The user couldn't be found, or their password was wrong.
        # Authentication failed.
        return nil
      end

      # Build and return a JSONModel(:user) instance from fields in the database
      JSONModel(:user).from_hash(:username => username,
                                  :name => user[:user_full_name])

    end
  end

end
```

新しい認証ハンドラーを使用するには、ArchivesSpace のプラグインアーキテクチャに追加して有効にする必要があります。ArchivesSpace のインストール環境の plugins ディレクトリに、たとえば our_auth という名前の新しいディレクトリを作成します。そのディレクトリ内に `backend/model/` ディレクトリ階層を作成し、新しいクラスファイルをそこに配置します。次に、新しいハンドラーを設定します。

## 設定の変更

ArchivesSpace に新しい認証ハンドラーを呼び出させるには、`config/config.rb` ファイルの `:authentication_sources` 設定ブロックに新しいエントリを追加します。

上記の例の設定は次のようになります。

```ruby
AppConfig[:authentication_sources] = [{
                                        :model => 'MyDatabaseAuth',
                                        :db_url => 'jdbc:mysql://localhost:3306/somedb?user=myuser&password=mypassword',
                                      }]
```

## プラグインを有効なプラグインの一覧に追加する

`config/config.rb` ファイルで AppConfig[:plugins] の設定を探し、そこに新しいプラグインへの参照を追加します。たとえば、our_auth という名前を付けた場合、AppConfig[:plugins] の設定は次のようになります。

AppConfig[:plugins] = ['local', 'hello_world', 'our_auth']

ArchivesSpace のインストール環境を再起動すると、新しいハンドラーに対して認証リクエストが送信されるようになります。
