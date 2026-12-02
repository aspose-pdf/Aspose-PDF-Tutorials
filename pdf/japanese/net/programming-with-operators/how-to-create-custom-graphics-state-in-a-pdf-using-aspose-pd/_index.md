---
category: general
date: 2026-12-02
description: Aspose.Pdf を使用して PDF でカスタム グラフィックス ステートを作成する方法を学びます。このガイドでは ExtGState
  の編集、透明度設定、変更されたドキュメントの保存について説明します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: ja
lastmod: 2026-12-02
og_description: Aspose.Pdf を使用して PDF にカスタム グラフィックス状態を作成します。このチュートリアルでは、ExtGState 辞書を編集し、透明度を設定し、結果を保存する方法を示します。
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: PDFでカスタム グラフィックス ステートを作成する – ステップバイステップ Aspose.Pdf ガイド
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Learn how to create custom graphics state in a PDF with Aspose.Pdf.
    The guide covers ExtGState editing, transparency settings, and saving the modified
    document.
  headline: How to create custom graphics state in a PDF using Aspose.Pdf
  type: TechArticle
tags:
- Aspose.Pdf
- PDF manipulation
- C#
- Graphics state
title: Aspose.Pdf を使用して PDF でカスタム グラフィックス ステートを作成する方法
url: /ja/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDFでAspose.Pdfを使用してカスタムグラフィックスステートを作成する方法

PDFで**カスタムグラフィックスステート**を作成する必要がある場合、このチュートリアルではAspose.Pdf for .NETを使用した完全な手順を示します。ページのリソース辞書を編集し、透明度とブレンドモードのパラメータを定義し、更新されたファイルをディスクに書き込む方法がわかります。

グラフィックスステートを操作すると、オブジェクト単位でストロークの不透明度、塗りの不透明度、ブレンド操作を制御できます。以下の例では既存のPDFの最初のページを変更し、`GS0`という名前の新しいExtGStateエントリを追加し、結果を`output.pdf`として保存します。Aspose.Pdfライブラリ以外の外部ツールは必要ありません。

このチュートリアルでは以下も学べます：

* ページのリソースにある**ExtGState辞書**へのアクセス方法。
* キー `CA`、`ca`、`BM` を使用した**PDFグラフィックスステート辞書**の構築方法。
* コンテンツストリーム内でカスタムステートを適用する方法（完全性のためにオプションステップとして示しています）。

このチュートリアルは、基本的な.NET開発環境とAspose.Pdf NuGetパッケージへの参照があることを前提としています。

## 前提条件

* .NET 6.0 以降（コードは .NET Framework 4.6+ でも動作します）。
* Aspose.Pdf for .NET（`dotnet add package Aspose.Pdf` でインストール）。
* `YOUR_DIRECTORY/input.pdf` に配置された入力PDFファイル。

## ステップ 1: PDFドキュメントをロードする

最初の操作では、`using` ブロック内でソースPDFを開くため、ファイルハンドルが自動的に解放されます。

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Text;
using Aspose.Pdf.Operators;
using Aspose.Pdf.COS;

using (var pdfDocument = new Document("YOUR_DIRECTORY/input.pdf"))
{
    // The document is now loaded and ready for manipulation.
```

**Why this matters:** ドキュメントをロードすると、ページ、リソース、グラフィックスステート編集に必要な低レベルの COS オブジェクトにアクセスできるメモリ上の表現が作成されます。

## ステップ 2: 最初のページとそのリソース辞書を取得する

PDFページは、フォント、画像、グラフィックスステートなどのリソースをページオブジェクトに添付された辞書に格納します。

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Explanation:** `DictionaryEditor` は基礎となる COS 辞書へのインデックスベースの便利なアクセスを提供します。`Resources` プロパティには `Font`、`XObject`、`ExtGState` などのエントリが保持されています。

## ステップ 3: ExtGState エントリにアクセス（または作成）

`ExtGState` キーは既に存在する場合があります。存在しない場合、Aspose.Pdf が空の辞書を自動的に作成します。

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Why this step is required:** **ExtGState 辞書**はカスタムグラフィックスステートオブジェクトが格納される場所です。各エントリは後でコンテンツストリーム内で名前（例: `GS0`）で参照されます。

## ステップ 4: 新しいグラフィックスステート辞書を構築する

グラフィックスステート辞書は描画に影響を与えるパラメータを含みます。この例では次を設定します：

* `CA` – ストロークの不透明度（1 = 完全に不透明）。
* `ca` – 塗りの不透明度（0.5 = 50 % 透明）。
* `BM` – ブレンドモード（`Normal`）。

```csharp
    // Step 4: Create a new graphics state dictionary with desired parameters
    var customGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
    };

    foreach (var entry in graphicsStateEntries)
        customGraphicsState.Add(entry);
