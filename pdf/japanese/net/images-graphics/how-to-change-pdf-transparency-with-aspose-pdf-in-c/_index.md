---
category: general
date: 2026-11-28
description: C# で Aspose.PDF を使用して PDF の透明度を変更し、変更した PDF ファイルを効率的に保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: ja
lastmod: 2026-11-28
og_description: C#でAspose.PDFを使用してPDFの透明度を変更しましょう。グラフィック状態を編集し、変更されたPDFファイルを保存する完全ガイドをご覧ください。
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: Aspose.PDFでPDFの透明度を変更する – C#チュートリアル
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  headline: How to change PDF transparency with Aspose.PDF in C#
  type: TechArticle
- description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  name: How to change PDF transparency with Aspose.PDF in C#
  steps:
  - name: Load the PDF document
    text: '```csharp using Aspose.Pdf; using Aspose.Pdf.Operators; using Aspose.Pdf.XObjects;'
  - name: Access the first page’s resources
    text: '```csharp // Get the first page (pages are 1‑based) Page firstPage = pdfDocument.Pages[1];'
  - name: Retrieve or create the ExtGState dictionary
    text: '```csharp // Try to get the existing ExtGState dictionary; create it if
      missing CosPdfDictionary extGStateDict; if (resourcesEditor.ContainsKey("ExtGState"))
      { extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary(); } else
      { extGStateDict = new CosPdfDictionary(pdfDocument); resourcesEdit'
  - name: Build a new graphics state with opacity values
    text: '```csharp // Create an empty dictionary for the new graphics state CosPdfDictionary
      newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);'
  - name: Insert the graphics state into ExtGState
    text: '```csharp // Use a unique key (e.g., GS0) to store the new state extGStateDict.Add("GS0",
      newGraphicsState); ```'
  - name: Apply the graphics state to page content (optional)
    text: If you want to apply the new state to existing page elements, you must modify
      the page’s content stream. Below is a minimal example that draws a semi‑transparent
      rectangle using the newly created graphics state.
  - name: Save the modified PDF
    text: '```csharp // Persist the changes to a new file pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
      ```'
  - name: Next steps
    text: '- Experiment with different opacity values (`ca` and `CA`) to achieve the
      desired visual effect. - Apply the graphics state to multiple pages by iterating
      over `pdfDocument.Pages`. - Combine transparency changes with other graphic
      operations such as image overlay or text watermarking.'
  type: HowTo
tags:
- PDF
- C#
- Aspose.PDF
- graphics state
title: C#でAspose.PDFを使用してPDFの透明度を変更する方法
url: /ja/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PDF for .NET を使用した PDF の透明度変更方法（C#）

ドキュメント内の **PDF の透明度を変更** する必要がある場合、このガイドでは Aspose.PDF for .NET を使用して正確に行う方法を示します。また、変更を保持したまま **PDF を保存** する正しい方法も学べます。

PDF の透明度を変更することは、透かしを重ねたり、半透明の注釈を作成したり、画像と下層コンテンツをブレンドしたりする際に一般的な要件です。このチュートリアルでは、ソース PDF の読み込みからグラフィックス状態の更新、最終的なファイルの保存までの全プロセスを順を追って解説します。

## Prerequisites

開始する前に、以下が揃っていることを確認してください。

- .NET 6.0 以降がインストールされていること  
- Aspose.PDF for .NET のライセンス（または無料評価キー）  
- `input.pdf` という名前の PDF ファイルが参照できるフォルダーに配置されていること（`YOUR_DIRECTORY` を実際のパスに置き換えてください）  

`Aspose.Pdf` 以外に追加の NuGet パッケージは必要ありません。

## Change PDF transparency – step‑by‑step guide

PDF の透明度変更の核心は、ページのリソース辞書にある *ExtGState* 辞書を編集することにあります。この辞書の各エントリはグラフィックス状態を定義し、透明度やブレンドモードの設定を含みます。

### Step 1: Load the PDF document

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**このステップが重要な理由:**  
ドキュメントを開くことで、Aspose.PDF が操作できるメモリ上の表現が作成されます。以降のすべての変更は、このオブジェクトに対して行われ、保存時に反映されます。

### Step 2: Access the first page’s resources

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**解説:**  
リソース辞書にはフォント、画像、*ExtGState* エントリなどのオブジェクトが格納されています。ここを編集することで、透明度を制御する新しいグラフィックス状態を注入できます。

### Step 3: Retrieve or create the ExtGState dictionary

```csharp
// Try to get the existing ExtGState dictionary; create it if missing
CosPdfDictionary extGStateDict;
if (resourcesEditor.ContainsKey("ExtGState"))
{
    extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
}
else
{
    extGStateDict = new CosPdfDictionary(pdfDocument);
    resourcesEditor.Add("ExtGState", extGStateDict);
}
```

**このステップが重要な理由:**  
PDF に既に *ExtGState* 辞書が存在する場合はそれを再利用し、存在しない場合は新規に作成します。これにより PDF の整合性が保たれます。

### Step 4: Build a new graphics state with opacity values

```csharp
// Create an empty dictionary for the new graphics state
CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);

// Define the desired parameters
var graphicsStateEntries = new[]
{
    // CA – stroke opacity (1 = fully opaque)
    new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
    // ca – fill opacity (0.5 = 50 % transparent)
    new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
    // BM – blend mode (Normal is the default)
    new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
};

