---
title: XSLスタイルシート
description: ArchivesSpaceデータをEAC-CPFおよびEAD形式でエクスポートしたものをHTMLまたはPDFに変換するためのXSLスタイルシートについて、Saxonを使用した処理方法を含めて説明します。
---

ArchivesSpaceには、エクスポートしたデータを人が読みやすい形式に変換するための
スタイルシートが3つ含まれています。含まれているスタイルシートは次のとおりです。

- `as-eac-cpf-html.xsl`: EAC-CPFレコードからHTMLを生成します
- `as-ead-html.xsl`: EADレコードからHTMLを生成します
- `as-ead-pdf.xsl`: EADからXSL:FO出力を生成し、PDFに変換します

これらのスタイルシートはテスト済みで、
[Saxon](http://saxonica.com/download/download_page.xml) 9.5.1.1以降で正常に動作することが確認されています。

`as-helper-functions.xsl` スタイルシートは、上記のほかの3つの
スタイルシートで必要です。