# Japanese translation notes

## 2026-12-30 — `src/content/docs/ja/about/authoring.md`

- Added glossary entries: `Accession` → アクセッション, `Resource` → リソース, `Digital Object` → デジタルオブジェクト, and `Plugin` → プラグイン. These terms appear in the source and were translated using the standard ArchivesSpace Japanese UI terminology or established Japanese technical usage.
- Used 「補足」 for “Asides,” following the technical-documentation sense of a supplementary highlighted block rather than a literal translation.
- Used 「執筆規約」 for “Writing conventions,” and translated the sentence-level capitalization guidance as a neutral Japanese explanation.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/about/authoring.md`

- No new glossary terms were added. The existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Staff interface” was rendered as 「スタッフインターフェイス」 in the table because the Japanese section of the glossary does not yet contain a translation for that term. This follows the normal Japanese technical terminology convention but should be reviewed against the official ArchivesSpace Japanese UI if available.
- English source issues noted but not changed: `repostory` is misspelled in the frontmatter description; `bor improved accessibility` is misspelled in the Mermaid maintenance text.
- This translation is placed at `src/content/docs/ja/about/authoring.md` as specified in the output instructions, even though the supplied source file is `src/content/docs/about/development.md`.

## 2026-12-30 — `src/content/docs/ja/about/development.md`

- Filled the Japanese glossary entry: `Staff interface` → スタッフインターフェイス. This is the normal Japanese technical term for the internal authenticated application used to create and manage records.
- Uncertain wording: `middleware` and `markup` were left in English technical usage, following the source and common Japanese technical documentation conventions. `hero` was also retained as a technical UI term where it names a page-region concept.
- English source issues noted but not changed: `repostory` is misspelled in the frontmatter description, and `bor improved accessibility` is misspelled in the Mermaid maintenance text. The source also uses “last page in the sidebar” comments that are preserved as comments.

## 2026-12-30 — `src/content/docs/ja/administration/backup.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “demo database” was translated as 「デモデータベース」, following standard Japanese technical usage. “Dockerized database” was translated as 「Docker 化されたデータベース」. “dump” was translated as 「ダンプ」, and “indexers” as 「インデクサー」, in keeping with common Japanese technical terminology.
- English source issues noted but not changed: the note reads `_NEVER use the demo database in production._.` with a doubled period; “docker Desktop” is inconsistently capitalized; “directrory” is misspelled; and the source has no link on the italicized “Set up your MySQL database” text even though it appears to refer to another section.

## 2026-12-30 — `src/content/docs/ja/administration/docker.md`

- Added a Japanese glossary entry: `Public User Interface (PUI)` → `パブリックユーザーインターフェイス（PUI）`. The source uses this interface name, and the Japanese UI term follows the normal Japanese technical-documentation convention while preserving the English acronym.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Docker Desktop” was retained as the product name, and “solr” was normalized to the Japanese technical text convention as “Solr.” “Public User Interface” was translated using the newly filled glossary entry. The source's “Docker-based setup” was rendered as 「Dockerベースのセットアップ」, following common Japanese technical usage.
- English source issues noted but not changed: `documenentation` is misspelled; “run the any of the scripts” is grammatically incorrect; “The `stylesheets` directory contain” has a subject-verb agreement error; and the upgrade example says to change to the extracted `architecture` directory, while the surrounding configuration package and earlier text use `archivespace`.

## 2026-12-30 — `src/content/docs/ja/administration/getting_started.mdx`

- Added Japanese glossary entries: `Repository` → リポジトリ and `Backend` → バックエンド. These are standard Japanese technical terms used for ArchivesSpace's organizational record and core application/API component.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Manage repositories” was rendered as 「リポジトリの管理」, following the Japanese UI-style use of リポジトリ. “Public interface” was rendered as 「パブリックインターフェイス」 because the source does not use the glossary's acronymized PUI label in this location.
- English source issues noted but not changed: the source inconsistently writes `Jruby`, `JRuby`, and `java`; “Zip” and “zip” are used inconsistently; and Java 17/21 support is described in several places with slightly inconsistent phrasing.

## 2026-12-30 — `src/content/docs/ja/administration/index.md`

