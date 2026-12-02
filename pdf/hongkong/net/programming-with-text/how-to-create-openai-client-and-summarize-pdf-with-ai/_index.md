---
category: general
date: 2026-12-02
description: 在 C# 中建立 OpenAI 客戶端，使用 Aspose.Pdf.AI 以 AI 摘要 PDF。學習在數分鐘內產生 PDF 摘要並將 PDF
  轉換為摘要。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: zh-hant
lastmod: 2026-12-02
og_description: 在 C# 中建立 OpenAI 客戶端並使用 AI 摘要 PDF。本教學展示如何使用 Aspose.Pdf.AI 產生 PDF 摘要以及將
  PDF 轉換為摘要。
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: 建立 OpenAI 客戶端並使用 AI 摘要 PDF – 完整 C# 教學
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Create OpenAI client in C# and summarize PDF with AI using Aspose.Pdf.AI.
    Learn to generate PDF summary and convert PDF to summary in minutes.
  headline: How to create OpenAI client and summarize PDF with AI
  type: TechArticle
tags:
- OpenAI
- PDF
- C#
- Aspose.Pdf.AI
title: 點樣建立 OpenAI 客戶端並以 AI 摘要 PDF
url: /zh-hant/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何建立 OpenAI 客戶端並使用 AI 摘要 PDF

如果您需要在 .NET 專案中 **建立 OpenAI 客戶端**，本指南將逐步說明如何操作，並使用該客戶端 **使用 AI 摘要 PDF**。最終您會得到一份簡潔的摘要文件以及可嵌入任何地方的純文字版本。

本教學涵蓋所有必要步驟，從安裝 Aspose.Pdf.AI 套件到儲存產生的摘要 PDF。無需外部參考；程式碼範例完整且可直接執行。

## 先決條件

在開始之前，請確保您已具備：

* 已安裝 .NET 6.0 或更新版本  
* Aspose.Pdf.AI 授權（或免費試用）  
* 具備 chat/completion 端點存取權的 OpenAI API 金鑰  
* Visual Studio 2022（或任何支援 C# 的 IDE）  

以上項目即為下列解決方案唯一的相依性。

## 步驟 1：安裝 Aspose.Pdf.AI NuGet 套件

在解決方案資料夾的終端機中執行：

```bash
dotnet add package Aspose.Pdf.AI
```

此套件包含 `OpenAIClient`、copilot 工廠以及稍後會使用的 PDF 處理類別。

## 步驟 2：建立 OpenAI 客戶端

以下第一行可執行的程式碼會建立與 OpenAI 服務通訊的客戶端。請將 `YOUR_API_KEY` 替換為您從 OpenAI 入口網站取得的金鑰。

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*為何重要*：`OpenAIClient` 物件負責維持 HTTP 連線、驗證標頭與重試機制。僅建立一次並在多次呼叫間重複使用，可降低延遲並避免重複的 token 交換。

## 步驟 3：設定摘要 copilot 選項

您必須告訴 copilot 要讀取哪個 PDF 以及輸出要多 deterministic。temperature 控制隨機性；`0.5` 的數值在創意與可重現性之間取得平衡。

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*為何重要*：`WithDocument` 方法會將來源 PDF 上傳至 AI 引擎，讓模型能擷取上下文。調整 temperature 會影響產生摘要的措辭風格。

## 步驟 4：建構摘要 copilot

copilot 物件負責協調 OpenAI 客戶端與摘要引擎之間的互動。

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*為何重要*：工廠模式封裝了複雜的初始化步驟，確保 copilot 正確連結至客戶端與 PDF 來源。

## 步驟 5：產生純文字摘要（如何摘要 PDF）

非同步呼叫會回傳一個字串，內容為來源 PDF 的精簡版。

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**預期輸出** – 一段（或多段）文字，概括 `SampleDocument.pdf` 的主要概念。長度取決於原始文件與 temperature 設定。

## 步驟 6：取得包含摘要的 PDF 文件（產生 PDF 摘要）

若您需要視覺化的呈現，可請求摘要的 PDF 版本。此方法會回傳一個 `Aspose.Pdf.Document` 物件。

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

您可以在記憶體中檢視 `summaryDoc`、加入額外頁面，或在寫入前與其他 PDF 合併。

## 步驟 7：將摘要 PDF 儲存至磁碟（將 PDF 轉為摘要）

最後，將摘要 PDF 寫入您指定的位置。

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

`SaveSummaryAsync` 方法會自動處理檔案建立、壓縮與中繼資料注入。

## 完整、可執行範例

