---
category: general
date: 2026-12-02
description: 在 C# 中创建 OpenAI 客户端，并使用 Aspose.Pdf.AI 通过 AI 对 PDF 进行摘要。学习如何快速生成 PDF 摘要，并在几分钟内将
  PDF 转换为摘要。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: zh
lastmod: 2026-12-02
og_description: 在 C# 中创建 OpenAI 客户端并使用 AI 对 PDF 进行摘要。本教程展示如何使用 Aspose.Pdf.AI 生成 PDF
  摘要并将 PDF 转换为摘要。
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: 创建 OpenAI 客户端并使用 AI 对 PDF 进行摘要 – 完整 C# 指南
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
title: 如何创建 OpenAI 客户端并使用 AI 对 PDF 进行摘要
url: /zh/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何创建 OpenAI 客户端并使用 AI 对 PDF 进行摘要

如果您需要在 .NET 项目中 **创建 OpenAI 客户端**，本指南将准确展示如何操作，并随后使用该客户端 **使用 AI 对 PDF 进行摘要**。您将得到一个简洁的摘要文档以及一个可嵌入任何位置的纯文本版本。

本教程涵盖了从安装 Aspose.Pdf.AI 包到保存生成的摘要 PDF 的每一步。无需外部引用；代码示例完整且可直接运行。

## 前置条件

在开始之前，请确保您具备以下条件：

* .NET 6.0 或更高版本已安装  
* Aspose.Pdf.AI 许可证（或免费试用）  
* 具备访问 chat/completion 端点权限的 OpenAI API 密钥  
* Visual Studio 2022（或任何支持 C# 的 IDE）  

这些项目是下面解决方案唯一的依赖项。

## 第一步：安装 Aspose.Pdf.AI NuGet 包

在解决方案文件夹中打开终端并运行：

```bash
dotnet add package Aspose.Pdf.AI
```

该包包含 `OpenAIClient`、copilot 工厂以及后续将使用的 PDF 处理类。

## 第二步：创建 OpenAI 客户端

第一行可执行代码创建了与 OpenAI 服务通信的客户端。将 `YOUR_API_KEY` 替换为您从 OpenAI 门户获取的密钥。

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*为什么这很重要*：`OpenAIClient` 对象维护 HTTP 连接、身份验证头和重试逻辑。只实例化一次并在调用之间复用，可降低延迟并避免冗余的令牌交换。

## 第三步：配置摘要 Copilot 选项

您必须告诉 copilot 要读取哪个 PDF，以及输出的确定性程度。temperature 控制随机性；`0.5` 的取值在创造力和可复现性之间取得平衡。

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*为什么这很重要*：`WithDocument` 方法将源 PDF 上传至 AI 引擎，使模型能够提取上下文。调整 temperature 会影响生成摘要的措辞。

## 第四步：构建摘要 Copilot

Copilot 对象协调 OpenAI 客户端与摘要引擎之间的交互。

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*为什么这很重要*：工厂模式封装了复杂的初始化步骤，确保 Copilot 正确连接到客户端和 PDF 源。

## 第五步：生成纯文本摘要（如何对 PDF 进行摘要）

异步调用返回一个字符串，包含源 PDF 的浓缩内容。

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**预期输出** — 一个（或多个）段落，捕捉 `SampleDocument.pdf` 的主要思想。长度取决于原始文档和 temperature 设置。

## 第六步：获取包含摘要的 PDF 文档（生成 PDF 摘要）

如果您更喜欢可视化的呈现方式，可请求摘要的 PDF 版本。该方法返回一个 `Aspose.Pdf.Document` 对象。

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

您可以在内存中检查 `summaryDoc`，添加额外页面，或在持久化之前与其他 PDF 合并。

## 第七步：将摘要 PDF 保存到磁盘（将 PDF 转换为摘要）

最后，将摘要 PDF 写入您选择的位置。

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

`SaveSummaryAsync` 方法会自动处理文件创建、压缩和元数据注入。

## 完整、可运行的示例

下面是一个自包含的控制台应用程序，执行上述所有步骤。将代码复制到新的 .NET 控制台项目中，并在替换占位符后运行。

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

### 代码功能说明

| 步骤 | 操作 | 原因 |
|------|--------|--------|
| 1 | 使用您的 API 密钥实例化 `OpenAIClient` | 提供对 OpenAI 服务的认证访问 |
| 2 | 配置 temperature 和源 PDF | 控制输出的可变性并告知引擎读取哪个文件 |
| 3 | 通过工厂创建 `ISummaryCopilot` | 确保客户端和选项正确连接 |
| 4 | 调用 `GetSummaryAsync` | 获取简洁的文本摘要 |
| 5 | 调用 `GetSummaryDocumentAsync` | 生成包含相同摘要的 PDF |
| 6 | 调用 `SaveSummaryAsync` | 将 PDF 持久化到磁盘以供后续使用 |

## 常见变体和边缘情况

* **不同的 temperature 值** – 较低的值（`0.0 – 0.3`）产生更确定性的摘要；较高的值（`0.7 – 1.0`）则引入更具创意的措辞。根据所需语气进行选择。  
* **大 PDF** – 对于大于 10 MB 的文档，考虑将其拆分为多个章节并分别摘要。API 每次请求仅接受单个文件，分块可避免大小限制。  
* **自定义提示** – 如需遵循特定结构（例如项目符号）的摘要，可在 `OpenAISummaryCopilotOptions` 上使用 `WithPrompt(string)` 方法预置指令。  
* **错误处理** – 将异步调用包装在 `try … catch` 块中，以优雅地处理网络超时或身份验证失败等情况。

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

## 专业技巧

* **在同一应用中复用 OpenAI 客户端**，以减少连接开销。  
* **缓存生成的 PDF**，如果预期对同一源文档会有重复请求，可避免不必要的 API 调用并节省额度。  
* **检查生成的 PDF 元数据**（`summaryDoc.Info`），嵌入源文件引用，有助于审计追踪。

## 结论

您现在已经掌握了 **创建 OpenAI 客户端**、配置摘要选项以及使用 Aspose.Pdf.AI **生成 PDF 摘要** 文件的完整流程。完整示例展示了纯文本摘要和基于 PDF 的版本，覆盖了从源文档到保存输出的全部工作流。

接下来，您可以探索自定义提示、多文档聚合或与返回摘要的 Web API 集成等额外功能。尝试不同的 temperature 设置和提示工程，以微调生成内容的风格。

祝编码愉快！

## 接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，构建在本教程演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在自己的项目中探索替代实现方案。

- [如何在 C# 中使用 Aspose.Pdf.AI 初始化 OpenAI API 客户端并使用 AI 对 PDF 进行摘要](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [使用 Aspose.Pdf.AI 和 OpenAI 生成 PDF 摘要](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [如何在 C# 中使用 Aspose.Pdf.AI 将 PDF 转换为摘要](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}