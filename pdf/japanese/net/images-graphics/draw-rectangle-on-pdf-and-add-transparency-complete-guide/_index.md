---
category: general
date: 2026-12-20
description: Aspose.Pdf for .NET を使用して PDF に矩形を描画し、透明度を追加します。半透明の黄色の矩形を描画するための正確な手順、コード、ヒントをご紹介します。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: ja
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: PDFに矩形を描画し、透明度を追加する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  headline: draw rectangle on pdf and add transparency – complete guide
  type: TechArticle
- description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  name: draw rectangle on pdf and add transparency – complete guide
  steps:
  - name: Load the document.
    text: Load the document.
  - name: Add an `ExtGState` with the desired opacity.
    text: Add an `ExtGState` with the desired opacity.
  - name: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
    text: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
  - name: Save the document.
    text: Save the document.
  type: HowTo
tags:
- PDF manipulation
- C#
- Aspose.Pdf
title: draw rectangle on pdf and add transparency – complete guide
url: /ja/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDF に矩形を描画し、透明度を追加する – 完全ガイド

If you need to **draw rectangle on pdf** while **add transparency to pdf**, this guide provides a ready‑to‑run solution. You’ll learn how to load an existing PDF, create an `ExtGState` object that defines opacity, and render a yellow rectangle with 50 % fill transparency using Aspose.Pdf for .NET.

このガイドでは、必要な NuGet パッケージ、コードの各行、グラフィックスステートが重要な理由、リソースエントリの欠如や不正な透明度値といった一般的な落とし穴を回避する方法など、必要な情報をすべて網羅しています。最後まで読むと、任意の C# プロジェクトに組み込める自己完結型のサンプルが手に入ります。

## 前提条件

開始する前に、以下を用意してください。

* .NET 6.0 SDK 以上（.NET Framework 4.7+ でも動作します）。  
* Visual Studio 2022 または C# をサポートする任意の IDE。  
* Aspose.Pdf for .NET のライセンス（無料評価版でもテストは可能）。  
* コードから参照できるフォルダーに配置した `input.pdf` という名前の PDF ファイル。

追加のサードパーティライブラリは不要です。

## PDF に矩形を描画 – ドキュメントの読み込み

最初のステップは、ソース PDF を開くことです。`using` 文を使用すると、ドキュメントが正しく破棄され、ファイルロックを防止できます。

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

string pdfPath = @"YOUR_DIRECTORY\input.pdf";

using (Document doc = new Document(pdfPath))
{
    // All processing happens inside this block
}
```

*Why this matters*: `Document` represents the whole PDF file in memory. Opening it with a `using` block ensures the file handle is released as soon as we finish saving the changes.

*Why this matters*: `Document` は PDF 全体をメモリ上に表すオブジェクトです。`using` ブロックで開くことで、変更を保存した直後にファイルハンドルが解放され、ロックが残らないようにします。

## PDF に透明度を追加 – ExtGState エントリの作成

PDF のグラフィックスは、透明度などのパラメータを格納するために **ExtGState** 辞書を使用します。Aspose.Pdf ではこの機能が `ExtGState` クラスとして公開されており、ページのリソースに追加します。

```csharp
// Access the first page
Page page = doc.Pages[1];

// Ensure the ExtGState dictionary exists
if (!page.Resources.ExtGState.ContainsKey("GS0"))
{
    // Create a new graphics state with 50 % fill opacity
    ExtGState transparentState = new ExtGState
    {
        FillOpacity = 0.5,   // 0 = fully transparent, 1 = fully opaque
        StrokeOpacity = 1.0, // keep the border fully opaque
        BlendMode = BlendMode.Normal
    };

    // Add the state under the name GS0
    page.Resources.ExtGState["GS0"] = transparentState;
}
```

*Why this matters*: The `FillOpacity` property controls how transparent the interior of a shape becomes. Setting it to 0.5 makes the rectangle’s fill 50 % transparent, which is the core of **add transparency to pdf**.

*Why this matters*: `FillOpacity` プロパティは形状の内部の透明度を制御します。0.5 に設定すると矩形の塗りが 50 % 透明になり、これが **PDF に透明度を追加** する際の核心です。

### 実践的なヒント

同じ透明度を複数のオブジェクトに適用する場合は、毎回新しい `ExtGState` を作成するのではなく、同一の `GS0` エントリを再利用してください。これによりファイルサイズが削減され、リソース辞書がすっきりします。

## 矩形グラフィックの作成

これで形状を描画できます。先ほど定義したグラフィックスステートを `GraphicsState` プロパティに設定して矩形に紐付けます。

```csharp
// Define the rectangle dimensions (lower‑left x, lower‑left y, upper‑right x, upper‑right y)
Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
{
    FillColor = Color.Yellow,   // Visible color before transparency is applied
    Border = new BorderInfo(BorderSide.All, 1), // Optional thin border
    GraphicsState = "GS0"       // Use the opacity settings we added earlier
};