```

**Insight:** キーは PDF 仕様 (§8.4.5) に従います。`CA` と `ca` はそれぞれストロークと非ストローク操作のアルファ定数を制御します。`BM` は描画時に使用されるブレンドモードを選択します。

## ステップ 5: カスタムグラフィックスステートを一意の名前で挿入する

既存のエントリと衝突しない任意の名前を選択できます。ここでは `GS0` を使用します。

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Result:** ページのリソース辞書に `/GS0` エントリが追加され、任意のコンテンツストリーム内で `gs` 演算子を使用して参照できるようになります。

## オプション ステップ 6: カスタムグラフィックスステートを描画操作に適用する

効果をすぐに確認したい場合は、新しいステートを使用したシンプルな矩形を追加します。

```csharp
    // Optional: draw a semi‑transparent rectangle using the custom graphics state
    var pageContent = new Operator[] {
        new SetExtGraphicsState("GS0"),          // Activate GS0
        new SetFillColor(new ColorDeviceRGB(1,0,0)), // Red fill
        new Rectangle(100, 500, 200, 100),       // x, y, width, height
        new Fill()
    };
    firstPage.Contents.AddRange(pageContent);
```

**Explanation:** `SetExtGraphicsState` は名前 `GS0` とともに `gs` 演算子を挿入します。その後の矩形は、定義した `ca` 値により 50 % の不透明度で塗りつぶされます。

## ステップ 7: 変更された PDF を保存する

最後に、更新されたドキュメントを新しいファイルに書き出します。

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

`output.pdf` を PDF ビューアで開くと、`GS0` で描画されたコンテンツは指定した透明度とブレンドモードで表示されます。

### 期待される出力

* `output.pdf` ファイルには元のページに加えて、オプションステップを実行した場合は 50 % の不透明度で描画された赤い矩形が含まれます。
* ページのリソース辞書には次のようなエントリが含まれます：

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

これにより、**カスタムグラフィックスステート**が正常に追加されたことが確認できます。

## よくある質問とエッジケース

| 質問 | 回答 |
|----------|--------|
| **ページに ExtGState エントリがない場合はどうなりますか？** | `DictionaryEditor["ExtGState"]` は自動的に空の辞書を作成するため、事前チェックなしで安全にエントリを追加できます。 |
| **同じグラフィックスステートを複数ページで再利用できますか？** | はい。辞書を一度作成し、各ページの `/ExtGState` 辞書に参照を追加するか、各ページのリソースに同じエントリを追加します。 |
| **ドキュメントを手動で閉じる必要がありますか？** | `using` 文が `Document` オブジェクトを破棄し、すべての変更をフラッシュしてファイルハンドルを解放します。 |
| **サポートされているブレンドモードはどれですか？** | PDF 1.4 以降は `Normal`、`Multiply`、`Screen`、`Overlay`、`Darken`、`Lighten`、`ColorDodge`、`ColorBurn`、`HardLight`、`SoftLight`、`Difference`、`Exclusion`、`Hue`、`Saturation`、`Color`、`Luminosity` を定義しています。`BM` キーの値としてこれらの名前を使用してください。 |
| **高レベル API を使用する場合と何が違いますか？** | 高レベル API（例: `PdfPage.AddImage`）はグラフィックスステートを抽象化します。COS 辞書を直接編集すると、高レベル API が提供しない細かな描画パラメータを制御できます。 |

## まとめ

これで、Aspose.Pdf を使用して PDF に **カスタムグラフィックスステート**を作成し、ExtGState 辞書を編集し、不透明度とブレンドモードのパラメータを定義し、変更を永続化する方法が分かりました。この手法により、透明オーバーレイやカスタムブレンド操作、オブジェクト単位のグラフィックス制御といった高度な描画効果が実現できます。

## 次のステップ

* `LW`（線幅）や `LC`（線端）など、他のグラフィックスステートキーを調査してストロークをさらにカスタマイズします。（*secondary keyword: Aspose.Pdf ExtGState editing*）
* 複数のカスタムステートを組み合わせて、再利用可能なレンダリングプロファイルのライブラリを構築します。（*secondary keyword: PDF graphics state dictionary*）
* `SetExtGraphicsState` 演算子をテキスト描画と組み合わせ、制御された不透明度で透かし効果を実現します。（*secondary keyword: PDF transparency settings*）
* **低レベル COS 操作**に関する Aspose.Pdf のドキュメントを確認し、PDF の内部構造についてさらに深く理解します。（*secondary keyword: modify PDF resources dictionary*）

コードはマルチページ文書や異なる不透明度、別のブレンドモードにも適用できるように自由に調整してください。実験することで、PDF ワークフローにおけるカスタムグラフィックスステートの可能性を最大限に引き出せます。

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法に基づく関連トピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、プロジェクトで代替実装アプローチを検討したりするのに役立ちます。

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}