- No new glossary terms were added. The existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Administration basics” was rendered as 「管理の基本」, “Backup and recovery” as 「バックアップと復旧」, and “Re-creating indexes” as 「インデックスの再作成」. These are standard Japanese technical-documentation translations, but the exact institutional terminology should be reviewed.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/indexes.md`

- Added Japanese glossary entries for `Indexer` and `Reindex`. The chosen translations follow established Japanese technical usage already used in nearby translated documentation and provide concise terms for rebuilding or updating a Solr search index.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “soft reindex” and “full reindex” were translated distinctly to distinguish the incremental update strategy from the complete rebuild described in the source. “embedded Solr” was translated using the common Japanese technical wording for a bundled, in-process Solr instance.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/logrotate.md`

- No new glossary terms were added.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “log rotation” was translated as 「ログローテーション」, and `logrotate` was retained as the configuration utility name. This follows standard Japanese technical usage.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/passwords.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “demo database” was translated as 「デモデータベース」, following standard Japanese technical usage. “shutdown ArchivesSpace” was translated as 「ArchivesSpace をシャットダウンする」, following common Japanese technical usage.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/unix_daemon.md`

- No new glossary terms were added. The Japanese glossary contained no entries needed for this document, and the generic Unix/system administration terms used here do not require new glossary entries.
- Uncertain wording: “daemon” was rendered as 「デーモン」, “init script” as 「init スクリプト」, “run-level symbolic links” as 「ランレベルのシンボリックリンク」, and “Systemd unit file” as 「systemd ユニットファイル」. These are standard Japanese technical-documentation forms.
- English source issues noted but not changed: the sentence “For systems that use systemd you may wish to use a Systemd unit file for ArchivesSpace” lacks terminal punctuation, and the source refers to “Systemd” inconsistently with the lowercase `systemd` product name.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading_1_1_0.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “blend in seamlessly” was translated as 「問題なくシームレスに使用できる」 to convey that the default `indexer_url` works without further action. “Clustered configuration” was translated as 「クラスタ構成」 using standard Japanese technical terminology.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading_1_1_1.md`

- Added a Japanese glossary entry: `Archival Object` → `アーカイバルオブジェクト`. This matches the term used in the official ArchivesSpace Japanese UI locale.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “resequence” was translated as “reorder” and “rebuilding” as “rebuild” in the relevant Japanese technical terms. These terms convey the source's distinction between changing the stored hierarchy and rebuilding the technical ordering metadata.
- English source issues noted but not changed: “There is now method to resequence the trees” is grammatically incomplete and appears to omit “a”; the source also uses inconsistent spacing around the parenthetical counts.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading_1_5_0.md`

- Added Japanese glossary entries: `Top Container` → 最上位コンテナ and `Container Profile` → コンテナプロファイル. These match the terminology used in the official ArchivesSpace Japanese UI locale.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “validation name error” was left in English because it is a source error message or validation label rather than prose. “Container 1”, “Container 2”, and “Container 3” were retained as model-field labels. “Extent” was translated as 「数量」 in this context, following the Japanese UI's use of 数量 for the ArchivesSpace extent concept.
- English source issues noted but not changed: the source refers to “Archivists 1.5.0” where the surrounding text and product name indicate ArchivesSpace 1.5.0; “v 1.5.0” contains extra spacing; “validation name error” is unclear; and the source uses the phrase “A quick overview of the steps are” with incorrect subject-verb agreement.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading_2_1_0.md`

- Added Japanese glossary entries: `Container Model` → コンテナモデル and `Rights Statement` → 権利記述. Filled the existing `Migration` entry with 移行. These terms are used by ArchivesSpace and provide stable terminology for the container data model, rights metadata, and migration tooling.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Container Management Plugin” was retained as the proper component name rather than translated. “setup-database” was retained as a configuration/process label, following the rule against translating code and option names.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading_3_0_0.md`

- Added glossary entries for `Agent`, `Date`, and `Job`. These terms are recurring technical terms in the source and follow the Japanese ArchivesSpace UI terminology or standard Japanese technical usage.
- Uncertain wording: “dates of relationships between agents” was translated in the general form “agent relationship dates” to retain the source's relationship concept without inventing a narrower archival-science label. The plugin's job-mode labels were translated as user-facing Japanese labels, while code/configuration identifiers and the SQL statement were preserved unchanged.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/administration/upgrading.md`

