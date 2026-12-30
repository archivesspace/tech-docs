---
title: 開発
description: このページでは、tech-docsリポジトリのセットアップ、Webサイトのビルド、依存関係の更新、およびテストの実行方法について説明します
# This is the last page in the sidebar, so point to Home next instead of
# the Help Center which comes after this page in the sidebar
next:
  link: /
  label: ホーム
---

Tech Docsは、[Astro](https://astro.build/)とそのドキュメントサイトフレームワークである[Starlight](https://starlight.astro.build/)を使用して構築された[Node.js](https://nodejs.org)アプリケーションです。ソースコードは[GitHub](https://github.com/archivesspace/tech-docs)でホストされています。このサイトは静的にビルドされ、（暫定的に）[Cloudflare Pages](https://pages.cloudflare.com/)経由でホストされています。コンテンツは[Markdown](/about/authoring#markdown)で記述します。ソースコードに変更があると、新しい静的ファイルのセットが生成され、直後に公開されます。

## 依存関係

Tech Docsは、次に示すオープンソースソフトウェアに依存しています（バージョンについては`.nvmrc`と`package.json`を参照）。

1. [Node.js](https://nodejs.org) - JavaScriptの開発およびビルド環境。`.nvmrc`に記載されたバージョンは、Cloudflare PagesビルドイメージにおけるNode.jsのデフォルトバージョンを示します
2. [Astro](https://astro.build/) - 「テンプレート」（Jekyll、Handlebars、Pugなど）ではなく、「コンポーネント」（React、Vue、Svelteなど）を概念的な基盤とする静的サイトジェネレーター
   1. [Starlight](https://starlight.astro.build/) - ドキュメントサイト向けのAstroプラグインおよびテーマ
   2. [Sharp](https://sharp.pixelplumbing.com/) - Astroが使用する画像変換ライブラリ
3. [Cypress](https://www.cypress.io/) - エンドツーエンドテストフレームワーク
4. [Stylelint](https://stylelint.io/) - ローカルのテキストエディターおよびリモートの[CI](#cicd)でテストに使用されるCSSリンター
   1. [stylelint-config-recommended](https://github.com/stylelint/stylelint-config-recommended) - リントルールの基本セット
   2. [postcss-html](https://github.com/ota-meshi/postcss-html) - HTML（および.astroファイルを含むHTMLライクな形式）を解析するためのPostCSS構文
   3. [stylelint-config-html](https://github.com/ota-meshi/stylelint-config-html) - Stylelintが.astroファイルを解析できるようにします
5. [Prettier](https://prettier.io/) - ローカルのテキストエディターおよびリモートの[CI](#cicd)でテストに使用されるソースコードフォーマッター
   1. [prettier-plugin-astro](https://github.com/withastro/prettier-plugin-astro) - コマンドライン経由でPrettierが.astroファイルを解析できるようにします

## ローカル開発

Tech Docsリポジトリをクローンし、プロジェクトの依存関係をインストールし、開発サーバーを起動して、Tech Docsをローカルで実行します。

```sh
# Requires git and Node.js

# Clone Tech Docs and move to it
git clone https://github.com/archivesspace/tech-docs.git
cd tech-docs

# Install dependencies
npm install

# Run dev server
npm start
```

次に[localhost:4321](http://localhost:4321)にアクセスすると、ローカルで動作しているTech Docsを確認できます。ソースコードを変更すると、ブラウザーに直ちに反映されます。

### サイトのビルド

サイトをビルドすると、ビルド後に`dist`内に配置される静的ファイルのセットが作成されます。このファイルをローカルで提供したり、サーバーにデプロイしたりできます。開発環境では検出されないエラーが、サイトのビルド時に表面化することがあります。

```sh
# Build the site and output it to dist/
npm run build
```

:::tip
ビルド後に`npm run preview`を実行すると、ビルド済みの出力を提供できます。
:::

### 利用可能な`npm`スクリプト

次のスクリプトは`package.json`で利用可能になります。コマンドラインでプロジェクトルートから任意のスクリプトを呼び出すには、コマンドの先頭に`npm run`を付けます。例：`npm run start`。

- `start` -- Astro開発サーバーを実行
- `build` -- 本番環境用にTech Docsをビルド
- `preview` -- 静的ビルドを提供
- `astro` -- Astroのヘルプを表示
- `test:dev` -- 開発モードでテストを実行
- `test:prod` -- 本番モードでテストを実行
- `test` -- 本番モードでテストを実行することを既定動作とする
- `prettier:check` -- Prettierで書式を確認
- `prettier:fix` -- Prettierで可能な書式エラーを修正
- `stylelint:check` -- StylelintでCSSを検査
- `stylelint:fix` -- Stylelintで可能なCSS検査エラーを修正

## ドキュメントページ

ドキュメントページは、Starlightの`docs`コンテンツコレクションを使用して実装されます。ソースファイルは`src/content/docs/`にあり、通常のAstro静的ビルド出力の一環としてStarlightがルートを生成します（個別のドキュメントビルド手順はありません）。サイドバー階層は`src/siteNavigation.json`で設定します。コピー＆ペースト可能なテンプレートと執筆者向けフィールドガイダンスの簡潔な説明については、[YAMLフロントマター](/about/authoring#yaml-frontmatter)を参照してください。

### ドキュメントページの追加

新しいドキュメントページを追加するには：

1. `src/content/docs/`配下の適切なドキュメントセクションディレクトリにMarkdownファイルを作成します。
2. サイドバーナビゲーションに意図したとおり表示されるよう、そのページを適切なセクションおよび適切な順序で`src/siteNavigation.json`に追加します。
3. 新しいページがセクションの最初のページになる場合は、対応するホームページのヒーローリンクを`src/components/HomePage.astro`で更新し、セクションリンクが新しい最初のページを指すようにします。

### 旧形式の`index.md`ページ

一部のセクションディレクトリには、旧Tech Docsサイトの旧形式の`index.md`ページが残っています。これらのページもルーティングできます（たとえば`/architecture`および`/architecture/index`）。ただし、`src/siteNavigation.json`に記載されていないため、サイドバーには含まれません。

### ドキュメントコンテンツコレクションとスキーマ

`src/content.config.ts`では、`docs`コレクションが`docsLoader()`と、[Starlightのフロントマタースキーマ](https://starlight.astro.build/reference/frontmatter/)を使用する`docsSchema()`を通じて、`issueUrl`および`issueText`で拡張したものを使用します。フロントマターはビルド時に検証されます。Starlightでは`title`が必須です。ページに特定の要件がない限り、その他のキーは任意です。

| フィールド        | 必須   | 用途                                                                                                                                                                                                                     |
| ----------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `title`           | はい   | レイアウト、ブラウザーのタブ、およびメタデータに表示されるページタイトル。                                                                                                                                               |
| `description`     | いいえ | SEO、検索、およびソーシャルプレビュー用の短い要約。ほとんどのページで設定します。一部のページ（たとえば[スタッフインターフェイス](/architecture/frontend)、[404](/404)）では省略します。                                 |
| `slug`            | いいえ | ファイルパスから導出する代わりに、URLセグメントを上書きします。                                                                                                                                                          |
| `editUrl`         | いいえ | 「ページを編集」URLを上書きするか、リンクを非表示にする場合は`false`（たとえば[404](/404)）。                                                                                                                            |
| `head`            | いいえ | ドキュメントのhead（meta、link、カスタムタイトルなど）に追加するタグ。                                                                                                                                                   |
| `tableOfContents` | いいえ | 目次：非表示にする場合は`false`、範囲を調整する場合は`{ minHeadingLevel, maxHeadingLevel }`。                                                                                                                            |
| `template`        | いいえ | Starlightレイアウトテンプレート（たとえば`splash`）。                                                                                                                                                                    |
| `hero`            | いいえ | splashスタイルのページ用ヒーロー領域（`title`、`tagline`、任意の`image`、`actions`など）。                                                                                                                               |
| `banner`          | いいえ | ページコンテンツの上に表示される任意のバナー。                                                                                                                                                                           |
| `lastUpdated`     | いいえ | 表示される最終更新日を上書きするか、非表示にする場合は`false`。                                                                                                                                                          |
| `prev`            | いいえ | 前ページへのページネーションリンク：`false`、文字列ラベル、または`{ link, label }`。                                                                                                                                     |
| `next`            | いいえ | 次ページへのページネーションリンク：`false`、文字列ラベル、または`{ link, label }`。たとえば、[開発](/about/development)では、サイドバーの次にある外部Help Center項目ではなく、ホームへ進むように設定しています。        |
| `pagefind`        | いいえ | ページをPagefindインデックスから除外する場合は`false`。                                                                                                                                                                  |
| `draft`           | いいえ | `true`の場合、本番ビルドからページを除外します。                                                                                                                                                                         |
| `sidebar`         | いいえ | ページ単位のサイドバーラベル、順序、バッジ、`hidden`、またはリンクの`attrs`。主サイドバー構造は`src/siteNavigation.json`で設定します。                                                                                   |
| `issueUrl`        | いいえ | フッターの「問題を報告」リンクのURL、または非表示にする場合は`false`。省略時の既定値は`src/content.config.ts`にあります。執筆者は明示的に設定できます（[YAMLフロントマター](/about/authoring#yaml-frontmatter)を参照）。 |
| `issueText`       | いいえ | フッターのリンクのラベルテキスト。省略時の既定値は`src/content.config.ts`にあります。執筆者は明示的に設定できます（[YAMLフロントマター](/about/authoring#yaml-frontmatter)を参照）。                                     |

### ドキュメントルート

- URLは、フロントマターで`slug`が設定されていない限り、`src/content/docs/`内のファイルパスから導出されます。
- 前後ページへのページネーションは、フロントマターで`prev`/`next`が上書きされない限り、サイドバーの順序から導出されます。

### ドキュメントUIコンポーネント

| 領域                                                              | 場所                                                                                                                 |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| サイドバー階層とグループ化                                        | `src/siteNavigation.json`                                                                                            |
| デフォルトのドキュメントページタイトルのレンダリング              | `src/components/CustomPageTitle.astro`（ブログ以外のルートではStarlightの既定の`PageTitle`にフォールバック）         |
| フッターのメタデータ/ナビゲーション（編集リンク、問題リンクなど） | `src/components/overrides/Footer.astro`、`src/components/overrides/EditLink.astro`、`src/components/IssueLink.astro` |

### ドキュメントテスト

ドキュメントページの動作はCypressでテストしており、主に`cypress/e2e/content-pages.cy.js`（サイドバー、目次、フッターのメタデータリンク、およびページネーション）を対象にしています。

## ブログ

[ブログ](/blog)は、ドキュメントコレクションと並行するAstroコンテンツコレクションとして実装されています。投稿のソースファイルは`src/content/blog/`にあり、ルートは`src/pages/blog/`配下にあります。個別のブログビルド手順はありません。ブログページは通常のAstro静的出力の一部であり、サイト検索（[検索](#search)）は他のHTMLと同様にブログページにも対応します。ファイルの配置場所とフロントマターの例については、[コンテンツの執筆](/about/authoring#where-pages-go)および[YAMLフロントマター](/about/authoring#yaml-frontmatter)を参照してください。

### ブログ投稿の追加

新しいブログ投稿を追加するには、必須のフロントマターフィールド（`title`、`metaDescription`、`pubDate`、`authors`）を含む新しいMarkdownファイルを`src/content/blog/`に作成します。

必要に応じて任意フィールド（`teaser`および`updatedDate`）も追加できます。ブログ投稿では`src/siteNavigation.json`の変更は不要です。有効なファイルはコレクションに含まれ、サイトのビルド時に自動的に含まれます。

### ブログコンテンツコレクションとスキーマ

`blog`コレクションは、Zodスキーマを使用して`src/content.config.ts`に登録されています。フロントマターはビルド時に検証されます。フロントマターフィールドを追加または名前変更する場合は、そのスキーマと、`entry.data`のすべての利用箇所（ブログページ、ミドルウェア、およびテスト）を更新する必要があります。

| フィールド        | 必須   | 用途                                                                                                                                                                                                                      |
| ----------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`           | はい   | 投稿ページおよびインデックスカードの見出し。表示用にHTMLを含めることができます。ドキュメントの`<title>`および前後ページネーションラベルは、`title`からHTMLを**除去**します。                                              |
| `metaDescription` | はい   | ページのメタ説明（SEO）用の短い要約。`teaser`が省略された場合、インデックスのティザー文字列として使用します。                                                                                                             |
| `teaser`          | いいえ | ブログインデックスカード用のHTMLまたはプレーンテキスト（`set:html`）。リンクや軽度のHTMLにはこちらを使用することを推奨します。タブタイトルとページネーションに影響する箇所では、プレーンテキストの`title`が最も安全です。 |
| `pubDate`         | はい   | 公開日。このフィールドを基準に投稿を新しい順に並べます。フロントマターから解析し、インデックスおよび投稿ヘッダーでは**UTC**で表示します。                                                                                 |
| `authors`         | はい   | 著者表示名の配列。インデックスおよび投稿ページではカンマ区切りで表示します。                                                                                                                                              |
| `updatedDate`     | いいえ | 任意の改訂日（`YYYY-MM-DD`）。フロントマターに保存しますが、現時点ではUIには**表示しません**。将来の表示または執筆テンプレートとの整合性に役立ちます。                                                                    |

### ブログルート

- `src/pages/blog/index.astro` — `/blog`インデックス。投稿を読み込み、`pubDate`の降順で並べ替え、インデックスUIにデータを渡します。
- `src/pages/blog/[id].astro` — 個別投稿。`getStaticPaths`はコレクションから取得するため、有効な新規投稿は次回ビルド時に表示されます。

### ブログルートミドルウェア

`src/blogRouteData.js`はブログルート用のStarlightルートミドルウェアです。投稿ページに`pubDate`、`authors`、`postTitle`を注入し、前後ページネーションを設定します（古い投稿を「前へ」、新しい投稿を「次へ」）。ページネーションラベルではHTMLを除去したタイトルを使用します。

### ブログUIコンポーネント

| 領域                                 | 場所                                                                          |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| インデックス一覧とカード             | `src/components/BlogIndex.astro`                                              |
| インデックスページのタイトル         | `src/components/BlogIndexTitleHeader.astro`                                   |
| 投稿タイトル、日付、著者、戻るリンク | `src/components/BlogPostTitleHeader.astro`、`src/components/BackToBlog.astro` |
| デフォルトとブログのタイトル         | `src/components/CustomPageTitle.astro`                                        |
| ヘッダーの「ブログ」リンク           | `src/components/overrides/Header.astro`                                       |
| ブログレイアウト/サイドバーの動作    | `src/components/overrides/PageFrame.astro`                                    |

### ブログテスト

エンドツーエンドテストは`cypress/e2e/blog.cy.js`にあります。ブログのマークアップ、URL、または表示動作を変更する場合は、これらのテストを更新してください。

## 検索

サイト検索は[Starlightの機能](https://starlight.astro.build/guides/site-search/)です。

> デフォルトでは、Starlightサイトには[Pagefind](https://pagefind.app/)を利用した全文検索が含まれています。Pagefindは高速で低帯域幅の静的サイト検索ツールです。
>
> 検索を有効にするための設定は不要です。サイトをビルドしてデプロイし、サイトヘッダーの検索バーを使用してコンテンツを検索します。

:::note
検索は開発サーバーではなく、本番ビルドでのみ実行されます。
:::

## テーマのカスタマイズ

Starlightは、次のようなさまざまな方法でカスタマイズできます。

- [設定](https://starlight.astro.build/guides/customization/) -- `astro.config.mjs`を参照
- [CSS](https://starlight.astro.build/guides/css-and-tailwind/) -- `src/styles/custom.css`を参照
- [コンポーネント](https://starlight.astro.build/guides/overriding-components/) -- `src/components`を参照

## 静的アセット

### 画像

ほとんどの画像ファイルは`src/images`に保存する必要があります。これにより、パフォーマンス最適化を含む[Astroによる処理](https://docs.astro.build/en/guides/images/)が可能になります。

Astroで処理する必要のないファビコンなどの画像は、`public`に保存する必要があります。

:::note[すべてのコンテンツ画像には`src/images`を使用]
Tech Docsコンテンツで使用するすべての画像を`src/images`に配置してください。
:::

### `public`ディレクトリ

`public`に配置されたファイルはAstroで処理されません。ファイルは出力先に直接コピーされ、サイトのルートから利用できるようになります。たとえば、`public/favicon.svg`は`docs.archivesspace.org/favicon.svg`として利用でき、`public/example/slides.pdf`は`docs.archivesspace.org/example/slides.pdf`として利用できます。

## Mermaid図

Tech Docsは、ドキュメントとブログコンテンツの両方でMermaid図をサポートしています（執筆構文については[コンテンツの執筆](/about/authoring#diagrams)を参照）。Mermaidはテキストから図を生成するツールです。執筆者はコードフェンス内に図の定義を記述し、Mermaidがブラウザー上でそのテキストをSVG図に変換します。これは、Starlightが[Expressive Code](https://expressive-code.com/)で静的な構文強調付きコードスニペットとしてレンダリングする通常のフェンス付きコードブロックとは異なります。

### 実装

1. ランタイムロジックは`src/lib/mermaid.ts`にあります。
2. ランタイムは、Starlightのページフレームオーバーライドである`src/components/overrides/PageFrame.astro`から読み込まれます。
3. Mermaidフェンスはランタイムで後処理され、SVG図としてレンダリングされます。

### テーマの動作

- Mermaidテーマはサイトテーマ（`<html>`の`data-theme`）から導出されます。
  - dark mode => Mermaid `dark`
  - non-dark modes => Mermaid `default`
- `src/lib/mermaid.ts`内の`MutationObserver`は`data-theme`の変更を監視し、既存のMermaid図を再レンダリングして、テーマ切り替え後に色が更新されるようにします。
- デフォルトスタイルよりアクセシビリティを向上させるため、`initializeMermaidRuntime()`でMermaidの文字色を明示的に設定します。
  - dark mode text: `#fff`
  - light mode text: `#000`

### メンテナンスに関する注意

- 将来のアップグレードでStarlight/Expressive Codeのマークアップが変更された場合は、`src/lib/mermaid.ts`内のMermaidセレクター/解析を更新します（特に`pre[data-language="mermaid"]`および`.ec-line .code`）。
- レイアウトレベルのスクリプト読み込みが変更された場合は、Markdownコンテンツが表示されるページで`src/components/overrides/PageFrame.astro`が`src/lib/mermaid.ts`を読み込むように維持します。
- Mermaidのレンダリング動作またはマークアップが変更された場合は、`cypress/e2e/mermaid.cy.js`のCypressテスト範囲を更新します。

## npm依存関係の更新

次のコマンドをローカルで実行してnpm依存関係を更新した後、変更を上流にプッシュします。

```sh
# List outdated dependencies
npm outdated

# Update dependencies
npm update
```

## インポートエイリアス

Astroは、長い相対インポートパスの記述を簡略化するショートカットを提供する[インポートエイリアス](https://docs.astro.build/en/guides/imports/#aliases)をサポートします。

```astro title="src/components/overrides/Example.astro" del="../../images" ins="@images"
---
import relativeA from '../../images/A_logo.svg' // no alias
import aliasA from '@images/A_logo.svg' // alias
---
```

## サイトマップ

Starlightには組み込みの[サイトマップサポート](https://starlight.astro.build/guides/customization/#enable-sitemap)があります。これは`astro.config.mjs`のトップレベルの`site`キーによって有効になります。このキーは、Tech Docsが[ビルド](#building-the-site)されるときに`/sitemap-index.xml`および`/sitemap-0.xml`を生成し、すべてのページの`<head>`にサイトマップリンクを追加します。`public/robots.txt`もサイトマップを参照します。

## テスト

### エンドツーエンド

Tech Docsは、基盤となるStarlightフレームワークに加えたカスタマイズやその他のプロジェクト要件をエンドツーエンドでテストするために[Cypress](https://www.cypress.io/)を使用します。エンドツーエンドテストは`cypress/e2e`にあります。

まずサイトをビルドして提供し、ローカルでCypressテストを実行します。

```sh
# Build the site
npm run build

# Serve the build output
npm run preview
```

次に、**別のターミナル**でテストを開始します。

```sh
# Run the tests
npm test
```

### コードスタイル

一貫した可読性と構文を確保するため、Tech Docsコードベースのほぼすべてのファイルが[Prettier](https://prettier.io/)によって整形されます。ローカルでPrettierを実行し、書式エラーを検出し、可能な場合は自動修正します。

```sh
# Check formatting of .md, .css, .astro, .js, .yml, etc. files
npm run prettier:check

# Fix any errors that can be overwritten automatically
npm run prettier:fix
```

`.css`および`.astro`ファイル内のすべてのCSSは、エラーを回避して規約を強制するために[Stylelint](https://stylelint.io/)で検査します。ローカルでStylelintを実行し、検査エラーを検出し、可能な場合は自動修正します。

```sh
# Check all CSS
npm run stylelint:check

# Fix any errors that can be overwritten automatically
npm run stylelint:fix
```

### CI/CD

新しい変更をコードベースに取り込む前に、[エンドツーエンド](#end-to-end)テストおよび[コードスタイル](#code-style)テストが合格する必要があります。Tech Docsは、テストおよびデプロイメントプロセスを自動化する継続的インテグレーションおよび継続的デリバリー（CI/CD）プラットフォームとして[GitHub Actions](https://docs.github.com/en/actions)を使用します。テストは`.github/workflows/`内のyamlファイルで定義され、新しい変更が提案されると自動的に実行されます。
