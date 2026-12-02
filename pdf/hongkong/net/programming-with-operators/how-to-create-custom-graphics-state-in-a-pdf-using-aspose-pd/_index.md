---
category: general
date: 2026-12-02
description: 學習如何使用 Aspose.Pdf 在 PDF 中建立自訂圖形狀態。本指南涵蓋 ExtGState 編輯、透明度設定以及儲存已修改的文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: zh-hant
lastmod: 2026-12-02
og_description: 使用 Aspose.Pdf 在 PDF 中建立自訂圖形狀態。本教學示範如何編輯 ExtGState 字典、設定透明度，並儲存結果。
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: 在 PDF 中建立自訂圖形狀態 – Aspose.Pdf 逐步指南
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
title: 如何使用 Aspose.Pdf 在 PDF 中建立自訂圖形狀態
url: /zh-hant/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Pdf 在 PDF 中建立自訂圖形狀態

如果您需要 **建立自訂圖形狀態**（custom graphics state）於 PDF，本教學將示範使用 Aspose.Pdf for .NET 完整的操作流程。您將會看到如何編輯頁面的資源字典、定義透明度與混合模式參數，並將更新後的檔案寫回磁碟。

使用圖形狀態可讓您在每個物件層級控制筆畫不透明度、填充不透明度以及混合運算。以下範例會修改既有 PDF 的第一頁，新增一個名為 `GS0` 的 ExtGState 條目，並將結果儲存為 `output.pdf`。除了 Aspose.Pdf 函式庫外，無需任何外部工具。

您還將學會：

* 取得頁面資源中的 **ExtGState 字典**。
* 建立包含 `CA`、`ca`、`BM` 鍵的 **PDF 圖形狀態字典**。
* 在內容串流中套用自訂狀態（此為完整示範的可選步驟）。

本教學假設您已具備基本的 .NET 開發環境，並已參考 Aspose.Pdf NuGet 套件。

## 前置條件

* .NET 6.0 或更新版本（此程式碼亦可於 .NET Framework 4.6+ 執行）。
* Aspose.Pdf for .NET（透過 `dotnet add package Aspose.Pdf` 安裝）。
* 位於 `YOUR_DIRECTORY/input.pdf` 的輸入 PDF 檔案。

## 步驟 1：載入 PDF 文件

第一個操作會在 `using` 區塊內開啟來源 PDF，確保檔案句柄會自動釋放。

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

**為什麼這很重要：** 載入文件會建立記憶體中的表示，讓您能存取頁面、資源以及編輯圖形狀態所需的低階 COS 物件。

## 步驟 2：取得第一頁及其資源字典

PDF 頁面會將其資源（字型、影像、圖形狀態等）儲存在附屬於頁面物件的字典中。

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**說明：** `DictionaryEditor` 提供便利的索引式存取底層 COS 字典。`Resources` 屬性包含 `Font`、`XObject`、`ExtGState` 等條目。

## 步驟 3：存取（或建立）ExtGState 條目

`ExtGState` 鍵可能已存在。若不存在，Aspose.Pdf 會為您建立一個空字典。

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**為什麼需要此步驟：** **ExtGState 字典** 是自訂圖形狀態物件的所在處。之後會以名稱（例如 `GS0`）在內容串流中引用每個條目。

## 步驟 4：建立新的圖形狀態字典

圖形狀態字典包含會影響繪製的參數。在本例中，我們設定：

* `CA` – 筆畫不透明度（1 = 完全不透明）。
* `ca` – 填充不透明度（0.5 = 50 % 透明）。
* `BM` – 混合模式（`Normal`）。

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

**深入了解：** 這些鍵遵循 PDF 規範 (§8.4.5)。`CA` 與 `ca` 分別控制筆畫與非筆畫操作的 alpha 常數。`BM` 則選擇繪製時使用的混合模式。

## 步驟 5：以唯一名稱插入自訂圖形狀態

您可以選擇任何不與現有條目衝突的名稱。此處使用 `GS0`。

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**結果：** 頁面的資源字典現在包含一個 `/GS0` 條目，之後可在任何內容串流中使用 `gs` 運算子引用。

## 可選步驟 6：將自訂圖形狀態套用到繪圖操作

若想立即看到效果，可加入一個使用新狀態的簡單矩形。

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

**說明：** `SetExtGraphicsState` 會插入 `gs` 運算子，名稱為 `GS0`。隨後的矩形因為我們定義的 `ca` 值而以 50 % 不透明度填色。

## 步驟 7：儲存已修改的 PDF

最後，將更新後的文件寫入新檔案。

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

當您在 PDF 檢視器中開啟 `output.pdf` 時，任何使用 `GS0` 繪製的內容都會呈現指定的透明度與混合模式。

### 預期輸出

* `output.pdf` 檔案包含原始頁面，若您執行了可選步驟，還會多一個以 50 % 不透明度呈現的紅色矩形。
* 頁面的資源字典現在包含類似以下的條目：

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

這證明 **自訂圖形狀態** 已成功加入。

## 常見問題與邊緣情況

| 問題 | 答案 |
|----------|--------|
| **如果頁面沒有 ExtGState 條目該怎麼辦？** | `DictionaryEditor["ExtGState"]` 會自動建立空字典，您可以在不做事前檢查的情況下安全地新增條目。 |
| **我可以在多個頁面上重複使用相同的圖形狀態嗎？** | 可以。只需建立一次字典，然後將參考加入每個頁面的 `/ExtGState` 字典，或將相同條目加入每個頁面的資源中。 |
| **需要手動關閉文件嗎？** | `using` 陳述式會處置 `Document` 物件，會把所有變更寫入並釋放檔案句柄。 |
| **支援哪些混合模式？** | PDF 1.4+ 定義了 `Normal`、`Multiply`、`Screen`、`Overlay`、`Darken`、`Lighten`、`ColorDodge`、`ColorBurn`、`HardLight`、`SoftLight`、`Difference`、`Exclusion`、`Hue`、`Saturation`、`Color`、`Luminosity`。可將上述任意名稱作為 `BM` 鍵的值。 |
| **這與使用高階 API 有何不同？** | 高階 API（例如 `PdfPage.AddImage`）會抽象掉圖形狀態。直接編輯 COS 字典可讓您細緻控制渲染參數，這些是高階 API 所未暴露的。 |

## 重點回顧

您現在已掌握如何使用 Aspose.Pdf **建立自訂圖形狀態**、編輯 ExtGState 字典、定義不透明度與混合模式參數，並將變更持久化。此技巧可實現透明覆蓋、自訂混合運算以及每個物件的圖形控制等進階渲染效果。

## 後續步驟

* 探索其他圖形狀態鍵，例如 `LW`（線寬）或 `LC`（線端點）以進一步自訂筆畫。（次要關鍵字：Aspose.Pdf ExtGState editing）  
* 結合多個自訂狀態，建立可重複使用的渲染設定檔。（次要關鍵字：PDF graphics state dictionary）  
* 將 `SetExtGraphicsState` 運算子與文字渲染結合，實作具可控不透明度的浮水印效果。（次要關鍵字：PDF transparency settings）  
* 參考 Aspose.Pdf 文件中 **low‑level COS manipulation** 章節，深入了解 PDF 內部結構。（次要關鍵字：modify PDF resources dictionary）

歡迎將程式碼套用於多頁文件、不同的不透明度值或其他混合模式。多加實驗即可發掘自訂圖形狀態在 PDF 工作流程中的全部潛力。

## 接下來該學什麼？

以下教學與本指南所示技術密切相關，能協助您進一步掌握 API 功能並探索其他實作方式：

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}