foreach (var entry in graphicsStateEntries)
{
    newGraphicsState.Add(entry);
}
```

**解説:**  
- `CA` はストローク操作（輪郭）の不透明度を制御します。  
- `ca` は塗りつぶし操作（実体形状）の不透明度を制御します。  
- `BM` は新しいコンテンツが既存コンテンツとどのようにブレンドされるかを定義します。**Normal** に設定すると通常の合成動作が保持されます。

### Step 5: Insert the graphics state into ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**このステップが重要な理由:**  
キー（`GS0`）は、後でコンテンツストリーム内で透明度設定を適用する際に参照できるようになります。

### Step 6: Apply the graphics state to page content (optional)

新しい状態を既存のページ要素に適用したい場合は、ページのコンテンツストリームを変更する必要があります。以下は、作成したグラフィックス状態を使用して半透明の矩形を描画する最小例です。

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**注意:**  
既存オブジェクト（例: 別の場所で追加された透かし）の透明度だけを変更したい場合は、該当オブジェクトのグラフィックス状態参照を検索して置き換える必要があります。このシナリオは高度な内容であり、本基本チュートリアルの範囲外です。

### Step 7: Save the modified PDF

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**このステップが重要な理由:**  
`Save` を呼び出すことで、更新されたドキュメントがディスクに書き込まれます。ファイルには新しいグラフィックス状態（`GS0`）と追加したコンテンツが含まれます。

## Save the modified PDF – best practices

- **上書き vs. 新規ファイル:** 元のファイルを上書きするとリスクがあるため、`output.pdf` のような新しい場所に保存して元ファイルを保護しましょう。  
- **パフォーマンスのヒント:** 多数のページを処理する場合は、`Save` を呼び出す前にバッチで変更を行い、I/O の繰り返しを避けます。  
- **ライセンスの確認:** 保存前に Aspose.PDF のライセンスが適用されていることを確認してください（`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`）。適用されていないと、試用版の透かしが付加されます。

## Common pitfalls and how to avoid them

| 症状 | 原因 | 対策 |
|---------|-------|-----|
| `"ExtGState"` へのアクセス時に `KeyNotFoundException` が発生 | ページに ExtGState 辞書が存在しない | **Step 3** の作成ロジックを使用して、存在しない場合は辞書を追加してください。 |
| PDF ビューアで透明度が表示されない | ビューアが古いコンテンツをキャッシュしている、またはグラフィックス状態がオブジェクトに適用されていない | **Step 6** の例のように、コンテンツストリームで新しい状態（`GS0`）を参照していることを確認してください。 |
| 出力ファイルが破損している | PDF バージョンの不一致や必須オブジェクトの欠如 | オブジェクト参照は必ず Aspose.PDF に任せ、ここで示した手順以外で低レベルの COS オブジェクトを手動で操作しないでください。 |

## Full working example

以下は、すべての手順を組み込んだ完全なコンソールプログラムです。すぐに実行できます。

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Optional: apply your license here
        // var license = new License();
        // license.SetLicense("Aspose.Pdf.lic");

        // 1. Load the PDF
        var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");

        // 2. Get first page and its resources
        Page firstPage = pdfDocument.Pages[1];
        var resourcesEditor = new DictionaryEditor(firstPage.Resources);

        // 3. Retrieve or create ExtGState dictionary
        CosPdfDictionary extGStateDict;
        if (resourcesEditor.ContainsKey("ExtGState"))
            extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
        else
        {
            extGStateDict = new CosPdfDictionary(pdfDocument);
            resourcesEditor.Add("ExtGState", extGStateDict);
        }

        // 4. Create new graphics state (50 % fill opacity)
        CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
        var entries = new[]
        {
            new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
            new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
            new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
        };
        foreach (var e in entries) newGraphicsState.Add(e);

        // 5. Add graphics state to ExtGState dictionary
        extGStateDict.Add("GS0", newGraphicsState);

        // 6. (Optional) Apply the state to draw a semi‑transparent rectangle
        var content = firstPage.Contents[1];
        content.Operators.Insert(0, new SetGraphicsState("GS0"));
        content.Operators.Add(new Rectangle(100, 500, 200, 600));
        content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
        content.Operators.Add(new FillPath());

        // 7. Save the modified PDF
        pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");

        Console.WriteLine("PDF transparency changed and saved as output.pdf");
    }
}
```

**期待される結果:**  
プログラムを実行すると、同じディレクトリに `output.pdf` が作成されます。任意の PDF ビューアでファイルを開くと、1 ページ目に半透明（塗り不透明度 50 %）の赤い矩形が表示され、下層のページコンテンツは完全に見える状態になります。

## Conclusion

これで Aspose.PDF for .NET を使用して **PDF の透明度を変更** し、変更を正しく **PDF に保存** する方法が分かりました。チュートリアルでは、ドキュメントの読み込み、*ExtGState* 辞書の編集、カスタムグラフィックス状態の作成、必要に応じたページコンテンツへの適用、そして変更の永続化までをカバーしました。

### Next steps

- `ca` と `CA` の値を変えて、目的の視覚効果を得られるように実験してください。  
- `pdfDocument.Pages` をループして、複数ページに同じグラフィックス状態を適用してみましょう。  
- 透明度変更を画像のオーバーレイやテキスト透かしなど、他のグラフィック操作と組み合わせてみてください。  

これらのテクニックを習得すれば、透明度、ブレンド、ビジュアルスタイリングをプログラムで自在に扱える高度な PDF 操作パイプラインを構築できます。コーディングを楽しんでください！

## What Should You Learn Next?

以下のチュートリアルは、本ガイドで示した手法を基にした、密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、API の追加機能を習得したり、代替実装アプローチを自分のプロジェクトで試したりするのに役立ちます。

- [Aspose.PDF で変更した PDF を保存 – 完全な C# ガイド](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Aspose.PDF で PDF に透明度を追加 – 完全な C# ガイド](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Aspose.PDF で PDF の不透明度を変更 – 完全な C# ガイド](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}