---
category: document-processing
date: 2026-12-28
description: 学习如何使用 Aspose.PDF 更改 PDF 中的填充不透明度，保存修改后的 PDF 文件，并应用混合模式实现自定义透明度。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: zh
lastmod: 2026-12-28
og_description: 在 PDF 中更改填充不透明度，保存修改后的 PDF，并使用 Aspose.PDF 应用混合模式。请按照此完整示例来控制 PDF 透明度。
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: 使用 Aspose.PDF 更改 PDF 填充不透明度 – 步骤指南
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
url: /zh/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.PDF 更改 PDF 中的填充不透明度

如果您需要在现有 PDF 中**更改填充不透明度**，本指南提供了完整且可运行的解决方案。您将学习如何调整填充不透明度、应用混合模式，以及使用 Aspose.PDF for .NET 库**保存修改后的 PDF**文件。

更改填充不透明度是创建水印、叠加图形或添加细微阴影时的常见需求。下面的步骤涵盖了从项目设置到验证生成的 PDF 的全部内容。

## 前置条件

在开始之前，请确保您具备以下条件：

* .NET 6.0 SDK 或更高版本已安装  
* Visual Studio 2022（或任何 C# IDE）  
* Aspose.PDF for .NET 许可证或免费评估密钥  
* 一个名为 `input.pdf` 的 PDF 文件，放置在代码可引用的文件夹中  

这些要求非常基础；代码可在 Windows、macOS 和 Linux 上运行，因为 Aspose.PDF 是跨平台的。

## 步骤 1：创建新的 C# 控制台项目

打开终端或 Visual Studio 命令提示符并运行：

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` 命令会拉取最新的稳定版 Aspose.PDF，支持更改 PDF 透明度所需的 graphics‑state 字典。

## 步骤 2：加载 PDF 文档

将 `YOUR_DIRECTORY/` 替换为包含 `input.pdf` 的绝对或相对路径。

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

在 `using` 块中加载文档可确保操作完成后自动释放所有文件句柄。

## 步骤 3：创建具有所需不透明度的 graphics‑state 对象

Aspose.PDF 提供了 `GraphicsState` 类，直接映射到 PDF **ExtGState** 字典。您可以在该对象上设置填充不透明度 (`FillOpacity`)、描边不透明度 (`StrokeOpacity`) 和混合模式 (`BlendMode`)。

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

* `FillOpacity` 控制填充路径的不透明度——这就是您所需的**更改填充不透明度**。  
* `StrokeOpacity` 控制描边路径的不透明度。  
* `BlendMode` 允许您应用自定义混合模式；默认是 `Normal`，但您可以将其替换为任何 PDF 标准名称，例如 `Multiply` 或 `Overlay`。

### 专业提示
如果需要多个不透明度设置，创建额外的条目（`GS1`、`GS2` …）并在内容流中引用相应的键。

## 步骤 4：在内容流中使用 graphics state（可选）

为了立即看到效果，您可以绘制一个使用新 graphics state 的半透明矩形。`ContentStream` 类允许您构建低层次的 PDF 操作符。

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

如果只需要修改已有对象，也可以编辑原始内容流而不是添加新流。这种做法更高级，已在下面的 **Aspose PDF 示例** 部分进行说明。

## 步骤 5：保存修改后的 PDF

最后，将更新后的文档写入新文件：

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

`Save` 方法会覆盖同名的已有文件，因此如果想替换源文件，也可以直接使用原始文件名。

### 预期输出

运行程序会打印确认行：

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

打开 `output.pdf` 可看到原始页面加上一个半透明的蓝色矩形（如果您添加了可选内容流）。矩形的填充不透明度为 50 %，证明 **更改填充不透明度** 操作已成功。

## 完整源代码 – 完整的 **Aspose PDF 示例**

将以下代码复制到 `Program.cs` 文件中，调整 `pdfDir` 路径后直接运行，无需其他更改。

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

运行此程序会生成一个 `output.pdf`，其内容与 `input.pdf` 相同，并包含您定义的透明度更改。

## 常见问题与边缘情况处理

### 与使用 `PdfCanvas` 有何不同？

`PdfCanvas` 提供高级绘图方法，但会抽象掉低层次的 graphics‑state 字典。直接编辑 `ExtGState`（如本示例所示）可让您对 **更改 PDF 透明度** 进行细粒度控制，适用于任何已有内容，而不仅限于新绘制的对象。

### 如果 PDF 已经包含名为 `GS0` 的 `ExtGState` 条目怎么办？

使用相同键创建新条目会覆盖之前的定义。如果想保留原始条目，请选择不同的键（例如 `GS1`），并在内容流中引用该键。

### 我能只为页面上的一部分对象更改不透明度吗？

可以。在需要影响的对象之前插入 `q`（保存 graphics state），然后应用 `GS0 gs`，绘制对象，最后使用 `Q`（恢复 graphics state）。这样可将不透明度更改限制在选定的绘制指令上。

### `GraphicsState` 类在所有 Aspose.PDF 版本中都可用吗？

`GraphicsState` 自 Aspose.PDF for .NET 版本 21.12 起即已提供。如果您使用的是更旧的版本，请升级到最新的包以访问上述属性。

## 结论

您现在已经掌握了如何使用 Aspose.PDF **更改 PDF 中的填充不透明度**、**应用混合模式**，以及安全地 **保存修改后的 PDF** 文件。示例展示了对 graphics‑state 字典的低层次操作以及可选的内容流添加，以可视化效果。

接下来，您可以探索诸如 **更改描边不透明度**、**添加带透明度的图像水印** 或 **批量处理多个 PDF** 等相关主题。这些都基于您刚刚掌握的 `GraphicsState` 基础。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，每个资源都提供了完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [使用 Aspose.PDF 更改 PDF 不透明度 – 完整 C# 指南](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [如何在 C# 中使用 Aspose.Pdf 更改 PDF 透明度](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [如何使用 Aspose.PDF .NET 更改 PDF 中的印章位置 | 表单与批注](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}