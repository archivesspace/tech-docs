---
title: Bower によるフロントエンドアセットの管理
description: コアプロジェクトに静的アセットを追加する方法を説明します。
---

このドキュメントは開発者向けであり、「frontend」アプリケーションにのみ適用されます。

コアプロジェクト（つまり、javascript、css、less ファイル）に静的アセットを追加する場合は、
対象とアップグレード時期を把握できるよう、`bower` を使用して追加およびインストールしてください。

ArchivesSpace に貢献する場合は、bower.json に含まれていないベンダーアセットのソースを
特定し、この手順に従って更新およびインストールしてください。

## 一般的なセットアップ

### 手順 1: npm をインストールする

たとえば OSX では、次のようにします。

```shell
brew install npm
```

### 手順 2: Bower をインストールする

```shell
npm install bower -g
```

### 手順 3: コンポーネントをインストールする

```shell
bower install
```

## ASpace Frontend（スタッフ UI）に静的アセットを追加する

### 手順 1: コンポーネントを追加する

```shell
bower install <PACKAGE NAME> --save
```

### 手順 2: Bower を Rails にマッピングする

    Edit the bower.json file to map the assets you want from bower_components
    to assets. See examples in bower.json
    This is kind of a hack to workaround:
    https://github.com/blittle/bower-installer/issues/75

### 手順 3: アセットをインストールする

```shell
alias npm-exec='PATH=$(npm bin):$PATH'
npm-exec bower-installer
```

### 手順 4: アセットを Git にコミットする

インストールしたアセットを Git にコミットします。bower.json とインストール済みファイルは
バージョン管理しますが、bower_components ディレクトリはバージョン管理しません。

### 本番環境！

`.js` 拡張子を持たないアセットを追加する場合は、frontend/config/environments/production.rb
に追加することを忘れないでください。
