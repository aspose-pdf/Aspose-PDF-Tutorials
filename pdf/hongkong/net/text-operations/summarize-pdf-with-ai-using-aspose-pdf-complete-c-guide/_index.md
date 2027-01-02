---
category: document-processing
date: 2027-01-01
description: 使用 C# 以 AI 摘要 PDF。本步驟指南說明如何從 PDF 中提取摘要，並將其保存為新 PDF 檔案。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: zh-hant
lastmod: 2027-01-01
og_description: 使用 C# 以 AI 摘要 PDF。了解如何使用 Aspose.PDF AI 與 OpenAI 從 PDF 中提取摘要，然後將結果儲存為新
  PDF。
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: 使用 AI 摘要 PDF – 完整 C# 指南
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  headline: Summarize PDF with AI using Aspose.PDF – complete C# guide
  type: TechArticle
- description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  name: Summarize PDF with AI using Aspose.PDF – complete C# guide
  steps:
  - name: Create a new .NET console project
    text: 'Open a terminal and run:'
  - name: Add the complete source code
    text: Replace the content of `Program.cs` with the following code. It follows
      the exact workflow needed to **extract summary from PDF** and optionally write
      the summary back to a PDF file.
  - name: Run the program
    text: '1. Create a folder named `Data` inside the project directory (the code
      will also create it automatically). 2. Copy the PDF you want to summarize into
      `Data/input.pdf`. 3. Execute the application:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- OpenAI
- AI
title: 使用 Aspose.PDF 及 AI 摘要 PDF – 完整 C# 指南
url: /zh-hant/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# 使用 Aspose.PDF 以 AI 摘要 PDF – 完整 C# 指南

如果您需要 **summarize PDF with AI**，本教學提供即時可執行的解決方案。結合 Aspose.PDF AI 與 OpenAI，您只需幾行 C# 程式碼即可 **extract summary from PDF**。

您將會看到如何設定 OpenAI 客戶端、產生純文字摘要、建立該摘要的 PDF 版本，並將結果寫入磁碟——無需手動複製貼上。

## 前置條件

* .NET 6.0 或更新版本已安裝（範例目標為 .NET 6）  
* Aspose.PDF AI 授權（開發可使用免費試用版）  
* OpenAI API 金鑰（可從 OpenAI 入口網站取得）  
* Visual Studio 2022 或任何支援 .NET 6 的 IDE  

## 使用 AI 摘要 PDF – 步驟實作

### 步驟 1：建立新的 .NET 主控台專案

在終端機中執行以下指令：

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

加入所需的 NuGet 套件：

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

這些套件讓您可以使用 `Aspose.Pdf.AI` 命名空間以及官方的 OpenAI .NET 客戶端。

### 步驟 2：加入完整的原始碼

將 `Program.cs` 的內容取代為以下程式碼。它遵循完整的工作流程，以 **extract summary from PDF**，並可選擇將摘要寫回 PDF 檔案。

