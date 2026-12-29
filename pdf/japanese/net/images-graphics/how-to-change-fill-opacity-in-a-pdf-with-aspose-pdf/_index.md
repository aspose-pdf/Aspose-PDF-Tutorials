---
category: document-processing
date: 2026-12-28
description: Aspose.PDF を使用して PDF の塗りつぶし不透明度を変更し、変更した PDF ファイルを保存し、カスタム透明度のためにブレンドモードを適用する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: ja
lastmod: 2026-12-28
og_description: Aspose.PDF を使用して PDF の塗りつぶし不透明度を変更し、変更後の PDF を保存し、ブレンドモードを適用します。この完全な例に従って
  PDF の透明度を制御してください。
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Aspose.PDFでPDFの塗りつぶし不透明度を変更する – ステップバイステップガイド
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  headline: How to change fill opacity in a PDF with Aspose.PDF
  type: TechArticle
- description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  name: How to change fill opacity in a PDF with Aspose.PDF
  steps:
  - name: Pro tip
    text: If you need multiple opacity settings, create additional entries (`GS1`,
      `GS2`, …) and reference the appropriate key in the content stream.
  - name: Expected output
    text: 'Running the program prints a confirmation line:'
  - name: How does this differ from using `PdfCanvas`?
    text: '`PdfCanvas` offers high‑level drawing methods but abstracts away the low‑level
      graphics‑state dictionary. Editing `ExtGState` directly (as shown) gives you
      fine‑grained control over **change pdf transparency** for any existing content,
      not just newly drawn objects.'
  - name: What if the PDF already contains an `ExtGState` entry named `GS0`?
    text: Assigning a new entry with the same key overwrites the previous definition.
      If you want to preserve the original, choose a different key (e.g., `GS1`) and
      reference that key in your content stream.
  - name: Can I change opacity for only a subset of objects on the page?
    text: Yes. Insert `q` (save graphics state) before the objects you want to affect,
      apply `GS0 gs`, draw the objects, then `Q` (restore graphics state). This isolates
      the opacity change to the selected drawing commands.
  - name: Is the `GraphicsState` class available in all Aspose.PDF versions?
    text: '`GraphicsState` has been part of Aspose.PDF for .NET since version 21.12.
      If you are using an older version, upgrade to the latest package to access the
      properties shown above.'
  type: HowTo
tags:
- Aspose.PDF
- C#
- PDF manipulation
title: Aspose.PDFでPDFの塗りつぶし不透明度を変更する方法
url: /ja/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PDF を使用して PDF の塗りつぶし不透明度を変更する方法

既存の PDF の **塗りつぶし不透明度を変更** する必要がある場合、このガイドは完全な実行可能なソリューションを提供します。塗りつぶし不透明度の調整方法、ブレンドモードの適用方法、そして Aspose.PDF ライブラリ for .NET を使用した **変更された PDF の保存** 方法を学びます。

塗りつぶし不透明度の変更は、透かしを作成したり、グラフィックをオーバーレイしたり、微妙なシェーディングを追加したりする際に一般的な要件です。以下の手順では、プロジェクトのセットアップから生成された PDF の検証まで、すべてをカバーしています。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* .NET 6.0 SDK 以降がインストールされていること  
* Visual Studio 2022（または任意の C# IDE）  
* Aspose.PDF for .NET のライセンスまたは無料評価キー  
* コードから参照できるフォルダーに配置した `input.pdf` という名前の PDF ファイル  

これらの要件は最小限です。Aspose.PDF はプラットフォームに依存しないため、コードは Windows、macOS、Linux で動作します。

## 手順 1: 新しい C# コンソール プロジェクトを作成する

ターミナルまたは Visual Studio のコマンドプロンプトを開き、次のコマンドを実行します。

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` コマンドは、**PDF の透明度を変更**するために必要な graphics‑state 辞書をサポートする、最新の安定版 Aspose.PDF バージョンを取得します。

## 手順 2: PDF ドキュメントを読み込む

`YOUR_DIRECTORY/` を `input.pdf` が含まれる絶対パスまたは相対パスに置き換えてください。

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Subsequent steps are placed inside this using block
        }
    }
}
```

`using` ブロック内でドキュメントを読み込むことで、操作完了後にすべてのファイルハンドルが自動的に解放されることが保証されます。

## 手順 3: 目的の不透明度で GraphicsState オブジェクトを作成する

Aspose.PDF は PDF の **ExtGState** 辞書に直接マッピングされる `GraphicsState` クラスを提供します。このオブジェクトで塗りつぶし不透明度（`FillOpacity`）、線の不透明度（`StrokeOpacity`）、ブレンドモード（`BlendMode`）を設定できます。

```csharp
// Inside the using block
Page firstPage = pdfDocument.Pages[1];

// Define a new graphics state
var gs = new GraphicsState
{
    FillOpacity = 0.5,          // 50 % transparent fill
    StrokeOpacity = 1.0,        // Fully opaque stroke
    BlendMode = BlendMode.Normal // Standard blend mode; change to Multiply, Screen, etc.
};

// Add the graphics state to the page's resources dictionary
firstPage.Resources.ExtGState["GS0"] = gs;
```

* `FillOpacity` は塗りつぶしパスの不透明度を制御します – これが求められている **塗りつぶし不透明度の変更** です。  
* `StrokeOpacity` は線描画パスの不透明度を制御します。  
* `BlendMode` はカスタムブレンドモードを適用できます。デフォルトは `Normal` ですが、`Multiply` や `Overlay` などの PDF 標準名に置き換えることができます。

### プロのコツ
複数の不透明度設定が必要な場合は、追加のエントリ（`GS1`、`GS2` …）を作成し、コンテンツ ストリームで適切なキーを参照してください。

