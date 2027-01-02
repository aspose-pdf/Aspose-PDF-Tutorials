---
category: pdf-manipulation
date: 2027-01-01
description: 使用 Aspose.Pdf for .NET 新增 extgstate 條目於 PDF – 步驟說明，教您在 C# 中修改 PDF 圖形狀態並控制透明度。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add extgstate entry pdf
- Aspose.Pdf for .NET
- C# PDF graphics state
- modify PDF resources
- ExtGState dictionary
- PDF transparency settings
language: zh-hant
lastmod: 2027-01-01
og_description: 使用 Aspose.Pdf for .NET 快速新增 extgstate 條目至 PDF。了解如何修改 PDF 資源、設定透明度以及在
  C# 中控制圖形狀態。
og_image_alt: Illustration of adding an ExtGState entry to a PDF using Aspose.Pdf
  in C#
og_title: 使用 Aspose.Pdf 為 PDF 添加 extgstate 條目 – C# 教程
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add extgstate entry pdf with Aspose.Pdf for .NET – step‑by‑step guide
    to modify PDF graphics state and control transparency in C#.
  headline: Add extgstate entry pdf using Aspose.Pdf in C#
  type: TechArticle
tags:
- Aspose.Pdf
- C#
- PDF
title: 使用 Aspose.Pdf 在 C# 中為 PDF 新增 extgstate 條目
url: /zh-hant/net/images-graphics/add-extgstate-entry-pdf-using-aspose-pdf-in-c/
---

# 使用 Aspose.Pdf 在 C# 中新增 extgstate 條目 PDF

**Add extgstate entry pdf** 是在需要控制 PDF 檔案的透明度、混合模式或其他 graphics‑state 參數時的常見需求。本教學將示範如何載入 PDF、編輯頁面資源、建立新的 graphics‑state 字典、將其插入 ExtGState 字典，並儲存修改後的文件——全部使用 Aspose.Pdf for .NET。

您將看到一個完整且可執行的範例，支援 .NET 6.0 或更新版本，讓您能將此技術整合至 console 應用程式、Web API 或背景服務，且無需額外工具。

## 您需要的環境

- .NET 6.0 或更新版本（程式碼亦可在 .NET Framework 4.6+ 上執行）
- **Aspose.Pdf for .NET** NuGet 套件 (`Aspose.Pdf`)
- 您想要修改的 PDF 檔案（範例中命名為 `input.pdf`）
- 開發環境，例如 Visual Studio 或 VS Code

## 步驟 1：載入來源 PDF（add extgstate entry pdf – load）

第一步是開啟現有的 PDF 檔案。Aspose.Pdf 的 `Document` 類別代表整個 PDF，並讓您直接存取頁面、資源以及低階 PDF 物件。

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

