---
category: document-processing
date: 2027-01-01
description: 使用 C# 的 AI 对 PDF 进行摘要。本分步指南展示了如何从 PDF 中提取摘要并将其保存为新的 PDF 文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: zh
lastmod: 2027-01-01
og_description: 使用 C# 的 AI 对 PDF 进行摘要。了解如何使用 Aspose.PDF AI 和 OpenAI 从 PDF 中提取摘要，然后将结果保存为新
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
title: 使用 Aspose.PDF 的 AI 对 PDF 进行摘要 – 完整 C# 指南
url: /zh/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# 使用 Aspose.PDF 的 AI 摘要 PDF – 完整 C# 指南

如果您需要 **使用 AI 摘要 PDF**，本教程提供了一个可直接运行的解决方案。结合 Aspose.PDF AI 与 OpenAI，您只需几行 C# 代码即可 **从 PDF 中提取摘要**。

您将看到如何配置 OpenAI 客户端、生成纯文本摘要、创建该摘要的 PDF 版本，并将结果写入磁盘——无需手动复制粘贴。

## 前置条件

* 已安装 .NET 6.0 或更高版本（示例针对 .NET 6）
* Aspose.PDF AI 许可证（免费试用可用于开发）
* OpenAI API 密钥（可从 OpenAI 门户获取）
* Visual Studio 2022 或任何支持 .NET 6 的 IDE

## 使用 AI 摘要 PDF – 步骤实现

### 步骤 1：创建新的 .NET 控制台项目

打开终端并运行：

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

添加所需的 NuGet 包：

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

这些包让您可以访问 `Aspose.Pdf.AI` 命名空间以及官方的 OpenAI .NET 客户端。

### 步骤 2：添加完整源代码

将 `Program.cs` 的内容替换为以下代码。它遵循了 **从 PDF 中提取摘要** 所需的完整工作流，并可选择将摘要写回 PDF 文件。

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

#### 各部分重要性说明

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` 用于创建完全认证的客户端。将其放在 `using` 块中可释放底层 HTTP 资源。
* **Temperature** – `0.5` 提供了事实准确性与一定创造性的平衡，适合文档摘要。
* **`WithDocument`** – 接受文件路径、`Stream` 或原始文本。提供路径是 **从 PDF 中提取摘要** 最简单的方式。
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – 前者返回纯文本，后者返回可直接保存的 `Aspose.Pdf.Document`。根据工作流选择使用。
* **`SaveSummaryAsync`** – 异步将 PDF 摘要写入磁盘，在大型应用中保持 UI 响应。

### 步骤 3：运行程序

1. 在项目目录下创建名为 `Data` 的文件夹（代码也会自动创建）。  
2. 将要摘要的 PDF 复制到 `Data/input.pdf`。  
3. 执行应用程序：

```bash
dotnet run
```

您应该会在控制台看到纯文本摘要，并在同一文件夹中生成一个新的 `Summary_out.pdf` 文件。

#### 预期的控制台输出

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

打开 `Summary_out.pdf` 将显示相同的摘要，以 PDF 文档的形式呈现。

## 常见变体和边缘情况

| Situation | How to adapt the code |
|-----------|-----------------------|
| **大 PDF（>10 MB）** | 打开一个 `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) 并将流传递给 `WithDocument(stream)`，以避免将整个文件加载到内存中。 |
| **自定义提示** | 在选项中添加 `.WithPrompt("Summarize the executive highlights only:")`，以引导 AI 使用特定风格。 |
| **不同模型** | 如果需要更便宜或更快的模型，追加 `.WithModel("gpt-4o-mini")`。 |
| **不需要 PDF 输出** | 省略 `GetSummaryDocumentAsync` 和 `SaveSummaryAsync`；纯文本结果通常足以用于日志或后续处理。 |

## 专业技巧

* **Reuse the OpenAI client** – 如果您需要在一次运行中摘要多个 PDF，请在循环外部创建一次客户端。

## 接下来您应该学习什么？

以下教程涵盖了与本指南演示的技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在自己的项目中探索替代实现方案。

- [如何在 C# 中使用 Aspose.Pdf.AI 初始化 OpenAI API 客户端并使用 AI 摘要 PDF](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [使用 Aspose.PDF for .NET 提取并保存特定 PDF 页面 – 综合指南](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [使用 Aspose.PDF for .NET 提取 PDF 字段值 – 步骤指南](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)