## 手順 4: コンテンツ ストリームで GraphicsState を使用する（オプション）

効果をすぐに確認したい場合は、新しい GraphicsState を使用した半透明の矩形を描画できます。`ContentStream` クラスを使うと、低レベルの PDF 演算子を構築できます。

```csharp
// Build a content stream that uses the new graphics state
var cs = new ContentStream(pdfDocument);

// Save the current graphics state
cs.Operators.Add(new Operator("q"));

// Set the custom graphics state (GS0)
cs.Operators.Add(new Operator("GS0 gs"));

// Set fill color (RGB) – a soft blue
cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));

// Define a rectangle (x y width height)
cs.Operators.Add(new Operator("100 500 200 100 re"));

// Fill the rectangle using the current graphics state
cs.Operators.Add(new Operator("f"));

// Restore the previous graphics state
cs.Operators.Add(new Operator("Q"));

// Attach the content stream to the first page
firstPage.Contents.Add(cs);
```

既存のオブジェクトだけを変更したい場合は、新しいストリームを追加する代わりに元のコンテンツ ストリームを編集できます。このアプローチは高度な手法であり、以下の **Aspose PDF example** セクションで取り上げています。

## 手順 5: 変更された PDF を保存する

最後に、更新されたドキュメントを新しいファイルに書き出します。

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

`Save` メソッドは同名の既存ファイルを上書きするため、元のファイル名を使用してソースを置き換えることも可能です。

### 期待される出力

プログラムを実行すると、確認メッセージがコンソールに表示されます。

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

`output.pdf` を開くと、元のページに加えて半透明の青い矩形が表示されます（オプションのコンテンツ ストリームを追加した場合）。矩形の塗りつぶし不透明度は 50 % で、**塗りつぶし不透明度の変更** が正常に行われたことが示されます。

## 完全なソースコード – 完全な **Aspose PDF サンプル**

以下のコードを `Program.cs` にコピーし、`pdfDir` パスを調整したら、変更なしで実行してください。

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;

class Program
{
    static void Main()
    {
        // Step 1: Define the directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Step 2: Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Step 3: Get the first page and create a graphics‑state object
            Page firstPage = pdfDocument.Pages[1];
            var gs = new GraphicsState
            {
                FillOpacity = 0.5,          // 50 % fill opacity
                StrokeOpacity = 1.0,        // Fully opaque stroke
                BlendMode = BlendMode.Normal
            };
            firstPage.Resources.ExtGState["GS0"] = gs;

            // Step 4: (Optional) draw a rectangle that uses the new graphics state
            var cs = new ContentStream(pdfDocument);
            cs.Operators.Add(new Operator("q"));
            cs.Operators.Add(new Operator("GS0 gs"));
            cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));
            cs.Operators.Add(new Operator("100 500 200 100 re"));
            cs.Operators.Add(new Operator("f"));
            cs.Operators.Add(new Operator("Q"));
            firstPage.Contents.Add(cs);

            // Step 5: Save the updated PDF
            pdfDocument.Save(pdfDir + "output.pdf");
            Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
        }
    }
}
```

このプログラムを実行すると、`input.pdf` と同じページに加えて、定義した透明度変更が適用された `output.pdf` が生成されます。

## よくある質問とエッジケースの対処法

### `PdfCanvas` を使用する場合との違いは？

`PdfCanvas` は高レベルの描画メソッドを提供しますが、低レベルの graphics‑state 辞書は抽象化されます。上記のように `ExtGState` を直接編集することで、**PDF の透明度を変更**する際に、既存のコンテンツ全体に対して細かい制御が可能になります。新規に描画したオブジェクトだけでなく、既存のオブジェクトにも適用できます。

### PDF にすでに `GS0` という名前の `ExtGState` エントリがある場合は？

同じキーで新しいエントリを割り当てると、以前の定義が上書きされます。元の定義を保持したい場合は、別のキー（例: `GS1`）を選択し、コンテンツ ストリームでそのキーを参照してください。

### ページ上のオブジェクトの一部だけの不透明度を変更できますか？

はい。対象オブジェクトの前に `q`（グラフィックス状態の保存）を挿入し、`GS0 gs` を適用してからオブジェクトを描画し、最後に `Q`（グラフィックス状態の復元）を実行します。これにより、不透明度の変更が選択した描画コマンドに限定されます。

### `GraphicsState` クラスはすべての Aspose.PDF バージョンで利用可能ですか？

`GraphicsState` は Aspose.PDF for .NET のバージョン 21.12 以降に含まれています。古いバージョンを使用している場合は、上記のプロパティにアクセスできるように最新パッケージへアップグレードしてください。

## 結論

これで、Aspose.PDF を使用して PDF の **塗りつぶし不透明度を変更**する方法、**ブレンドモードを適用**する方法、そして **変更された PDF を安全に保存**する方法が分かりました。このサンプルは、graphics‑state 辞書の低レベル操作と、効果を視覚化するためのオプションのコンテンツ ストリーム追加の両方を示しています。

次は、**線の不透明度の変更**、**透明度付き画像透かしの追加**、または **複数 PDF のバッチ処理** などの関連トピックを探求してください。これらはすべて、今回習得した `GraphicsState` の基礎に基づいています。コーディングを楽しんでください！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックをカバーしています。各リソースには、完全な動作コード例とステップバイステップの解説が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討する際に役立ちます。

- [Aspose.PDF で PDF の不透明度を変更 – 完全な C# ガイド](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Aspose.Pdf を使用して C# で PDF の透明度を変更する方法](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Aspose.PDF .NET を使用して PDF のスタンプ位置を変更する方法 | フォームと注釈](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}