- Added a Japanese glossary entry: `Reindex` → 再インデックス. This is a recurring technical term in the source and follows the concise Japanese technical terminology used in the existing index-related translation notes.
- Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “zip distribution” was translated as 「zip 配布版」, and “FULL reindex” as 「完全な再インデックス」, following standard Japanese technical-documentation usage. “locales” was translated as 「ロケール」 and retained in the familiar software-localization sense.
- English source issues noted but not changed: the source has a malformed/stray phrase, `... locales/provisioning/solr/#copy-the-config-files`, appended to the final sentence of the locales section; it also contains several typos and grammar errors in the Tomcat section, including “esentially,” “the any libraries,” “all you other,” “Make sure you MySQL,” “migration your database,” and “This will make sure your running.”

## 2026-12-30 — `src/content/docs/ja/administration/windows.md`

- No new glossary terms were added. The source uses standard Windows/Java/Apache terminology rather than recurring ArchivesSpace archival-science terms that require a glossary entry.
- Uncertain wording: “GUI monitor” and “shutdown hook” were translated using standard Japanese technical usage. UI labels such as “Start,” “Control Panel,” “Java,” “Edit,” “New,” and “OK” were translated as Japanese Windows interface wording where the source presents them as quoted labels.
- English source issues noted but not changed: “edit you %PATH% environment variable” contains a typo (“you” should be “your”); the source also inconsistently omits or includes a space before parenthetical examples in the Java path instructions.

## 2026-12-30 — `src/content/docs/ja/api/index.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused for recurring ArchivesSpace terms, including `Archival Object`, `Backend`, `Repository`, `Staff interface`, and `Top Container`.
- Uncertain wording: “allowlisting” was rendered as 「許可リスト登録」 to convey the current inclusive terminology while retaining 「ホワイトリスト登録」 from the source's preceding explanation. “Paginated endpoints” was rendered as 「ページネーションされたエンドポイント」, following standard Japanese technical usage.
- English source issues noted but not changed: the `curl` command in the introductory “Now you can make requests like this” example omits a closing double quotation mark; the shell examples also use `//` as a continuation line in several places. The source alternates between `Solr` and `SOLR`, and the pagination section contains the English-only placeholder “> Python example needed.”

