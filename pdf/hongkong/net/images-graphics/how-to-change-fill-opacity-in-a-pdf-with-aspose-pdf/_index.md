---
category: document-processing
date: 2026-12-28
description: 學習如何使用 Aspose.PDF 更改 PDF 中的填充不透明度、儲存已修改的 PDF 檔案，並套用混合模式以實現自訂透明度。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: zh-hant
lastmod: 2026-12-28
og_description: 在 PDF 中更改填充不透明度，儲存已修改的 PDF，並使用 Aspose.PDF 套用混合模式。請參考此完整範例以控制 PDF 透明度。
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: 使用 Aspose.PDF 更改 PDF 中的填充不透明度 – 步驟指南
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
title: 如何使用 Aspose.PDF 更改 PDF 中的填充不透明度
url: /zh-hant/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 PDF 中使用 Aspose.PDF 更改填充不透明度

如果您需要在現有 PDF 中**更改填充不透明度**，本指南提供完整且可執行的解決方案。您將學習如何調整填充不透明度、套用混合模式，並使用 Aspose.PDF for .NET **儲存已修改的 PDF**檔案。

在需要建立浮水印、覆蓋圖形或加入細微陰影時，變更填充不透明度是一項常見需求。以下步驟涵蓋從專案設定到驗證最終 PDF 的全部過程。

## 前置條件

在開始之前，請確保您已具備：

* .NET 6.0 SDK 或更新版本已安裝  
* Visual Studio 2022（或任何 C# IDE）  
* Aspose.PDF for .NET 授權或免費評估金鑰  
* 一個名為 `input.pdf` 的 PDF 檔案，放在程式碼可參考的資料夾中  

這些需求相當簡潔；程式碼可在 Windows、macOS 與 Linux 上執行，因為 Aspose.PDF 為跨平台套件。

## 第一步：建立新的 C# 主控台專案

在終端機或 Visual Studio 命令提示字元中執行以下指令：

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` 指令會取得最新穩定版的 Aspose.PDF，該版本支援用於**變更 PDF 透明度**的 graphics‑state 字典。

## 第二步：載入 PDF 文件

將 `YOUR_DIRECTORY/` 替換為包含 `input.pdf` 的絕對或相對路徑。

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

在 `using` 區塊中載入文件，可確保操作完成後自動釋放所有檔案句柄。

## 第三步：建立具備所需不透明度的 graphics‑state 物件

Aspose.PDF 提供 `GraphicsState` 類別，直接對應 PDF 的 **ExtGState** 字典。您可以在此物件上設定填充不透明度（`FillOpacity`）、描邊不透明度（`StrokeOpacity`）以及混合模式（`BlendMode`）。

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

- `FillOpacity` 控制已填充路徑的透明度——這就是您想要的**更改填充不透明度**。  
- `StrokeOpacity` 控制描邊路徑的透明度。  
- `BlendMode` 允許套用自訂混合模式；預設為 `Normal`，但您可以改為任何 PDF 標準名稱，如 `Multiply` 或 `Overlay`。  

### 小技巧

如果需要多組不透明度設定，可建立額外條目（`GS1`、`GS2`…），並在內容串流中引用相應的鍵。

## 第四步：在內容串流中使用 graphics state（可選）

若想立即看到效果，可繪製使用新 graphics state 的半透明矩形。`ContentStream` 類別讓您組合低階 PDF 操作符。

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

如果只需要修改既有物件，您可以編輯原始內容串流，而非新增一個。此進階做法在下方的 **Aspose PDF 範例** 章節中有說明。

## 第五步：儲存已修改的 PDF

最後，將更新後的文件寫入新檔案：

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

`Save` 方法會覆寫同名的既有檔案，若想取代原始檔案，也可直接使用原檔名。

### 預期輸出

執行程式後會在主控台印出確認訊息：

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

開啟 `output.pdf` 後會看到原始頁面加上一個半透明的藍色矩形（若您加入了可選的內容串流）。該矩形的填充不透明度為 50 %，證明**更改填充不透明度**的操作已成功。

## 完整原始碼 – 完整的 **Aspose PDF 範例**

將以下程式碼複製到 `Program.cs`，調整 `pdfDir` 路徑，然後直接執行即可。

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

執行此程式會產生 `output.pdf`，其內容與 `input.pdf` 相同，且加入了您所設定的透明度變更。

## 常見問題與邊緣案例處理

### 與使用 `PdfCanvas` 有何不同？

`PdfCanvas` 提供高階繪圖方法，但會抽象化低階的 graphics‑state 字典。直接編輯 `ExtGState`（如本範例所示）可讓您對任何既有內容（不僅是新繪製的物件）進行精細的 **變更 PDF 透明度** 控制。

### 若 PDF 已包含名為 `GS0` 的 `ExtGState` 條目，該怎麼辦？

使用相同鍵名新增條目會覆寫先前的定義。若想保留原始設定，請改用其他鍵名（例如 `GS1`），並在內容串流中引用該鍵。

### 能否只對頁面上的部分物件變更不透明度？

可以。於欲影響的物件前插入 `q`（儲存 graphics state），套用 `GS0 gs`，繪製物件，最後使用 `Q`（還原 graphics state）。如此即可將不透明度變更限制於選取的繪圖指令。

### `GraphicsState` 類別在所有 Aspose.PDF 版本中都有嗎？

`GraphicsState` 自 Aspose.PDF for .NET 版本 21.12 起即已提供。若您使用較舊版本，請升級至最新套件以取得上述屬性。

## 結論

現在您已了解如何使用 Aspose.PDF **更改 PDF 的填充不透明度**、**套用混合模式**，以及**安全地儲存已修改的 PDF**檔案。此範例同時示範了對 graphics‑state 字典的低階操作，以及透過可選的內容串流加入以視覺化效果。

接下來，您可以探索相關主題，例如**變更描邊不透明度**、**以透明度加入影像浮水印**，或**批次處理多個 PDF**。上述皆以您剛掌握的 `GraphicsState` 基礎為出發點。祝開發順利！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以本篇示範的技巧為基礎。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索其他實作方式。

- [使用 Aspose.PDF 變更 PDF 不透明度 – 完整 C# 指南](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [如何在 C# 中使用 Aspose.Pdf 變更 PDF 透明度](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [使用 Aspose.PDF .NET 更改 PDF 中印章位置 | 表單與註解](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}