// Add the rectangle to the page's paragraphs collection
page.Paragraphs.Add(rect);
```

*Why this matters*: By setting `GraphicsState = "GS0"` we tell the PDF renderer to use the opacity values defined earlier. The rectangle appears yellow, but the fill respects the 50 % transparency.

*Why this matters*: `GraphicsState = "GS0"` と設定することで、PDF レンダラに先に定義した透明度値を使用させます。矩形は黄色で描画されますが、塗りは 50 % の透明度が適用されます。

### エッジケース

矩形が完全に不透明に見える場合は、`ExtGState` エントリが `page.Resources.ExtGState` に正しく追加されているか確認してください。一部の PDF では複数のリソース辞書（例: XObject 用）が存在するため、対象ページに属する辞書を編集していることを確認する必要があります。

## 変更後の PDF を保存

最後に、更新されたドキュメントをディスクに書き出します。

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

プログラムを実行した後、`output.pdf` を開いてください。黄色の矩形の内部が半透明になっており、下にあるコンテンツが透けて見えるはずです。

## 完全な実行可能サンプル

すべてをまとめた単一ファイルのコード例を以下に示します。

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class Program
{
    static void Main()
    {
        // Adjust these paths to your environment
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        string outputPath = @"YOUR_DIRECTORY\output.pdf";

        using (Document doc = new Document(pdfPath))
        {
            // -------------------------------------------------
            // Step 1: Load the first page
            // -------------------------------------------------
            Page page = doc.Pages[1];

            // -------------------------------------------------
            // Step 2: Ensure an ExtGState entry exists
            // -------------------------------------------------
            if (!page.Resources.ExtGState.ContainsKey("GS0"))
            {
                ExtGState transparentState = new ExtGState
                {
                    FillOpacity = 0.5,
                    StrokeOpacity = 1.0,
                    BlendMode = BlendMode.Normal
                };
                page.Resources.ExtGState["GS0"] = transparentState;
            }

            // -------------------------------------------------
            // Step 3: Define and draw the rectangle
            // -------------------------------------------------
            Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
            {
                FillColor = Color.Yellow,
                Border = new BorderInfo(BorderSide.All, 1),
                GraphicsState = "GS0"
            };
            page.Paragraphs.Add(rect);

            // -------------------------------------------------
            // Step 4: Save the modified PDF
            // -------------------------------------------------
            doc.Save(outputPath);
        }

        Console.WriteLine($"PDF saved to {outputPath}");
    }
}
```

**Expected output**

プログラムを実行すると `output.pdf` が生成されます。任意の PDF ビューアで開くと、内部が 50 % 透明な黄色の矩形が表示され、下のテキストや画像が透けて見えることが確認できます。

## 結論

これで Aspose.Pdf for .NET を使用して **PDF に矩形を描画**し、**PDF に透明度を追加**する方法が理解できました。重要な手順は以下の通りです。

1. ドキュメントを読み込む。  
2. 目的の透明度を持つ `ExtGState` を追加する。  
3. `Rectangle` オブジェクトを作成し、グラフィックスステートを割り当ててページに追加する。  
4. ドキュメントを保存する。

ここからは、色や透明度レベル、他の形状（楕円、ポリゴン）を試したり、複数のグラフィックスステートを組み合わせて高度なレイヤリング効果を実現したりできます。コーディングを楽しんでください！

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを応用した関連トピックを扱っています。各リソースには、ステップバイステップの解説と完全なコード例が含まれているので、API の追加機能を習得したり、別の実装アプローチを検討したりする際に役立ちます。

- [C# で Aspose.Pdf API を使用して PDF に矩形を描画する](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [C# で PDF ドキュメントを作成 – PDF にページを追加して矩形を描画](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Aspose.PDF for .NET を使用して PDF に対角線を描画](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}