## 2026-12-30 — `src/content/docs/ja/architecture/api.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable, including `Accession`, `Repository`, and `Backend`.
- Uncertain wording: “top-level record types,” “CRUD-style interactions,” and “session token” were rendered using standard Japanese technical-documentation forms. Their exact UI or API terminology should be reviewed if the project has established wording.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/backend.md`

- Added a Japanese glossary entry: `Subject` → the Japanese term for “subject term,” matching the official ArchivesSpace Japanese UI locale. This is more precise than a literal rendering of “subject.”
- Existing Japanese glossary entries were reused where applicable, including `Accession`, `Archival Object`, `Resource`, `Digital Object`, `Repository`, `Agent`, `Date`, and `Backend`.
- Uncertain wording: “nested records,” “mix-ins,” and “optimistic concurrency control” were rendered using standard Japanese technical-documentation forms. “Conceptual trickery” was rendered with the Japanese meaning “conceptual ingenuity” to preserve the source's intentionally informal framing.
- English source issues noted but not changed: “a HTTP request” uses the indefinite article incorrectly; “For example, A user” has inconsistent capitalization; “two part process” should ordinarily be hyphenated; and “A relationship is a link between two top-level records” is followed by a comma splice-like sentence beginning “where the link.” These do not change the translated meaning.

## 2026-12-30 — `src/content/docs/ja/architecture/database.md`

- Added Japanese glossary entries: `Digital Object Component` → デジタルオブジェクトコンポーネント, `Assessment` → アセスメント, `Event` → イベント, `Extent` → 数量, `Subrecord` → サブレコード, and `Supporting record` → 補助レコード. These terms recur in the database documentation and follow established Japanese technical or ArchivesSpace UI terminology.
- Filled existing Japanese glossary entries for `Location` → ロケーション, `Classification` → 分類, `Enumeration` → 列挙, `JSONModel` → JSONModel, and `Schema version` → スキーマバージョン.
- Uncertain wording: `Extent` was rendered as 「数量」 to match the terminology used in earlier ArchivesSpace Japanese translations and the Japanese UI. `Top Container` remains 「最上位コンテナ」 as defined in the existing glossary, while the source's database context sometimes uses the more literal storage-unit sense.
- English source issues noted but not changed: the source contains the sentence fragment “To retrieve all children (MySQL 8+):” without a following query in the supplied file, and `MysQL` is misspelled in “MysQL 5.7 and below.” The schema overview also uses “it's” instead of “its.” The source's table comments and SQL examples were preserved without correction.

## 2026-12-30 — `src/content/docs/ja/architecture/directories.md`

- Filled the Japanese glossary entry: `Indexer` → インデクサー. This is the established Japanese technical term for the background process that writes records into Solr and appears in both the directory heading and description.
- Existing Japanese glossary entries were reused where applicable, including `Backend`, `Staff interface`, and `Plugin`.
- Uncertain wording: “github io pages” was left as the source's product/site label and only the surrounding explanatory sentence was translated. “Docker proxy code” was translated as 「Docker proxyコード」 to preserve the source's component-name sense while applying Japanese technical spacing.
- English source issues noted but not changed: the source writes the directory name `selenium` in lowercase and the directory description says “selenium tests”; it uses lowercase `solr` in the directory description even though the product name is styled `Solr`; and the `_yard` description uses `github io` rather than a fully styled GitHub Pages label.

## 2026-12-30 — `src/content/docs/ja/architecture/frontend.md`

- No new glossary terms were added. The existing Japanese glossary entry for `Staff interface` was reused as 「スタッフインターフェイス」.
- Uncertain wording: “frontend/staff interface” was translated as 「フロントエンド／スタッフインターフェイス」. The slash preserves the source's paired naming while the existing glossary term is retained for the staff-facing application.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/index.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused for `Backend`, `Staff interface`, `Public User Interface (PUI)`, `Indexer`, and `JSONModel`.
- Uncertain wording: “public interface” was translated using the concise public-interface form in the overview, while the link title uses the fuller existing glossary form meaning “Public User Interface (PUI).” “Search indexing” and “Background Jobs” were translated using standard Japanese technical-documentation wording.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/jobs.md`

- Added Japanese glossary entries for `Background job`, `Background job queue`, `Job runner`, `Schema`, `Thread`, and `Concurrency`. These terms recur throughout the source and provide consistent Japanese terminology for the background-job architecture.
- Reused existing Japanese glossary entries for `Job`, `Plugin`, `JSONModel`, `Staff interface`, and `Backend` where applicable.
- Uncertain wording: UI labels enclosed in inline code were preserved in English according to the translation guardrail. The internal `JobRunner`/`BackgroundJobQueue` class and configuration identifiers were also preserved, while surrounding prose and human-facing headings were translated.
- English source issues noted but not changed: the source alternates between singular and plural wording for `Background Job`/`Background Jobs`; the UI label and prose use are intentionally preserved without attempting to normalize the source.

## 2026-12-30 — `src/content/docs/ja/architecture/jsonmodel.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused for `JSONModel`, `Digital Object`, `Repository`, `Backend`, and `Accession`.
- Uncertain wording: “Digital Object” was translated as 「デジタルオブジェクト」 using the existing glossary entry. “round-tripping” was rendered as 「往復変換」, and “common CRUD-style operations” as 「一般的な CRUD 形式の操作」, using standard Japanese technical-documentation wording.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/languages.md`

- Added glossary entry: `OAI harvester` → OAI ハーベスター. This is a technical ArchivesSpace component term, and the Japanese loanword follows the established technical usage of “harvester” while remaining distinct from `OAI-PMH` itself.
- Uncertain wording: “out of the box” was rendered as 「標準構成」 to convey the default bundled configuration without implying that Apache Derby is the only supplied database.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/oai-pmh.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable, including `Archival Object`, `Resource`, `Repository`, `Staff interface`, and `Public User Interface (PUI)`.
- Uncertain wording: “finding aid” was translated as 「検索手段」 to follow the ArchivesSpace Japanese UI locale's use of that term for `finding_aid_status`; “level of description” was translated as 「記述レベル」 using standard archival-documentation terminology. “sponsor” was retained in the general Japanese technical sense as 「スポンサー」.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/overview.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused for `Backend`, `Staff interface`, `Public User Interface (PUI)`, `Indexer`, and `JSONModel`.
- Uncertain wording: “public interface” was rendered with the glossary's full `Public User Interface (PUI)` form, 「パブリックユーザーインターフェイス（PUI）」, because it denotes the public-facing ArchivesSpace application. “search system” was translated as 「検索システム」 using standard technical Japanese, and “indexer application” was translated as 「インデクサーアプリケーション」 using the glossary's `Indexer` term.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/public.md`

