---
category: general
date: 2026-12-20
description: 在 PDF 上繪製矩形並使用 Aspose.Pdf for .NET 添加透明度。了解確切的步驟、程式碼和技巧，以呈現半透明的黃色矩形。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: zh-hant
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: 在 PDF 上繪製矩形並加入透明度 – 逐步指南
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
title: 在 PDF 上畫矩形並加入透明效果 – 完整指南
url: /zh-hant/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 PDF 上繪製矩形並加入透明度 – 完整指南

如果你需要 **在 PDF 上繪製矩形** 同時 **為 PDF 加入透明度**，本指南提供即用即跑的解決方案。你將學會如何載入既有 PDF、建立定義不透明度的 `ExtGState` 物件，並使用 Aspose.Pdf for .NET 繪製一個填充透明度為 50 % 的黃色矩形。

本教學涵蓋所有必備資訊：所需的 NuGet 套件、每一行程式碼、為何圖形狀態很重要，以及如何避免常見的資源條目缺失或不合法的不透明度值等問題。完成後，你將擁有一個可直接放入任何 C# 專案的完整範例。

## 先決條件

在開始之前，請確保你已具備：

* .NET 6.0 SDK 或更新版本（此程式碼亦可於 .NET Framework 4.7+ 執行）。  
* Visual Studio 2022 或任何支援 C# 的 IDE。  
* Aspose.Pdf for .NET 授權（免費評估版可用於測試）。  
* 一個名為 `input.pdf` 的 PDF 檔案，放置於程式碼可參考的資料夾中。

不需要額外的第三方函式庫。

## 在 PDF 上繪製矩形 – 載入文件

第一步是開啟來源 PDF。使用 `using` 陳述式可確保文件正確釋放，避免檔案被鎖定。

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

*為何重要*：`Document` 代表整個 PDF 檔案於記憶體中的映像。以 `using` 區塊開啟可在完成儲存變更後立即釋放檔案句柄。

## 在 PDF 上加入透明度 – 建立 ExtGState 條目

PDF 圖形使用 **ExtGState** 字典來儲存圖形狀態參數（例如不透明度）。Aspose.Pdf 透過 `ExtGState` 類別將此功能公開，你只需要將它加入頁面的資源中。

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

*為何重要*：`FillOpacity` 屬性決定形狀內部的透明程度。將其設為 0.5 即可讓矩形的填色透明度為 50 %，這正是 **為 PDF 加入透明度** 的核心。

### 實用技巧

若多個物件需要相同的不透明度，請重複使用同一個 `GS0` 條目，而非每次都建立新的 `ExtGState`。這樣可減少檔案大小，並保持資源字典整潔。

## 建立矩形圖形

現在可以繪製形狀了。我們透過設定 `GraphicsState` 屬性，將矩形與剛才定義的圖形狀態關聯起來。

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

*為何重要*：設定 `GraphicsState = "GS0"` 後，PDF 渲染器會套用先前定義的透明度值。矩形會呈現黃色，但填色會遵循 50 % 的透明度。

### 邊緣情況

如果矩形看起來完全不透明，請確認 `ExtGState` 條目已正確加入 `page.Resources.ExtGState`。某些 PDF 可能包含多個資源字典（例如 XObject），務必編輯目標頁面所屬的字典。

## 儲存已修改的 PDF

最後，將更新後的文件寫回磁碟。

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

執行程式後，開啟 `output.pdf`。你應該會看到一個黃色矩形，其內部半透明，底下的內容得以顯示。

## 完整、可執行範例

將所有步驟整合在一起，以下是一個可直接編譯執行的單一檔案範例。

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

**預期輸出**

執行程式會產生 `output.pdf`。在任何 PDF 檢視器中開啟，你會看到一個黃色矩形，其內部透明度為 50 %，底下的文字或影像會透過顯示。

## 結論

你現在已掌握如何使用 Aspose.Pdf for .NET **在 PDF 上繪製矩形** 並 **為 PDF 加入透明度**。關鍵步驟如下：

1. 載入文件。  
2. 新增具有所需不透明度的 `ExtGState`。  
3. 建立 `Rectangle` 形狀，指定圖形狀態，並加入頁面。  
4. 儲存文件。

接下來，你可以嘗試不同的顏色、不透明度等級，或是其他形狀（橢圓、多邊形）。亦可探索結合多個圖形狀態以實現更複雜的分層效果。祝開發愉快！

## 接下來應該學什麼？

以下教學與本指南的技巧密切相關，能幫助你進一步掌握 API 功能並探索其他實作方式：

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}