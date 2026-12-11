---
category: general
date: 2026-09-27
description: Learn how to add rectangle to PDF in C# while you load PDF document C#
  and access first page PDF with Aspose.Pdf.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add rectangle to pdf
- access first page pdf
- load pdf document c#
- add graphics pdf c#
language: en
lastmod: 2026-09-27
og_description: Add a rectangle to a PDF in C# by loading a PDF document and accessing the first page. Follow this step‑by‑step tutorial for reliable results.
og_image_alt: Code editor showing how to add rectangle to PDF using C#
og_title: Add a rectangle to a PDF in C# – complete Aspose.Pdf guide
schemas:
- author: Aspose
  dateModified: '2026-09-27'
  description: Learn how to add rectangle to PDF in C# while you load PDF document
    C# and access first page PDF with Aspose.Pdf.
  headline: How to add rectangle to PDF in C# with Aspose.Pdf
  type: TechArticle
tags:
- Aspose.Pdf
- C#
- PDF manipulation
title: Draw rectangle on PDF using Aspose.Pdf API in C#
url: /net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to add a rectangle to a PDF in C# using Aspose.Pdf

If you need to **add a rectangle to a PDF** in a C# application, this guide shows the exact steps. You will load a PDF document, access the first page, create a rectangle shape, and write the changes back to disk. The solution works with Aspose.Pdf .NET and requires no external tools.

Adding a rectangle to PDF files is a common requirement for highlighting sections, creating form‑like overlays, or building simple graphics. By following the code below you obtain a reusable pattern that you can extend with other shapes, colors, or opacity settings.

## What you will learn

* How to **load PDF document C#** using Aspose.Pdf.
* How to **access first page PDF** safely.
* How to create a rectangle and **add a rectangle shape to a PDF**.
* How to verify that the rectangle fits inside the page boundaries.
* How to save the updated file without losing existing content.

The tutorial assumes you have a basic C# development environment (Visual Studio 2022 or later) and a valid Aspose.Pdf license. No additional NuGet packages are required beyond `Aspose.PDF`.

## Step 1: Load PDF document C#  

Loading the source file is the first operation.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

// Load the PDF document
Document doc = new Document("YOUR_DIRECTORY/input.pdf");
```

*Why this step matters* – The `Document` object represents the whole PDF. If the file cannot be opened, an exception is thrown, so you should verify the path before calling the constructor in production code.

## Step 2: Access first page PDF  

Pages in Aspose.Pdf are 1‑based, so the first page is retrieved with index 1. This step demonstrates the exact phrase **access first page PDF**.

```csharp
// Access the first page (pages are 1‑based)
Page page = doc.Pages[1];
```

*Why this matters* – Manipulating the correct page prevents accidental edits on later pages.

## Step 3: Create the rectangle shape  

Now you define the geometry of the rectangle you want to add. The constructor parameters are `(x, y, width, height)` where the origin `(0,0)` is the lower‑left corner of the page.

```csharp
// Define a rectangle shape (x, y, width, height)
Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(10, 10, 200, 200);

// Optional: customize the appearance
rect.GraphInfo = new GraphInfo
{
    Color = Color.Black,   // stroke color
    LineWidth = 2          // thickness in points
};
```

*Why this matters* – Setting `GraphInfo` controls how the rectangle is rendered.

## Step 4: Verify the rectangle fits within the page boundaries  

Before adding the shape, you should ensure it does not exceed the page size. This prevents rendering artifacts and keeps the PDF spec compliant.

```csharp
// Verify the rectangle fits within the page boundaries
bool fits = rect.Left >= 0 &&
            rect.Bottom >= 0 &&
            rect.Left + rect.Width <= page.Rect.Width &&
            rect.Bottom + rect.Height <= page.Rect.Height;

if (!fits)
{
    throw new InvalidOperationException("Aspose.Pdf.Rectangle exceeds page dimensions.");
}
```

*Why this matters* – The check guarantees that the rectangle is fully inside the printable area.

## Step 5: Add rectangle shape to PDF  

When the bounds check succeeds, you add the rectangle to the page by placing it inside a `Graph` and then adding that graph to the page’s paragraph collection.

```csharp
// Add the rectangle shape to the page
var graph = new Graph(page.Rect.Width, page.Rect.Height);
graph.Shapes.Add(rect);
page.Paragraphs.Add(graph);
```

*Why this matters* – The `Graph` object holds drawing shapes. Adding the graph to `page.Paragraphs` inserts the rectangle into the page’s content stream, making it visible in any PDF viewer.

## Step 6: Save the updated PDF  

Finally, write the modified document back to disk. You can overwrite the original file or create a new one.

```csharp
// Save the updated PDF
doc.Save("YOUR_DIRECTORY/output.pdf");
```

*Why this matters* – Saving finalizes all changes. If you need to preserve the original, choose a different output path as shown.

## Complete, runnable example

Below is a self‑contained console program that incorporates every step. Copy the code into a new C# project, adjust the file paths, and run it.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class AddRectangleExample
{
    static void Main()
    {
        // Load the PDF document (load pdf document c#)
        Document doc = new Document("YOUR_DIRECTORY/input.pdf");

        // Access first page PDF
        Page page = doc.Pages[1];

        // Create a rectangle shape
        Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(10, 10, 200, 200);
        rect.GraphInfo = new GraphInfo
        {
            Color = Color.Black,
            LineWidth = 2
        };

        // Verify bounds before adding
        bool fits = rect.Left >= 0 &&
                    rect.Bottom >= 0 &&
                    rect.Left + rect.Width <= page.Rect.Width &&
                    rect.Bottom + rect.Height <= page.Rect.Height;

        if (!fits)
        {
            System.Console.WriteLine("Aspose.Pdf.Rectangle does not fit on the page.");
            return;
        }

        // Add rectangle shape to PDF
        var graph = new Graph(page.Rect.Width, page.Rect.Height);
        graph.Shapes.Add(rect);
        page.Paragraphs.Add(graph);

        // Save the result
        doc.Save("YOUR_DIRECTORY/output.pdf");

        System.Console.WriteLine("Aspose.Pdf.Rectangle added successfully.");
    }
}
```

**Expected output** – After execution, `output.pdf` contains the original content plus a black‑bordered rectangle positioned 10 pt from the lower‑left corner. Opening the file in Adobe Acrobat or any PDF viewer shows the rectangle overlay on the first page.

## Handling common variations

| Situation | Recommended change |
|-----------|--------------------|
| Page size differs (e.g., A4 vs. Letter) | Use `page.Rect.Width` and `page.Rect.Height` to calculate a rectangle that fits dynamically. |
| You need a filled rectangle | Set `rect.GraphInfo.FillColor = Color.LightGray;`. |
| Multiple pages require the same rectangle | Loop over `doc.Pages` and repeat the add operation for each page. |

These variations illustrate how the **add graphics pdf c#** approach scales beyond a single shape.

## Pro tips

* **Error handling** – Wrap the entire flow in a `try/catch` block to capture `FileNotFoundException`, `InvalidOperationException`, and Aspose‑specific `PdfException`.

## Conclusion

You now know how to **add a rectangle to a PDF** in C# by loading a document, creating a drawing shape, and inserting it via a `Graph`.

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create PDF Document in C# – Add Page to PDF & Rectangle](/pdf/english/net/programming-with-pdf-pages/create-pdf-document-in-c-add-page-to-pdf-rectangle/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}