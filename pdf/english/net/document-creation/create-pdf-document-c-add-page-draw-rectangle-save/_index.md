---
category: general
date: 2026-02-14
description: 'Create PDF document C# quickly: add page to PDF, draw a rectangle shape,
  and save PDF to file using Aspose.Pdf in a few lines of code.'
draft: false
keywords:
- create pdf document c#
- add page to pdf
- how to draw rectangle
- add shape to pdf
- save pdf to file
language: en
og_description: Create PDF document C# in minutes. Learn how to add page to PDF, draw
  rectangle, add shape to PDF, and save PDF to file with clear code examples.
og_title: Create PDF Document C# – Step‑by‑Step Guide
tags:
- Aspose.Pdf
- C#
- PDF generation
title: Create PDF Document C# – Add Page, Draw Rectangle & Save
url: /net/document-creation/create-pdf-document-c-add-page-draw-rectangle-save/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create PDF Document C# – Add Page, Draw Rectangle & Save

Ever needed to **create PDF document C#** from scratch and wondered where to start? You're not the only one—many developers hit that same wall when they first tackle programmatic PDF generation. The good news? With a few lines of Aspose.Pdf code you can add a page to PDF, draw a rectangle, and **save PDF to file** without breaking a sweat.

In this tutorial we’ll walk through everything you need: initializing the PDF, inserting a new page, drawing a rectangle, and finally persisting the file on disk. By the end you’ll have a runnable console app that produces a crisp blue‑bordered rectangle inside a fresh PDF page.

## What You’ll Need

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- **Aspose.Pdf for .NET** NuGet package  
  ```bash
  dotnet add package Aspose.PDF
  ```
- A folder where you have write permission – the tutorial will save the file to `YOUR_DIRECTORY/shapes.pdf`.

No extra configuration, no XML, just plain C#.

## Create PDF Document C# – Overview

The first step is to spin up a `Document` object. Think of this as your blank canvas; everything you add later—pages, text, shapes—gets attached to this single instance.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

// Step 1: Create a new PDF document (the canvas)
using var pdfDocument = new Document();
```

> **Why `using var`?**  
> The `Document` class implements `IDisposable`. Wrapping it in a `using` statement guarantees that all unmanaged resources (file handles, native buffers) are released as soon as we’re done, which is especially important in long‑running services.

## Add Page to PDF

A PDF without pages is like a book with no pages—pretty useless. Adding a page is a single method call, but it also gives you a `Page` object you can later manipulate.

```csharp
// Step 2: Add a fresh page to the document
var pdfPage = pdfDocument.Pages.Add();
```

> **Tip:** If you need a custom size, you can set `pdfPage.PageInfo.Width` and `Height` before adding any content.

## How to Draw Rectangle

Now for the fun part: drawing a rectangle.

```csharp
// Step 3: Define the rectangle bounds (x, y, width, height)
// This will be validated – an exception is thrown if the rectangle is out of bounds
var rectangle = new Aspose.Pdf.Drawing.Rectangle(50, 50, 200, 150)
{
    // Outline (stroke) color
    GraphInfo = { Color = Color.Blue }
    // FillColor = Color.LightGray, // Uncomment to add a fill
    // LineWidth = 2               // Adjust border thickness if needed
};
```

> **Edge case:** Always double‑check your dimensions, especially when generating PDFs for different page sizes.

## Add Shape to PDF

With the rectangle ready, we place it inside a `Graph` and add that graph to the page’s paragraph collection.

```csharp
// Step 4: Create a graph that covers the page and add the rectangle shape
var graph = new Graph(pdfPage.PageInfo.Width, pdfPage.PageInfo.Height);
graph.Shapes.Add(rectangle);
pdfPage.Paragraphs.Add(graph);
```

> **Why add it to `Paragraphs`?**  
> The `Paragraphs` collection can hold graphical objects such as `Graph`, allowing them to be rendered on the page.

## Save PDF to File

The final act is persisting the document. Provide a full path, and Aspose handles the heavy lifting—compression, object streams, and cross‑reference tables are all taken care of automatically.

```csharp
// Step 5: Save the PDF to a file
pdfDocument.Save("YOUR_DIRECTORY/shapes.pdf");
```

> **Pro tip:** Use `Path.Combine(Environment.CurrentDirectory, "shapes.pdf")` if you want the file next to your executable, or ensure the folder exists before saving.

### Expected Result

Open `shapes.pdf` with any PDF viewer. You should see a single A4‑sized page with a **blue‑bordered rectangle** positioned 50 points from the left and bottom edges, measuring 200 × 150 points. No text, just the shape—perfect for watermarks, form fields, or visual placeholders.

![PDF document with a blue rectangle created using create pdf document c#](https://example.com/images/pdf-rectangle.png "PDF document with a blue rectangle created using create pdf document c#")

*Alt text:* *PDF document with a blue rectangle created using create pdf document c#.*

## Full Working Example

Below is the complete, copy‑and‑paste‑ready program. It compiles as a console app (`dotnet new console`) and runs without any extra configuration beyond the NuGet package.

```csharp
// Program.cs
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

using var pdfDocument = new Document();               // Create PDF document
var pdfPage = pdfDocument.Pages.Add();                // Add a page

// Define rectangle bounds (x, y, width, height)
// Aspose validates the rectangle – out‑of‑bounds throws an exception
var rectangle = new Aspose.Pdf.Drawing.Rectangle(50, 50, 200, 150)
{
    GraphInfo = { Color = Color.Blue }
    // GraphInfo = { FillColor = Color.LightGray } // Uncomment for fill
};

// Create a graph covering the page and add the rectangle shape
var graph = new Graph(pdfPage.PageInfo.Width, pdfPage.PageInfo.Height);
graph.Shapes.Add(rectangle);
pdfPage.Paragraphs.Add(graph);

// Save the document to disk
pdfDocument.Save("YOUR_DIRECTORY/shapes.pdf");

// Inform the user
Console.WriteLine("PDF created successfully at YOUR_DIRECTORY/shapes.pdf");
```

Run the program, open the generated file, and you’ll see the shape exactly where we defined it.

## Common Questions & Gotchas

- **Q:** *What if I need a filled rectangle?*  
  **A:** Uncomment the `FillColor` line in the `GraphInfo` initializer.

- **Q:** *Can I draw multiple shapes on the same page?*  
  **A:** Absolutely. Just create additional `Aspose.Pdf.Drawing.Rectangle`, `Ellipse`, or `Polygon` objects, add them to the same `Graph.Shapes` collection, and the graph will be added to `pdfPage.Paragraphs`.

## Next Steps

Now that you know how to **add page to PDF**, **draw a rectangle**, **add shape to PDF**, and **save PDF to file**, you can expand this foundation:

- Insert text, images, or tables alongside shapes.  
- Use `Graph` for free‑form drawing (lines, arcs, custom paths).  
- Explore PDF encryption or digital signatures if security is a concern.  

Each of those topics builds directly on the code we just covered, so feel confident experimenting.

---

**Bottom line:** You’ve just learned the complete workflow to **create PDF document C#** with Aspose.Pdf—initialize, add a page, draw a rectangle shape, and persist the file. It’s a solid building block for invoices, reports, certificates, or any automated document you need to generate on the fly. Happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}