// Load the PDF from disk
string pdfPath = @"YOUR_DIRECTORY\input.pdf";
using (var pdfDocument = new Document(pdfPath))
{
    // All subsequent operations are performed inside this using block
```

> **小技巧：** 將 `Document` 包在 `using` 陳述式中，即使發生例外，也會自動釋放檔案句柄。

## 步驟 2：存取第一頁的資源編輯器（modify PDF resources）

每個 PDF 頁面都有一個 *Resources* 字典，用於儲存字型、影像和 graphics‑state 物件。若要修改該字典，需要使用 `DictionaryEditor`。

```csharp
    // Get the first page (pages are 1‑based)
    var firstPage = pdfDocument.Pages[1];

    // Create an editor for the page’s Resources dictionary
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

`DictionaryEditor` 讓您能讀取、加入或取代條目，而不必直接處理低階 COS 物件。

## 步驟 3：取得（或建立）ExtGState 字典（ExtGState dictionary）

**ExtGState 字典** 保存具名的 graphics‑state 物件，例如透明度設定。如果字典不存在，Aspose.Pdf 會自動建立一個空的字典。

```csharp
    // Obtain the ExtGState dictionary; create it if missing
    var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                        ?? new CosPdfDictionary(pdfDocument);
```

現在 `extGStateDict` 已可接受新的條目。

## 步驟 4：建立新的 graphics‑state 字典（C# PDF graphics state）

graphics‑state 字典包含如 `CA`（描邊不透明度）、`ca`（填充不透明度）以及 `BM`（混合模式）等鍵。您可以設定 PDF 規範支援的任意組合。

```csharp
    // Create an empty dictionary for the new graphics state
    var newGraphicsState = new CosPdfDictionary(pdfDocument);

    // Define the entries you need
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),          // Stroke opacity = 100 %
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),        // Fill opacity = 50 %
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))     // Blend mode = Normal
    };

    // Add each entry to the dictionary
    foreach (var entry in graphicsStateEntries)
        newGraphicsState.Add(entry);
```

> **為何這些鍵重要：**  
> • `CA` 與 `ca` 控制描邊與填充的透明度呈現方式。  
> • `BM` 定義混合模式；預設為 `Normal`，但您可使用 `Multiply`、`Screen` 等以產生創意效果。

## 步驟 5：將新 graphics state 插入 ExtGState（PDF 透明度設定）

為新狀態指定唯一名稱（例如 `GS0`）。將其加入 ExtGState 字典後，即可在頁面的任何內容串流中引用。

```csharp
    // Add the new graphics state under a custom name
    extGStateDict.Add("GS0", newGraphicsState);

    // Store the updated ExtGState dictionary back into the page resources
    resourcesEditor["ExtGState"] = extGStateDict;
```

任何內容串流現在都能使用 `gs` 運算子引用 `/GS0`，以套用定義好的透明度與混合模式。

## 步驟 6：儲存修改後的 PDF（add extgstate entry pdf – save）

最後，將變更寫入新檔案。您可以覆寫原始檔案，或保留兩個版本以作比較。

```csharp
    // Save the updated PDF
    pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
}
```

### 預期結果

當您在 PDF 檢視器中開啟 `output.pdf` 時，任何使用 graphics state `/GS0` 的繪圖操作，填充不透明度將為 50 %，而描邊不透明度保持 100 %。若在內容串流中加入使用 `gs` 運算子的矩形，即可立即看到透明效果。

## 完整可執行範例

將以下程式碼複製貼上至 console 專案，即可看到完整流程。

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

class AddExtGStateExample
{
    static void Main()
    {
        // Step 1: Load the source PDF
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        using (var pdfDocument = new Document(pdfPath))
        {
            // Step 2: Get the first page and its resources dictionary editor
            var firstPage = pdfDocument.Pages[1];
            var resourcesEditor = new DictionaryEditor(firstPage.Resources);

            // Step 3: Access (or create) the ExtGState dictionary
            var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                                ?? new CosPdfDictionary(pdfDocument);

            // Step 4: Create a new graphics state dictionary
            var newGraphicsState = new CosPdfDictionary(pdfDocument);
            var graphicsStateEntries = new[]
            {
                new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
                new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
                new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
            };
            foreach (var entry in graphicsStateEntries)
                newGraphicsState.Add(entry);

            // Step 5: Add the new graphics state to ExtGState
            extGStateDict.Add("GS0", newGraphicsState);
            resourcesEditor["ExtGState"] = extGStateDict;

            // Step 6: Save the modified PDF
            pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
        }

        Console.WriteLine("ExtGState entry added successfully.");
    }
}
```

執行程式，然後開啟 `output.pdf` 以驗證 graphics state 已成功加入。

## 常見變化與邊緣案例

| 情境 | 如何調整程式碼 |
|-----------|-----------------------|
| **多頁面** | 迭代 `pdfDocument.Pages`，對每個需要新狀態的頁面重複步驟 2‑5。 |
| **不同的不透明度值** | 修改傳遞給 `CosPdfNumber` 的數字（例如 `0.2` 代表 20 % 不透明度）。 |
| **自訂混合模式** | 將 `"Normal"` 替換為 `"Multiply"`、`"Screen"` 或任何 PDF 規範的混合模式。 |
| **名稱衝突** | 在加入前檢查 `extGStateDict.ContainsKey("GS0")`，或使用其他鍵名，例如 `"GS1"`。 |
| **儲存至串流** | 在 Web API 中使用 `pdfDocument.Save(outputStream)` 取代檔案路徑。 |

## 效能考量

- **記憶體使用量：** 完全載入大型 PDF 會佔用大量記憶體。若僅需修改單一頁面，可考慮使用 `PdfProcessor`（在較新版本的 Aspose.Pdf 中提供），其以串流方式運作。
- **執行緒安全性：** `Document` 實例不是執行緒安全的。若平行處理多個 PDF，請為每個執行緒建立獨立的 `Document`。

## 後續步驟

既然您已了解 **如何新增 extgstate entry pdf**，接下來可以：

- 將新 graphics state 套用至現有內容串流（`gs /GS0` 運算子）。
- 結合多個 graphics state 以產生如投影或柔和遮罩等效果。
- 探索 Aspose.Pdf for .NET 的其他功能，如影像壓縮、表單欄位處理與 PDF/A 轉換。

欲深入了解，請參閱官方 Aspose.Pdf 文件中的 [graphics state objects](https://docs.aspose.com/pdf/net/graphics-state/) 以及 PDF 規範第 8.4.4 節，內含完整支援鍵的清單。

---

*祝程式開發順利！若遇到任何問題，歡迎留下評論或前往 Aspose 社群論壇尋求更多技巧。*

## 接下來您可以學習什麼？

以下教學涵蓋與本指南密切相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能，並在專案中探索其他實作方式。

- [使用 Aspose.PDF 新增自訂 ExtGState PDF – 步驟指南](/pdf/english/net/images-graphics/add-custom-extgstate-pdf-with-aspose-pdf-step-by-step-guide/)
- [使用 Aspose.PDF for .NET (C#) 為 PDF 新增 graphics state](/pdf/english/net/programming-with-operators/how-to-add-graphics-state-pdf-using-aspose-pdf-in-c/)
- [使用 Aspose PDF 在 C# 中為 PDF 新增透明度 – 步驟指南](/pdf/english/net/images-graphics/add-transparency-to-pdf-with-aspose-pdf-in-c-step-by-step-gu/)