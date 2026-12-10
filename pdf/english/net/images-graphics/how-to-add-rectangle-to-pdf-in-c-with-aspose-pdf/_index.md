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
og_description: Add rectangle shape to PDF in C# by loading PDF document C# and accessing
  first page PDF. Follow this step‑by‑step tutorial for reliable results.
og_image_alt: Code editor showing how to add rectangle to PDF using C#
og_title: Add rectangle shape to PDF in C# – complete Aspose.Pdf guide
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

If you need to **add rectangle to PDF** in a C# application, this guide shows the exact steps. You will load a PDF document, access the first page, create a rectangle shape, and write the changes back to disk.

Adding a rectangle to PDF files is a common requirement for highlighting sections, creating form‑like overlays, or building simple graphics. By following the code below you obtain a reusable pattern that you can extend with other shapes, colors, or opacity settings.

## What you will learn

* How to **load PDF document C#** using Aspose.Pdf.
* How to **access first page PDF** safely.
* How to create a rectangle and **add rectangle shape to PDF**.
* How to verify that the rectangle fits inside the page boundaries.
* How to save the updated file without losing existing content.

## Step 1: Load PDF document C#  

Loading the source file is the first operation.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Drawing;
using System.Drawing;

// Load the PDF document
Document doc = new Document("YOUR_DIRECTORY/input.pdf");
```

## Step 2: Access first page PDF  

Pages in Aspose.Pdf are 1‑based, so the first page is retrieved with index 1. This step demonstrates the exact phrase **access first page PDF**.

```csharp
// Access the first page (pages are 1‑based)
Page page = doc.Pages[1];
```

## Step 3: Create the rectangle shape  

Now you define the geometry of the rectangle you want to add. The constructor parameters are `(x, y, width, height)` where the origin `(0,0)` is the lower‑left corner of the page.

```csharp
// Define a rectangle shape (x, y, width, height)
Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(10, 10, 200, 200);

// Optional: customize the appearance
rect.GraphInfo = new GraphInfo
{
    Color = Aspose.Pdf.Color.Black,   // stroke color
    LineWidth = 2          // thickness in points
};
```

## Step 4: Verify the rectangle fits within the page boundaries  

Before adding the shape, you should ensure it does not exceed the page size.

```csharp
// Verify the rectangle fits within the page boundaries
if (rect.CheckBounds(page.PageInfo.Width, page.PageInfo.Height))
{
    // Step 5 will run here
}
else
{
    // Adjust rectangle or log a warning
    throw new InvalidOperationException("Rectangle exceeds page dimensions.");
}
```

If you skip this step and the rectangle spills over, some viewers may clip the shape or report errors.

## Step 5: Add rectangle shape to PDF  

When the bounds check succeeds, you add the rectangle to the page by placing it inside a `Graph` and then adding that graph to the page’s paragraphs.

```csharp
// Create a graph that matches the page size
var graph = new Graph(page.PageInfo.Width, page.PageInfo.Height);

// Add the rectangle shape to the graph
graph.Shapes.Add(rect);

// Insert the graph into the page content
page.Paragraphs.Add(graph);
```

## Step 6: Save the updated PDF  

Finally, write the modified document back to disk. You can overwrite the original file or create a new one.

```csharp
// Save the updated PDF
doc.Save("YOUR_DIRECTORY/output.pdf");
```

## Complete, runnable example

Below is a self‑contained console program that incorporates every step. Copy the code into a new C# project, adjust the file paths, and run it.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Drawing;
using System.Drawing;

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
            Color = Aspose.Pdf.Color.Black,
            LineWidth = 2
        };

        // Verify bounds before adding
        if (rect.CheckBounds(page.PageInfo.Width, page.PageInfo.Height))
        {
            // Add rectangle shape to PDF
            var graph = new Graph(page.PageInfo.Width, page.PageInfo.Height);
            graph.Shapes.Add(rect);
            page.Paragraphs.Add(graph);
        }
        else
        {
            System.Console.WriteLine("Rectangle does not fit on the page.");
            return;
        }

        // Save the result
        doc.Save("YOUR_DIRECTORY/output.pdf");

        System.Console.WriteLine("Rectangle added successfully.");
    }
}
```

**Expected output** – After execution, `output.pdf` contains the original content plus a black‑bordered rectangle positioned 10 pt from the lower‑left corner.

## Handling common variations

| Situation | Recommended change |
|-----------|--------------------|
| Page size differs (e.g., A4 vs. Letter) | Use `page.Rect.Width` and `page.Rect.Height` to calculate a rectangle that fits dynamically. |
| Multiple pages require the same rectangle | Loop over `doc.Pages` and repeat the add operation for each page. |

These variations illustrate how the **add graphics pdf c#** approach scales beyond a single shape.

## Pro tips


## Conclusion

You now know how to **add a rectangle to a PDF** in C# by loading a PDF document, adding a rectangle shape, and saving the updated file.

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create PDF Document in C# – Add Page to PDF & Rectangle](/pdf/english/net/programming-with-pdf-pages/create-pdf-document-in-c-add-page-to-pdf-rectangle/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}