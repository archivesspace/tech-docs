---
title: 開発
description: Tech Docsリポジトリのセットアップ、Webサイトのビルド、依存関係の更新、およびテストの実行方法について説明します
# This is the last page in the sidebar, so point to Home next instead of
# the Help Center which comes after this page in the sidebar
next:
  link: /
  label: ホーム
---

Tech Docsは、[Node.js](https://nodejs.org)で構築されたアプリケーションで、[Astro](https://astro.build/)とそのドキュメントサイトフレームワークである[Starlight](https://starlight.astro.build/)を使用しています。ソースコードは[GitHub](https://github.com/archivesspace/tech-docs)でホストされています。このサイトは静的にビルドされ、（暫定的に）[Cloudflare Pages](https://pages.cloudflare.com/)でホストされています。コンテンツは[Markdown](/about/authoring#markdown)で記述されます。ソースコードが変更されると、新しい静的ファイルが生成され、短時間後に公開されます。

## 依存関係

Tech Docsは、次のオープンソースソフトウェアに依存しています（バージョンについては`.nvmrc`および`package.json`を参照してください）。

1. [Node.js](https://nodejs.org) - JavaScriptの開発およびビルド環境です。`.nvmrc`に記載されたバージョンは、Cloudflare PagesのビルドイメージにおけるNode.jsのデフォルトバージョンを反映しています。
2. [Astro](https://astro.build/) - 「テンプレート」（Jekyll、Handlebars、Pugなど）ではなく、「コンポーネント」（React、Vue、Svelteなど）を概念的に基盤とする静的サイトジェネレーターです。
   1. [Starlight](https://starlight.astro.build/) - ドキュメントサイト向けのAstroプラグインおよびテーマです。
   2. [Sharp](https://sharp.pixelplumbing.com/) - Astroが使用する画像変換ライブラリです。
3. [Cypress](https://www.cypress.io/) - エンドツーエンドテストフレームワークです。
4. [Stylelint](https://stylelint.io/) - テキストエディターでローカルに使用され、テスト用に[CI](#cicd)でリモートに使用されるCSSリンターです。
   1. [stylelint-config-recommended](https://github.com/stylelint/stylelint-config-recommended) - リントルールの基本セットです。
   2. [postcss-html](https://github.com/ota-meshi/postcss-html) - HTML（および`.astro`ファイルを含むHTML類似形式）を解析するためのPostCSS構文です。
   3. [stylelint-config-html](https://github.com/ota-meshi/stylelint-config-html) - Stylelintが`.astro`ファイルを解析できるようにします。
5. [Prettier](https://prettier.io/) - テキストエディターでローカルに使用され、テスト用に[CI](#cicd)でリモートに使用されるソースコードフォーマッターです。
   1. [prettier-plugin-astro](https://github.com/withastro/prettier-plugin-astro) - コマンドライン経由でPrettierが`.astro`ファイルを解析できるようにします。

## ローカル開発

Tech Docsリポジトリをクローンし、プロジェクトの依存関係をインストールし、開発サーバーを起動することで、Tech Docsをローカルで実行できます。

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

[localhost:4321](http://localhost:4321)を開くと、ローカルで実行中のTech Docsを確認できます。ソースコードの変更はブラウザーに直ちに反映されます。

### サイトのビルド

サイトをビルドすると静的ファイルのセットが作成され、ビルド後は`dist`に格納されます。このファイルはローカルで提供するか、サーバーにデプロイできます。サイトのビルド時に、開発環境では検出されないエラーが表示されることがあります。

```sh
# Build the site and output it to dist/
npm run build
```

:::tip
ビルド後に`npm run preview`を実行すると、ビルド済みの出力を提供できます。
:::

### 利用可能な`npm`スクリプト

次のスクリプトは`package.json`経由で利用できます。コマンドラインでプロジェクトのルートから任意のスクリプトを実行するには、コマンドの先頭に`npm run`を付けます。例：`npm run start`。

- `start` -- Astro開発サーバーを実行します
- `build` -- 本番環境向けにTech Docsをビルドします
- `preview` -- 静的ビルドを提供します
- `astro` -- Astroのヘルプを表示します
- `test:dev` -- 開発モードでテストを実行します
- `test:prod` -- 本番モードでテストを実行します
- `test` -- デフォルトでは本番モードでテストを実行します
- `prettier:check` -- Prettierでフォーマットをチェックします
- `prettier:fix` -- Prettierで修正可能なフォーマットエラーを修正します
- `stylelint:check` -- StylelintでCSSをlintします
- `stylelint:fix` -- Stylelintで修正可能なCSS lintエラーを修正します

## ドキュメントページ

ドキュメントページは、Starlightの`docs`コンテンツコレクションを使用して実装されています。ソースファイルは`src/content/docs/`にあり、通常のAstro静的ビルド出力の一環として、Starlightがルートを生成します（個別のドキュメントビルド手順はありません）。サイドバー階層は`src/siteNavigation.json`で構成します。コピー＆ペースト用テンプレートと執筆者向けフィールドの簡潔な説明については、[YAML frontmatter](/about/authoring#yaml-frontmatter)を参照してください。

### ドキュメントページの追加

新しいドキュメントページを追加するには、次の手順を実行します。

1. `src/content/docs/`配下の適切なドキュメントセクションディレクトリにMarkdownファイルを作成します。
2. サイドバーに意図したとおり表示されるように、`src/siteNavigation.json`の該当セクションの適切な位置かつ正しい順序にそのページを追加します。
3. 新しいページがセクションの最初のページになった場合は、`src/components/HomePage.astro`にある対応するホームページheroリンクを更新し、セクションリンクが新しい最初のページを指すようにします。

### レガシー`index.md`ページ

一部のセクションディレクトリには、旧Tech Docsサイトから引き継いだレガシー`index.md`ページがまだ含まれています。これらのページはルーティングできます（たとえば`/architecture`および`/architecture/index`）。ただし、`src/siteNavigation.json`に列挙されていないため、サイドバーには含まれません。

### ドキュメントコンテンツコレクションとスキーマ

`src/content.config.ts`では、`docs`コレクションが`docsLoader()`および[Starlightのfrontmatterスキーマ](https://starlight.astro.build/reference/frontmatter/)を`docsSchema()`経由で使用し、`issueUrl`および`issueText`を追加して拡張しています。Frontmatterはビルド時に検証されます。Starlightには`title`が必要です。ページに特定の要件がない限り、その他のキーは任意です。

| フィールド        | 必須   | 用途                                                                                                                                                                                                                                |
| ----------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`           | はい   | レイアウト、ブラウザータブ、およびメタデータに表示するページタイトルです。                                                                                                                                                          |
| `description`     | いいえ | SEO、検索、およびソーシャルプレビュー用の短い要約です。ほとんどのページで設定されますが、一部のページ（たとえば[スタッフインターフェイス](/architecture/frontend)、[404](/404)）では省略されています。                              |
| `slug`            | いいえ | ファイルパスから派生させる代わりにURLセグメントを上書きします。                                                                                                                                                                     |
| `editUrl`         | いいえ | 「ページを編集」URLを上書きするか、`false`にしてリンクを非表示にします（たとえば[404](/404)）。                                                                                                                                     |
| `head`            | いいえ | ドキュメントのhead用の追加タグ（meta、link、カスタムタイトルなど）です。                                                                                                                                                            |
| `tableOfContents` | いいえ | 目次です。`false`で非表示にするか、`{ minHeadingLevel, maxHeadingLevel }`で範囲を調整します。                                                                                                                                       |
| `template`        | いいえ | Starlightレイアウトテンプレートです（たとえば`splash`）。                                                                                                                                                                           |
| `hero`            | いいえ | splashスタイルページのhero領域です（`title`、`tagline`、任意の`image`、`actions`など）。                                                                                                                                            |
| `banner`          | いいえ | ページコンテンツ上部の任意のバナーです。                                                                                                                                                                                            |
| `lastUpdated`     | いいえ | 表示する最終更新日を上書きするか、`false`で非表示にします。                                                                                                                                                                         |
| `prev`            | いいえ | 前のページネーションリンクです。`false`、文字列ラベル、または`{ link, label }`を指定できます。                                                                                                                                      |
| `next`            | いいえ | 次のページネーションリンクです。`false`、文字列ラベル、または`{ link, label }`を指定できます。たとえば、[開発](/about/development)では、サイドバー内で後にある外部Help Centerエントリではなく、次をホームにするよう設定しています。 |
| `pagefind`        | いいえ | `false`に設定すると、Pagefindインデックスからページを除外します。                                                                                                                                                                   |
| `draft`           | いいえ | `true`の場合、本番ビルドからページを除外します。                                                                                                                                                                                    |
| `sidebar`         | いいえ | ページごとのサイドバーラベル、順序、バッジ、`hidden`、またはリンク`attrs`です。メインサイドバーの構造は`src/siteNavigation.json`で設定します。                                                                                      |
| `issueUrl`        | いいえ | フッターの「問題を報告」リンクのURL、または`false`で非表示にします。省略した場合のデフォルトは`src/content.config.ts`にあります。著者は明示的に設定できます（[YAML frontmatter](/about/authoring#yaml-frontmatter)を参照）。        |
| `issueText`       | いいえ | フッターリンクのラベルテキストです。省略した場合のデフォルトは`src/content.config.ts`にあります。著者は明示的に設定できます（[YAML frontmatter](/about/authoring#yaml-frontmatter)を参照）。                                        |

### ドキュメントルート

- URLは、frontmatterで`slug`が設定されていない限り、`src/content/docs/`内のファイルパスから派生します。
- 前/次のページネーションは、frontmatterで`prev`/`next`が上書きされていない限り、サイドバー順序から派生します。

### ドキュメントUIコンポーネント

| 領域                                                              | 場所                                                                                                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| サイドバー階層とグループ化                                        | `src/siteNavigation.json`                                                                                                |
| デフォルトのドキュメントページタイトルレンダリング                | `src/components/CustomPageTitle.astro`（ブログ以外のルートでは、Starlightのデフォルト`PageTitle`にフォールバックします） |
| フッターのメタデータ/ナビゲーション（編集リンク、問題リンクなど） | `src/components/overrides/Footer.astro`、`src/components/overrides/EditLink.astro`、`src/components/IssueLink.astro`     |

### ドキュメントテスト

ドキュメントページの動作はCypressでテストされており、主に`cypress/e2e/content-pages.cy.js`（サイドバー、目次、フッターメタデータリンク、およびページネーション）を対象としています。

## Blog

[blog](/blog)は、docsコレクションと並んでAstroコンテンツコレクションとして実装されています。投稿ソースファイルは`src/content/blog/`にあり、ルートは`src/pages/blog/`配下にあります。個別のblogビルド手順はなく、blogページは通常のAstro静的出力の一部であり、サイト検索（[検索](#search)）では他のHTMLと同様にインデックスが作成されます。ファイルの配置場所とfrontmatterの例については、[コンテンツの執筆](/about/authoring#where-pages-go)および[YAML frontmatter](/about/authoring#yaml-frontmatter)を参照してください。

### Blog投稿の追加

新しいBlog投稿を追加するには、必須のfrontmatterフィールド（`title`、`metaDescription`、`pubDate`、`authors`）を指定して`src/content/blog/`に新しいMarkdownファイルを作成します。

必要に応じて任意フィールド（`teaser`および`updatedDate`）も追加できます。Blog投稿に`src/siteNavigation.json`の変更は必要ありません。有効なコレクション内のファイルは、サイトのビルド時に自動的に含まれます。

### Blogコンテンツコレクションとスキーマ

`blog`コレクションは、Zodスキーマを使用して`src/content.config.ts`に登録されています。Frontmatterはビルド時に検証されます。frontmatterフィールドを追加または名前変更する場合は、そのスキーマと`entry.data`のすべての利用箇所（Blogページ、middleware、およびテスト）を更新する必要があります。

| フィールド        | 必須   | 用途                                                                                                                                                                                                                                      |
| ----------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`           | はい   | 投稿ページおよびインデックスカードの投稿見出しです。表示用のHTMLを含めることができます。ドキュメントの`<title>`および前/次のページネーションラベルは、`title`からHTMLを**除去**します。                                                   |
| `metaDescription` | はい   | ページのmeta description（SEO）用の短い要約です。`teaser`を省略した場合は、インデックスのティーザー本文として使用されます。                                                                                                               |
| `teaser`          | いいえ | Blogインデックスカード用のHTMLまたはプレーンテキスト（`set:html`）です。リンクまたは軽量なHTMLにはこれを使用することを推奨します。タブタイトルとページネーションに影響する場合は、`title`にプレーンテキストを使用することが最も安全です。 |
| `pubDate`         | はい   | 公開日です。このフィールドで投稿を並べ替え、新しいものを先に表示します。frontmatterから解析され、インデックスおよび投稿ヘッダーに**UTC**で表示されます。                                                                                  |
| `authors`         | はい   | 著者表示名の配列です。インデックスおよび投稿ページではカンマ区切りで表示されます。                                                                                                                                                        |
| `updatedDate`     | いいえ | 任意の改訂日（`YYYY-MM-DD`）です。frontmatterに保存されますが、現在は**UIには表示されません**。将来の表示または執筆テンプレートとの整合性のために使用できます。                                                                           |

### Blogルート

- `src/pages/blog/index.astro` — Blogの`/blog`インデックスです。投稿を読み込み、`pubDate`の降順で並べ替え、インデックスUIにデータを渡します。
- `src/pages/blog/[id].astro` — 個別投稿です。`getStaticPaths`はコレクションから取得されるため、新しい有効な投稿は次回のビルドに表示されます。

### Blogルートmiddleware

`src/blogRouteData.js`は、Blogルート用のStarlight route middlewareです。投稿ページに`pubDate`、`authors`、`postTitle`を挿入し、前/次のページネーションを設定します（古い投稿を「前へ」、新しい投稿を「次へ」とします）。ページネーションラベルでは、HTMLを除去したタイトルを使用します。

### Blog UIコンポーネント

| 領域                                 | 場所                                                                          |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| インデックスリストとカード           | `src/components/BlogIndex.astro`                                              |
| インデックスページタイトル           | `src/components/BlogIndexTitleHeader.astro`                                   |
| 投稿タイトル、日付、著者、戻るリンク | `src/components/BlogPostTitleHeader.astro`、`src/components/BackToBlog.astro` |
| デフォルトタイトルとBlogタイトル     | `src/components/CustomPageTitle.astro`                                        |
| ヘッダー「Blog」リンク               | `src/components/overrides/Header.astro`                                       |
| Blogレイアウト/サイドバー動作        | `src/components/overrides/PageFrame.astro`                                    |

### Blogテスト

エンドツーエンドテストは`cypress/e2e/blog.cy.js`にあります。Blogのmarkup、URL、または表示動作を変更する場合は、これらのテストを更新してください。

## 検索

サイト検索は[Starlightの機能](https://starlight.astro.build/guides/site-search/)です。

> デフォルトでは、Starlightサイトには[Pagefind](https://pagefind.app/)を利用した全文検索が含まれています。Pagefindは高速で低帯域幅の静的サイト向け検索ツールです。
>
> 検索を有効にするために設定は必要ありません。サイトをビルドしてデプロイし、サイトヘッダーの検索バーを使用してコンテンツを検索してください。

:::note
検索は開発サーバーではなく、本番ビルドでのみ実行されます。
:::

## テーマのカスタマイズ

Starlightは、次のようなさまざまな方法でカスタマイズできます。

- [設定](https://starlight.astro.build/guides/customization/) -- `astro.config.mjs`を参照してください
- [CSS](https://starlight.astro.build/guides/css-and-tailwind/) -- `src/styles/custom.css`を参照してください
- [コンポーネント](https://starlight.astro.build/guides/overriding-components/) -- `src/components`を参照してください

## 静的アセット

### 画像

ほとんどの画像ファイルは`src/images`に保存する必要があります。これにより、パフォーマンスの最適化を含む[Astroによる処理](https://docs.astro.build/en/guides/images/)が可能になります。

Astroで処理する必要がない画像（faviconなど）は`public`に保存する必要があります。

:::note[すべてのコンテンツ画像には`src/images`を使用してください]
Tech Docsコンテンツで使用するすべての画像を`src/images`に配置してください。
:::

### `public`ディレクトリ

`public`に配置したファイルはAstroで処理されません。これらは出力に直接コピーされ、サイトのルートから利用できます。たとえば、`public/favicon.svg`は`docs.archivesspace.org/favicon.svg`として利用でき、`public/example/slides.pdf`は`docs.archivesspace.org/example/slides.pdf`として利用できます。

## Mermaid図

Tech Docsは、ドキュメントとBlogコンテンツの両方でMermaid図をサポートしています（執筆構文については、[コンテンツの執筆](/about/authoring#diagrams)を参照）。Mermaidはテキストから図を生成するツールです。著者がコードフェンス内に図定義を記述すると、Mermaidがブラウザー上でテキストをSVG図に変換します。これは、Starlightが[Expressive Code](https://expressive-code.com/)で静的な構文強調表示コードスニペットとしてレンダリングする通常のフェンスコードブロックとは異なります。

### 実装

1. ランタイムロジックは`src/lib/mermaid.ts`にあります。
2. ランタイムは、Starlightのページフレームoverrideにある`src/components/overrides/PageFrame.astro`から読み込まれます。
3. Mermaidフェンスはランタイム時に後処理され、SVG図としてレンダリングされます。

### テーマ動作

- Mermaidテーマはサイトテーマ（`<html>`の`data-theme`）から導出されます。
  - ダークモード => Mermaid `dark`
  - 非ダークモード => Mermaid `default`
- `src/lib/mermaid.ts`内の`MutationObserver`は`data-theme`の変更を監視し、テーマ切り替え後に色が更新されるよう既存のMermaid図を再レンダリングします。
- `initializeMermaidRuntime()`では、デフォルトスタイルよりアクセシビリティを向上させるため、Mermaidテキストの色を明示的に設定します。
  - ダークモードのテキスト：`#fff`
  - ライトモードのテキスト：`#000`

### 保守に関する注意事項

- 将来のアップグレードでStarlight/Expressive Code markupが変更された場合は、`src/lib/mermaid.ts`内のMermaidセレクター/解析を更新してください（特に`pre[data-language="mermaid"]`および`.ec-line .code`）。
- レイアウトレベルのスクリプト読み込みが変更された場合は、markdownコンテンツを含むページで`src/components/overrides/PageFrame.astro`が`src/lib/mermaid.ts`を読み込むようにしてください。
- Mermaidのレンダリング動作またはmarkupが変更された場合は、`cypress/e2e/mermaid.cy.js`のCypressカバレッジを更新してください。

```astro title="src/components/overrides/Example.astro" del="../../images" ins="@images"
---
import relativeA from '../../images/A_logo.svg' // no alias
import aliasA from '@images/A_logo.svg' // alias
---
```

## Sitemap

Starlightには組み込みの[sitemapサポート](https://starlight.astro.build/guides/customization/#enable-sitemap)があり、トップレベルの`site`キーを`astro.config.mjs`で設定すると有効になります。このキーは、Tech Docsが[ビルド](#building-the-site)されるときに`/sitemap-index.xml`および`/sitemap-0.xml`を生成し、各ページの`<head>`にsitemapリンクを追加します。`public/robots.txt`もこのsitemapを参照します。

## テスト

### エンドツーエンド

Tech Docsでは、基盤となるStarlightフレームワークのカスタマイズやその他のプロジェクト要件に対するエンドツーエンドテストに[Cypress](https://www.cypress.io/)を使用しています。エンドツーエンドテストは`cypress/e2e`にあります。

まず、サイトをビルドして提供することで、Cypressテストをローカルで実行できます。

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

Tech Docsコードベースのほぼすべてのファイルは、一貫した可読性と構文を確保するために[Prettier](https://prettier.io/)でフォーマットされます。フォーマットエラーを検出し、可能な場合は自動修正するには、ローカルでPrettierを実行します。

```sh
# Check formatting of .md, .css, .astro, .js, .yml, etc. files
npm run prettier:check

# Fix any errors that can be overwritten automatically
npm run prettier:fix
```

すべてのCSSファイル（`.css`および`.astro`ファイル）は、エラーの回避と規約の適用に役立つよう[Stylelint](https://stylelint.io/)でlintされています。lintエラーを検出し、可能な場合は自動修正するには、ローカルでStylelintを実行します。

```sh
# Check all CSS
npm run stylelint:check

# Fix any errors that can be overwritten automatically
npm run stylelint:fix
```

### CI/CD

新しい変更がコードベースに受け入れられる前に、[エンドツーエンド](#end-to-end)テストおよび[コードスタイル](#code-style)テストが成功している必要があります。Tech Docsは継続的インテグレーションおよび継続的デリバリー（CI/CD）プラットフォームとして[GitHub Actions](https://docs.github.com/en/actions)を使用し、テストおよびデプロイプロセスを自動化しています。テストは`.github/workflows/`内のyamlファイルで定義され、新しい変更が提案されると自動的に実行されます。

## npm依存関係の更新

npm依存関係を更新するには、次のコマンドをローカルで実行し、その後変更をupstreamにpushします。

```sh
# List outdated dependencies
npm outdated

# Update dependencies
npm update
```

## インポートエイリアス

Astroは、長い相対インポートパスの記述を簡略化するショートカットを提供する[インポートエイリアス](https://docs.astro.build/en/guides/imports/#aliases)をサポートしています。
