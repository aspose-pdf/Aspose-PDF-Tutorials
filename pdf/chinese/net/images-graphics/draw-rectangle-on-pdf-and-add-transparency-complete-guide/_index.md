---
category: general
date: 2026-12-20
description: 使用 Aspose.Pdf for .NET 在 PDF 上绘制矩形并添加透明度。了解实现半透明黄色矩形的具体步骤、代码和技巧。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: zh
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: 在 PDF 上绘制矩形并添加透明度 – 分步指南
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
title: draw rectangle on pdf and add transparency – complete guide
url: /zh/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 PDF 上绘制矩形并添加透明度 – 完整指南

如果您需要 **在 PDF 上绘制矩形** 并 **为 PDF 添加透明度**，本指南提供了一个可直接运行的解决方案。您将学习如何加载已有的 PDF，创建定义不透明度的 `ExtGState` 对象，并使用 Aspose.Pdf for .NET 渲染一个填充透明度为 50% 的黄色矩形。

本教程涵盖您所需的全部内容：必需的 NuGet 包、每行代码、图形状态为何重要，以及如何避免常见陷阱，例如缺少资源条目或不合法的透明度值。完成后，您将拥有一个可直接放入任何 C# 项目的完整示例。

## 前提条件

* .NET 6.0 SDK 或更高版本（代码同样适用于 .NET Framework 4.7+）。  
* Visual Studio 2022 或任何支持 C# 的 IDE。  
* Aspose.Pdf for .NET 许可证（免费评估版可用于测试）。  
* 一个名为 `input.pdf` 的 PDF 文件，放置在代码可引用的文件夹中。

无需额外的第三方库。

## 在 PDF 上绘制矩形 – 加载文档

第一步是打开源 PDF。使用 `using` 语句可确保文档正确释放，防止文件锁定。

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

*为什么这很重要*：`Document` 在内存中表示整个 PDF 文件。使用 `using` 块打开它可确保在完成保存更改后立即释放文件句柄。

## 为 PDF 添加透明度 – 创建 ExtGState 条目

PDF 图形使用 **ExtGState** 字典来存储诸如不透明度等图形状态参数。Aspose.Pdf 通过 `ExtGState` 类公开此功能，您可以将其添加到页面的资源中。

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

*为什么这很重要*：`FillOpacity` 属性控制形状内部的透明程度。将其设为 0.5 可使矩形填充 50% 透明，这是 **为 PDF 添加透明度** 的核心。

### 实用技巧

如果多个对象需要相同的透明度，请复用同一个 `GS0` 条目，而不是创建新的 `ExtGState`。这可以减小文件体积并保持资源字典整洁。

## 创建矩形图形

现在我们可以绘制形状。通过设置其 `GraphicsState` 属性，将矩形与刚才定义的图形状态关联起来。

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

*为什么这很重要*：通过设置 `GraphicsState = "GS0"`，我们告诉 PDF 渲染器使用之前定义的透明度值。矩形呈黄色，但填充遵循 50% 的透明度。

### 边缘情况

如果矩形显示为完全不透明，请确认 `ExtGState` 条目已正确添加到 `page.Resources.ExtGState`。某些 PDF 包含多个资源字典（例如用于 XObject），请确保编辑的是目标页面所属的字典。

## 保存修改后的 PDF

最后，将更新后的文档写回磁盘。

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

运行程序后，打开 `output.pdf`。您应该会看到一个内部半透明的黄色矩形，底层内容得以透显。

## 完整、可运行的示例

将所有内容整合在一起，以下是一个可直接编译运行的单文件示例。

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

**预期输出**

运行程序会生成 `output.pdf`。在任意 PDF 查看器中打开它，您将看到一个内部透明度为 50% 的黄色矩形，底下的文字或图像会显现出来。

## 结论

现在您已经掌握了使用 Aspose.Pdf for .NET **在 PDF 上绘制矩形** 并 **为 PDF 添加透明度** 的方法。关键步骤如下：

1. 加载文档。  
2. 添加具有所需不透明度的 `ExtGState`。  
3. 创建 `Rectangle` 形状，分配图形状态，并将其添加到页面。  
4. 保存文档。

接下来，您可以尝试不同的颜色、透明度级别或其他形状（椭圆、多边形）。也可以探索组合多个图形状态以实现复杂的分层效果。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，帮助您进一步学习。每篇资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [使用 Aspose.Pdf API 在 C# 中绘制 PDF 矩形](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [在 C# 中创建 PDF 文档 – 添加页面并绘制矩形](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [使用 Aspose.PDF for .NET 在 PDF 中绘制对角线](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}