- Added glossary entries: `Request` → 閲覧申込み, `Badge` → バッジ, `Lead paragraph` → リード文, `Level of description` → 記述レベル, `Reference Code` → 参照コード, `Composite Identifier` → 複合識別子, `Scope and contents note` → 範囲と内容注記, and `Language of Materials note` → 資料の言語に関する注記. `Request` follows the ArchivesSpace Japanese public UI locale; the remaining terms use standard archival-science or established Japanese technical terminology.
- Used 「利用者」 for “patrons” to express the users of an archival repository in formal Japanese. Used 「複合識別子」 for “composite identifiers,” 「記述レベル」 for “level of description,” and 「参照コード」 for “Reference Code,” reflecting the terminology used in archival description.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/architecture/search.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused for `Backend`, `Indexer`, and `Reindex`.
- Uncertain wording: “browse list” was rendered as 「ブラウズ一覧」 to describe the ArchivesSpace search/browse result list in general Japanese technical wording. “the request hanging” was rendered as 「リクエストを保留したままにします」 to convey that the HTTP request remains open while waiting for updates.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/customization/authentication.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable, including `Backend`, `JSONModel`, `Plugin`, and `Schema`.
- Uncertain wording: “authentication handler” was rendered consistently as 「認証ハンドラー」, “authentication source” as 「認証ソース」, and “password-based user directories” as 「パスワードベースのユーザーディレクトリ」. These follow standard Japanese technical usage and preserve the source's distinction between the handler and the directory it authenticates against.
- No English source issues were changed or corrected.

## 2026-12-30 — `src/content/docs/ja/customization/bower.md`

- No new glossary terms were added. Existing Japanese glossary terminology was reused where applicable.
- Uncertain wording: “ASpace Frontend (Staff UI)” was rendered using the existing glossary concept for the staff interface while preserving the source's application name.
- Uncertain wording: “check assets in” was translated to convey committing installed assets to version control. “static asset” was translated using common Japanese technical usage.
- English source issues noted but not changed: `assests` is misspelled in the frontmatter description. The indented text under “Step 2: map Bower > Rails” remains in English because it is formatted as an indented code block.

## 2026-12-30 — `src/content/docs/ja/customization/configuration.md`

- Added glossary entries: `Container inventory` → コンテナ目録, `External ID` → 外部 ID, and `Digital Object File Version` → デジタルオブジェクトファイルバージョン. These terms recur in configuration descriptions and follow ArchivesSpace Japanese UI or standard Japanese technical terminology.
- Existing Japanese glossary entries were reused for `Staff interface`, `Public User Interface (PUI)`, `Backend`, `Indexer`, `Repository`, `Request`, `Extent`, and related terms.
- Uncertain wording: “frontend” and “public UI” were translated using the existing Japanese UI terminology while preserving their technical names. “badge,” “container inventory,” “cite,” “bookmark,” “request,” and “print” were kept distinct as PUI navigation or page-action concepts.
- English source issues noted but not changed: the source says “These three settings” although the preceding sentence names four deprecated parameters; “SUI” is used in the indexer section without expansion; “it's state” is grammatically incorrect; “all the migrations” is ambiguous; and the source uses “ASPACE” inconsistently with “ASpace”/“ArchivesSpace.”

## 2026-12-30 — `src/content/docs/ja/customization/index.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable.
- Uncertain wording: “Customization and configuration” was translated with a combined Japanese term distinguishing customization from configuration. “username/password-based authentication backends” was translated with Japanese wording that makes the authentication method explicit. “frontend assets” was retained as a standard Japanese technical term.
- No English source issues were changed or corrected.

## 2026-12-31 — `src/content/docs/ja/customization/ldap.md`