```csharp
using Aspose.Pdf;
using Aspose.Pdf.AI;
using OpenAI;
using OpenAI.Authentication;
using System;
using System.IO;
using System.Threading.Tasks;

namespace PdfSummarizer
{
    class Program
    {
        // Replace this with your actual OpenAI key.
        private const string ApiKey = "YOUR_OPENAI_API_KEY";

        static async Task Main(string[] args)
        {
            try
            {
                await SummarizeDocumentAsync();
                Console.WriteLine("\nSummarization completed successfully.");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Demonstrates how to summarize a PDF with AI and optionally save the summary as a PDF.
        /// </summary>
        private static async Task SummarizeDocumentAsync()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Prepare input and output folders
            // -----------------------------------------------------------------
            string dataDir = Path.Combine(Directory.GetCurrentDirectory(), "Data");
            Directory.CreateDirectory(dataDir); // Ensure the folder exists.

            // The PDF you want to summarize.
            string inputPdfPath = Path.Combine(dataDir, "input.pdf");

            if (!File.Exists(inputPdfPath))
                throw new FileNotFoundException($"Input file not found: {inputPdfPath}");

            // -----------------------------------------------------------------
            // 2️⃣ Initialise the OpenAI client (real API call)
            // -----------------------------------------------------------------
            using var openAiClient = new OpenAIClient(new OpenAIAuthentication(ApiKey));

            // -----------------------------------------------------------------
            // 3️⃣ Configure the summary copilot options
            // -----------------------------------------------------------------
            var options = OpenAISummaryCopilotOptions.Create()
                .WithTemperature(0.5)          // 0 = deterministic, 1 = very creative
                .WithDocument(inputPdfPath);   // Pass the PDF file path

            // -----------------------------------------------------------------
            // 4️⃣ Create the summary copilot instance
            // -----------------------------------------------------------------
            ISummaryCopilot summaryCopilot = AICopilotFactory.CreateSummaryCopilot(openAiClient, options);

            // -----------------------------------------------------------------
            // 5️⃣ Retrieve the plain‑text summary
            // -----------------------------------------------------------------
            string summaryText = await summaryCopilot.GetSummaryAsync();
            Console.WriteLine("=== Text Summary ===");
            Console.WriteLine(summaryText);

            // -----------------------------------------------------------------
            // 6️⃣ (Optional) Get the summary as a PDF document
            // -----------------------------------------------------------------
            Document summaryPdf = await summaryCopilot.GetSummaryDocumentAsync();

            // -----------------------------------------------------------------
            // 7️⃣ Save the PDF summary
            // -----------------------------------------------------------------
            string outputPdfPath = Path.Combine(dataDir, "Summary_out.pdf");
            await summaryCopilot.SaveSummaryAsync(outputPdfPath);
            Console.WriteLine($"\nPDF summary saved to: {outputPdfPath}");
        }
    }
}
```

#### 為何每個部分都很重要

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` 會建立完整驗證的客戶端。將其包在 `using` 區塊中可釋放底層的 HTTP 資源。  
* **Temperature** – `0.5` 提供事實準確性與少量創意的平衡，適合文件摘要。  
* **`WithDocument`** – 可接受檔案路徑、`Stream` 或原始文字。提供路徑是 **extract summary from PDF** 最簡單的方式。  
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – 前者回傳純文字，後者回傳可直接儲存的 `Aspose.Pdf.Document`。依需求選擇使用。  
* **`SaveSummaryAsync`** – 非同步寫入 PDF 摘要至磁碟，讓大型應用程式的 UI 保持回應。  

### 步驟 3：執行程式

1. 在專案目錄內建立名為 `Data` 的資料夾（程式碼也會自動建立）。  
2. 將欲摘要的 PDF 複製到 `Data/input.pdf`。  
3. 執行應用程式：

```bash
dotnet run
```

您應該會在主控台看到純文字摘要，且同一資料夾內會產生新的 `Summary_out.pdf` 檔案。

#### 預期的主控台輸出

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

開啟 `Summary_out.pdf` 會以 PDF 文件格式顯示相同的摘要。

## 常見變化與邊緣情況

| 情況 | 如何調整程式碼 |
|-----------|-----------------------|
| **大型 PDF（>10 MB）** | 開啟 `FileStream`（`FileMode.Open, FileAccess.Read, FileShare.Read`），並將該串流傳遞給 `WithDocument(stream)`，以避免將整個檔案載入記憶體。 |
| **自訂提示** | 在選項中加入 `.WithPrompt("Summarize the executive highlights only:")`，以引導 AI 採用特定風格。 |
| **不同模型** | 若需要更便宜或更快速的模型，可加入 `.WithModel("gpt-4o-mini")`。 |
| **不需要 PDF 輸出** | 省略 `GetSummaryDocumentAsync` 與 `SaveSummaryAsync`；純文字結果通常已足以用於記錄或後續處理。 |

## 專業技巧

* **Reuse the OpenAI client** – 若需要在一次執行中摘要多個 PDF，請在迴圈外部僅建立一次客戶端。  

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索其他實作方式。

- [如何在 C# 中使用 Aspose.Pdf.AI 初始化 OpenAI API 客戶端並以 AI 摘要 PDF](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [使用 Aspose.PDF for .NET 提取與儲存特定 PDF 頁面的完整指南](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [使用 Aspose.PDF for .NET 提取 PDF 欄位值：逐步指南](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)