以下是一個自包含的主控台應用程式，執行上述所有步驟。將程式碼複製到新的 .NET 主控台專案，並在替換佔位值後執行。

```csharp
using System;
using System.Threading.Tasks;
using Aspose.Pdf;
using Aspose.Pdf.AI;

class Program
{
    // Replace with your actual OpenAI API key
    private const string ApiKey = "YOUR_API_KEY";

    // Adjust paths to match your environment
    private const string SourcePdfPath = "YOUR_DIRECTORY/SampleDocument.pdf";
    private const string OutputPdfPath = "YOUR_DIRECTORY/Summary_out.pdf";

    static async Task Main()
    {
        // Step 1: Create OpenAI client
        using var openAiClient = OpenAIClient
            .CreateWithApiKey(ApiKey)
            .Build();

        // Step 2: Set up summary copilot options
        var summaryOptions = OpenAISummaryCopilotOptions
            .Create()
            .WithTemperature(0.5)
            .WithDocument(SourcePdfPath);

        // Step 3: Build the summary copilot
        ISummaryCopilot summaryCopilot =
            AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);

        // Step 4: Generate plain‑text summary
        string summaryText = await summaryCopilot.GetSummaryAsync();
        Console.WriteLine("=== Text Summary ===");
        Console.WriteLine(summaryText);
        Console.WriteLine();

        // Step 5: Get PDF version of the summary
        Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();

        // Step 6: Save the PDF summary to a file
        await summaryCopilot.SaveSummaryAsync(OutputPdfPath);
        Console.WriteLine($"=== PDF Summary saved to {OutputPdfPath} ===");
    }
}
```

### 程式碼功能說明

| 步驟 | 操作 | 原因 |
|------|------|------|
| 1 | 使用您的 API 金鑰實例化 `OpenAIClient` | 提供對 OpenAI 服務的驗證存取 |
| 2 | 設定 temperature 與來源 PDF | 控制輸出變異性並告訴引擎要讀取哪個檔案 |
| 3 | 透過工廠建立 `ISummaryCopilot` | 確保客戶端與選項正確連結 |
| 4 | 呼叫 `GetSummaryAsync` | 取得簡潔的文字摘要 |
| 5 | 呼叫 `GetSummaryDocumentAsync` | 產生包含相同摘要的 PDF |
| 6 | 呼叫 `SaveSummaryAsync` | 將 PDF 持久化至磁碟供後續使用 |

## 常見變化與例外情況

* **不同的 temperature 值** – 較低的數值 (`0.0 – 0.3`) 產生較 deterministic 的摘要；較高的數值 (`0.7 – 1.0`) 則會加入創意措辭。請依需求的語氣選擇。
* **大型 PDF** – 若文件超過 10 MB，建議將其切分為多個段落，分別摘要。API 每次只接受單一檔案，上傳分段可避免大小限制。
* **自訂提示詞** – 若需要特定結構的摘要（例如項目符號），可使用 `OpenAISummaryCopilotOptions` 的 `WithPrompt(string)` 方法在前面加入指示。
* **錯誤處理** – 將非同步呼叫包在 `try … catch` 區塊中，以優雅地處理網路逾時或驗證失敗等情況。

```csharp
try
{
    string summary = await summaryCopilot.GetSummaryAsync();
    // Process summary...
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Summarization failed: {ex.Message}");
}
```

## 專業小技巧

* **在同一應用程式內重複使用 OpenAI 客戶端**，可減少連線開銷。  
* **快取產生的 PDF**，若預期會對同一來源文件多次請求，這樣可避免不必要的 API 呼叫並節省點數。  
* **檢查產生的 PDF 中繼資料** (`summaryDoc.Info`)，將來源檔案資訊寫入，可協助審計追蹤。

## 結論

現在您已掌握如何 **建立 OpenAI 客戶端**、設定摘要選項，並使用 Aspose.Pdf.AI **產生 PDF 摘要**。完整範例同時示範了純文字摘要與 PDF 版摘要，涵蓋從來源文件到儲存輸出的完整工作流程。

接下來您可以探索自訂提示詞、多文件彙總，或與回傳即時摘要的 Web API 整合等進階功能。嘗試調整 temperature 與提示詞工程，以微調產出內容的風格。

祝開發順利！

## 接下來該學什麼？

以下教學與本指南所示技巧密切相關，能進一步擴展您的應用。每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能並在專案中嘗試不同實作方式。

- [How to initialize OpenAI API client in C# with Aspose.Pdf.AI and summarize PDF with AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Generate PDF summary with Aspose.Pdf.AI and OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [How to convert PDF to summary with Aspose.Pdf.AI in C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}