- No new glossary terms were added. Existing Japanese terminology was reused where applicable, and LDAP-specific technical terms were retained in their standard Japanese technical-documentation forms.
- Uncertain wording: “binding” was rendered consistently as 「バインド」, “binding anonymously” as 「匿名バインド」, and “bind using the password specified” as 「指定されたパスワードを使用してバインド」. These terms follow common Japanese LDAP technical usage but should be reviewed by a volunteer familiar with LDAP terminology.
- No English source issues were changed or corrected.

## 2026-12-31 — `src/content/docs/ja/customization/locales.md`

- Added Japanese glossary entries: `Locale` → ロケール, `Tooltip` → ツールチップ, and `Placeholder` → プレースホルダー. These terms recur in the source and use standard Japanese software-localization terminology.
- Reused the existing Japanese glossary term `Enumeration` as 列挙 for the source's dynamic enumeration code concept.
- Uncertain wording: “Staff Frontend Application” and “Public Application” were retained as the source's application names, while “Staff Frontend” and “public frontend” in surrounding prose were rendered as generic Japanese descriptions rather than as a newly introduced proper-name translation.
- The source's English code blocks, inline code, YAML keys, configuration identifiers, file paths, and URLs were preserved unchanged. The source's “Archives Space” spacing in the first paragraph was preserved as a proper-name reference, even though the product is normally styled “ArchivesSpace.”
- No English source issues were changed or corrected.

## 2026-12-31 — `src/content/docs/ja/customization/plugins.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable, including `Plugin`, `Staff interface`, `Public User Interface (PUI)`, `Repository`, `Backend`, `Locale`, `Subrecord`, `Schema`, `Job runner`, and `Indexer`.
- Uncertain wording: “frontend” and “public” were retained as component/application names where the source uses them as directory or application labels, while prose uses the Japanese descriptions “フロントエンド” and “パブリックインターフェイス” as appropriate. “favicon” was retained as the standard Japanese technical term. “broadly-applied style or javascript change” was rendered as a general Japanese description of applying style or JavaScript changes across the interface.
- English source issues noted but not changed: the source uses “rather then extend it” (rather than); “practiceable” is unusual but is retained in meaning; “astericks” is misspelled; `plugins/my_fine_plugin/public/assets/my.js` is shown with a trailing double quotation mark in the prose; and comments in the configuration examples remain in English because they are code.

## 2026-12-31 — `src/content/docs/ja/customization/reports.md`

- Added glossary entries: `Report` → レポート and `Subreport` → サブレポート. `レポート` is the term used in the official ArchivesSpace Japanese UI locale; `サブレポート` follows the corresponding standard Japanese technical-compounding convention.
- Reused the existing Japanese glossary entry `Extent` → 数量 in the report text.
- Uncertain wording: “initializer” was translated as 「初期化メソッド」 because the source refers to a report constructor, but the exact Ruby method convention may need review by a developer familiar with the reporting framework.
- The source's “ReportUtils” and “fix_row” terminology was preserved as code identifiers. No English source issues were changed or corrected.

## 2026-12-31 — `src/content/docs/ja/customization/theming.md`

- No new glossary terms were added. Existing Japanese glossary entries were reused where applicable, and the source's other technical terms are standard software-development terminology rather than recurring ArchivesSpace archival-science terms.
- Uncertain wording: “small changes” was rendered as 「小規模な変更」, “heavy re-theming” as 「大規模なテーマ変更」, and “trick out your site” as 「サイトを大幅にカスタマイズ」 to preserve the source's scale-based distinction. “asset pipeline” and “asset” were retained in standard Japanese technical usage. “PUI” was retained as the product acronym.
- English source issues noted but not changed: the note about tag helpers refers to `img_tag`, while the following code example uses `image_tag`; the final parenthesis in the backend/startup note is unmatched; the command references are inconsistently spaced and quoted; and the source has inconsistent spacing around links.

## 2026-12-31 — `src/content/docs/ja/customization/xsl.md`

- No new glossary terms were added. The source uses XSL, EAC-CPF, EAD, HTML, PDF, and Saxon, which are preserved as product, standard, or technology names rather than recurring archival-science terms requiring glossary entries.
- Uncertain wording: “human-friendly formats” was rendered with phrasing that emphasizes readability for people rather than literal friendliness. “XSL:FO output” was preserved as the exact technology name and the sentence was clarified to say that it is produced from EAD for PDF conversion.
- No English source issues were changed or corrected.
