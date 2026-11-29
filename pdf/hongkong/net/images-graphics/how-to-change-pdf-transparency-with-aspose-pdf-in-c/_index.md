---
category: general
date: 2026-11-28
description: 使用 C# 的 Aspose.PDF 更改 PDF 透明度，並學習如何高效儲存已修改的 PDF 檔案。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: zh-hant
lastmod: 2026-11-28
og_description: 使用 Aspose.PDF 於 C# 更改 PDF 透明度。跟隨此完整指南編輯圖形狀態並儲存已修改的 PDF 檔案。
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: 使用 Aspose.PDF 更改 PDF 透明度 – C# 教程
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
title: 如何在 C# 中使用 Aspose.PDF 更改 PDF 透明度
url: /zh-hant/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.PDF 更改 PDF 透明度

如果您需要在文件中**更改 PDF 透明度**，本指南將向您展示如何使用 Aspose.PDF for .NET 完成此操作。您還將學習正確的**儲存已修改 PDF**檔案方式，以確保變更得以保留。

當您想要覆蓋浮水印、建立半透明註釋，或將影像與底層內容混合時，變更 PDF 透明度是一項常見需求。本教學將完整說明整個流程——從載入來源 PDF、更新其圖形狀態，到最終儲存修改後的檔案。

## 前置條件

在開始之前，請確保您已具備：

- .NET 6.0 或更新版本已安裝  
- Aspose.PDF for .NET 授權（或免費評估金鑰）  
- 一個名為 `input.pdf` 的 PDF 檔案，放置於您可參考的資料夾中（將 `YOUR_DIRECTORY` 替換為實際路徑）  

除 `Aspose.Pdf` 之外，無需其他 NuGet 套件。

## 更改 PDF 透明度 – 步驟說明指南

變更 PDF 透明度的核心在於編輯頁面資源字典中的 *ExtGState* 字典。此字典中的每個條目定義了一個圖形狀態，包含不透明度與混合模式設定。

### 步驟 1：載入 PDF 文件

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**此步驟的重要性：**  
開啟文件會在記憶體中建立可供 Aspose.PDF 操作的表示。所有後續的變更皆會套用於此物件，然後再儲存。

### 步驟 2：存取第一頁的資源

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**說明：**  
資源字典包含字型、影像以及 *ExtGState* 條目等物件。編輯它可讓您注入新的圖形狀態，以控制透明度。

### 步驟 3：取得或建立 ExtGState 字典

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

**此步驟的重要性：**  
如果 PDF 已經定義了 *ExtGState* 字典，必須重複使用；否則就建立一個新的。這可確保 PDF 的有效性。

### 步驟 4：建立具有不透明度值的新圖形狀態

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

**說明：**  
- `CA` 控制筆畫操作（輪廓）的不透明度。  
- `ca` 控制填充操作（實心形狀）的不透明度。  
- `BM` 定義新內容與現有內容的混合方式。將其設定為 **Normal** 可保留一般的合成行為。

### 步驟 5：將圖形狀態插入 ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**此步驟的重要性：**  
此鍵 (`GS0`) 會成為之後在內容串流中使用的參考，以套用透明度設定。

### 步驟 6：將圖形狀態套用至頁面內容（可選）

如果您想將新狀態套用至現有的頁面元素，必須修改頁面的內容串流。以下是一個最小範例，使用新建立的圖形狀態繪製半透明矩形。

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**注意：**  
如果您只需要更改現有物件（例如其他地方加入的浮水印）的透明度，可能需要定位並取代其圖形狀態參考。此情況較為進階，超出本基礎教學的範圍。

### 步驟 7：儲存已修改的 PDF

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**此步驟的重要性：**  
呼叫 `Save` 會將更新後的文件寫入磁碟。檔案現在包含新的圖形狀態 (`GS0`) 以及您加入的任何額外內容。

## 儲存已修改的 PDF – 最佳實踐

- **覆寫或新檔案：** 覆寫原始檔案可能有風險；儲存至新位置（`output.pdf`）可保留來源檔。  
- **效能提示：** 若處理多頁，請在呼叫 `Save` 前批次完成修改，以避免重複 I/O。  
- **授權檢查：** 確保在儲存前已套用 Aspose.PDF 授權 (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`)，否則會加入試用水印。

## 常見陷阱與避免方法

| 症狀 | 原因 | 解決方案 |
|---------|-------|-----|
| `KeyNotFoundException` 在存取 "ExtGState" 時發生 | 頁面沒有 ExtGState 字典。 | 使用 **步驟 3** 的建立邏輯，若缺少則新增。 |
| PDF 檢視器中看不到透明度 | 檢視器快取了舊內容，或圖形狀態未套用至任何物件。 | 確保在內容串流中引用新狀態 (`GS0`)，如 **步驟 6** 所示。 |
| 輸出檔案損毀 | PDF 版本不匹配或缺少必要物件。 | 始終讓 Aspose.PDF 處理物件參考；避免在顯示的步驟之外手動操作低階 COS 物件。 |

## 完整可執行範例

以下是一個完整、可直接執行的主控台程式，包含所有步驟：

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

**預期結果：**  
執行程式會在同一目錄下產生 `output.pdf`。在任何 PDF 檢視器中開啟該檔案，第一頁會顯示一個半透明的紅色矩形（填充不透明度 50%），底層頁面內容仍完整可見，因為填充不透明度被降低。

## 結論

您現在已了解如何使用 Aspose.PDF for .NET **更改 PDF 透明度**，以及如何正確 **儲存已修改的 PDF** 檔案。本教學涵蓋了載入文件、編輯 *ExtGState* 字典、建立自訂圖形狀態、可選地將其套用至頁面內容，以及持久化變更的步驟。

### 往後步驟

- 嘗試不同的不透明度值（`ca` 與 `CA`）以達到理想的視覺效果。  
- 透過遍歷 `pdfDocument.Pages`，將圖形狀態套用至多個頁面。  
- 將透明度變更與其他圖形操作（如影像疊加或文字浮水印）結合。  

掌握這些技巧後，您即可建立能程式化處理透明度、混合與視覺樣式的高階 PDF 操作流程。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南技術密切相關的主題，並以完整可執行的程式碼範例與步驟說明，協助您掌握更多 API 功能，並在專案中探索其他實作方式。

- [Save Modified PDF with Aspose.PDF – Complete C# Guide](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Add transparency to PDF with Aspose.PDF – Complete C# Guide](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Change PDF Opacity with Aspose.PDF – Complete C# Guide](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}