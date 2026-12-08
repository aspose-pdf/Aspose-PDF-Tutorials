---
category: general
date: 2026-03-01
description: Create PDF document using Aspose.PDF in C#. Learn how to add a blank
  page, draw rectangle PDF shape, and save PDF file quickly.
draft: false
keywords:
- create pdf document
- add blank page
- draw rectangle pdf
- add rectangle pdf
- save pdf file
language: en
og_description: Create PDF document with Aspose.PDF. Step‑by‑step guide to add a blank
  page, draw rectangle PDF, and save PDF file efficiently.
og_title: Create PDF Document – Add Blank Page, Draw Rectangle & Save
tags:
- pdf
- csharp
- aspose
- document-generation
title: Create PDF Document – Add Blank Page, Draw Rectangle & Save
url: /net/document-creation/create-pdf-document-add-blank-page-draw-rectangle-save/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create PDF Document – Add Blank Page, Draw Rectangle & Save

Ever needed to **create PDF document** in C# and weren't sure where to start? You're not the only one—many developers hit the same wall when they first automate report generation. The good news is that with Aspose.PDF you can spin up a PDF, add a blank page, draw a rectangle PDF shape, and finally save the PDF file in just a handful of lines.

In this tutorial we’ll walk through every step, explain **why** each call matters, and give you a ready‑to‑run code sample. By the end you’ll know how to **add blank page**, **draw rectangle PDF**, and **save PDF file** without hunting through endless docs.

## Prerequisites

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- Aspose.PDF for .NET NuGet package (`Install-Package Aspose.PDF`)
- A basic understanding of C# syntax (no advanced tricks required)

If you already have those, great—let’s dive in.

## Step 1 – Create PDF Document

The very first thing you do is instantiate the `Document` class. Think of it as opening a fresh notebook where every page you add later will live.

```csharp
using Aspose.Pdf;

// Step 1: Create a new PDF document
var pdfDocument = new Document();
```

> **Why this matters:** `Document` is the root object; without it you cannot add pages or graphics. Creating the document also allocates the internal structures Aspose needs to manage resources efficiently.

## Step 2 – Add Blank Page

A PDF without pages is like a book with no pages—pretty useless. Adding a **blank page** gives you a canvas to draw on.

```csharp
// Step 2: Add a blank page to the document
Page page = pdfDocument.Pages.Add();
```

> **Pro tip:** The `Add()` method returns the newly created `Page` object, so you can chain further operations without a separate lookup.

## Step 3 – Define the Rectangle Shape

Now we specify the rectangle’s coordinates.

```csharp
using Aspose.Pdf.Drawing;

// Step 3: Define a rectangle shape (left, bottom, width, height)
var rectShape = new Aspose.Pdf.Drawing.Rectangle(50, 50, 500, 750);
rectShape.GraphInfo.Color = Color.Blue;          // outline color
rectShape.GraphInfo.LineWidth = 1;               // outline thickness
```

> **What the numbers mean:**  
> - **Left** = 50 points from the left edge  
> - **Bottom** = 50 points from the bottom edge  
> - **Width** = 500 points (so the right edge is at 550)  
> - **Height** = 750 points (so the top edge is at 800)

If you picture this on a standard A4‑size page, the rectangle will sit comfortably in the middle, leaving a nice margin all around.

![Diagram showing a rectangle inside a PDF page](image-placeholder.png){: .align-center alt="create pdf document rectangle example"}

## Step 4 – Draw Rectangle on the Page

Aspose draws vector graphics through a `Graph` object. Add the rectangle shape to the graph and then add the graph to the page’s paragraph collection.

```csharp
using Aspose.Pdf;

// Step 4: Create a graph and add the rectangle shape
var graph = new Graph(page.PageInfo.Width, page.PageInfo.Height);
graph.Shapes.Add(rectShape);

// Add the graph to the page
page.Paragraphs.Add(graph);
```

> **Why a graph?** The `Graph` container holds vector shapes (rectangles, lines, circles, etc.). Adding the graph to the page’s paragraphs renders the shape as page content.

## Step 5 – Save PDF File

The final act is to persist the document to disk. This is where the **save PDF file** operation happens.

```csharp
// Step 5: Save the PDF to a file
pdfDocument.Save(@"C:\Temp\shape.pdf");
```

> **Tip:** Use an absolute path during testing, then switch to a relative path or a stream when deploying to web or cloud environments.

### Full Working Example

Putting it all together, here’s the complete, runnable program:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Create PDF document
        using var pdfDocument = new Document();

        // 2️⃣ Add a blank page
        Page page = pdfDocument.Pages.Add();

        // 3️⃣ Define rectangle shape (left, bottom, width, height)
        var rectShape = new Aspose.Pdf.Drawing.Rectangle(50, 50, 500, 750);
        rectShape.GraphInfo.Color = Color.Blue;
        rectShape.GraphInfo.LineWidth = 1;

        // 4️⃣ Create a graph, add the rectangle, and attach it to the page
        var graph = new Graph(page.PageInfo.Width, page.PageInfo.Height);
        graph.Shapes.Add(rectShape);
        page.Paragraphs.Add(graph);

        // 5️⃣ Save PDF file
        pdfDocument.Save(@"C:\Temp\shape.pdf");

        Console.WriteLine("PDF created successfully at C:\\Temp\\shape.pdf");
    }
}
```

**Expected result:** Open `shape.pdf` and you’ll see a single page with a blue‑bordered rectangle centered, leaving a 50‑point margin on the left and bottom, and a 50‑point margin on the right and top.

## Common Questions & Variations

### What if I need to **add rectangle PDF** with a fill color?
Set the `FillColor` on the shape’s `GraphInfo`:

```csharp
rectShape.GraphInfo.FillColor = Color.LightYellow;
```

### Can I **add blank page** multiple times?
Absolutely. Call `pdfDocument.Pages.Add()` as many times as you need. Each call returns a new `Page` instance you can manipulate individually.

### How do I change the page size before drawing?
Set the `PageInfo` dimensions after creating the page:

```csharp
page.PageInfo.Width = 595;   // A4 width in points
page.PageInfo.Height = 842;  // A4 height in points
```

### Is there a way to **save PDF file** to a memory stream for web responses?
Yes—swap the file path for a `MemoryStream`:

```csharp
using var ms = new MemoryStream();
pdfDocument.Save(ms);
byte[] pdfBytes = ms.ToArray(); // send this over HTTP
```

## Conclusion

We’ve just shown you how to **create PDF document**, **add blank page**, **draw rectangle PDF**, **add rectangle PDF**, and finally **save PDF file** using Aspose.PDF for .NET. The steps are deliberately minimal so you can copy‑paste, run, and see results instantly.

From here you might explore adding text, images, or even tables to the same page—each follows the same pattern of “create → add → draw → save.” Experiment with different colors, line widths, or page orientations to make the PDF truly yours.

If you run into any hiccups, double‑check that the Aspose.PDF NuGet package matches your target framework, and ensure the output folder exists before calling `Save`. Happy PDF‑building!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}