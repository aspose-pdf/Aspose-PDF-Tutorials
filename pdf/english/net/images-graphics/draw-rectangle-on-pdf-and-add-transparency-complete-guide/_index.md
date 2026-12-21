---
category: general
date: 2026-12-20
description: Use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency. Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: en
lastmod: 2026-12-20
og_description: Use Aspose.Pdf for .NET to draw a rectangle on PDF with 50 % opacity. This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: Learn how to use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency. Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  headline: Learn how to use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency – complete guide
  type: TechArticle
- description: Use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency. Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  name: Learn how to use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency – complete guide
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
title: Learn how to use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency – complete guide
url: /net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Learn how to use Aspose.Pdf for .NET to draw a rectangle on PDF and add transparency – complete guide

If you need to **draw rectangle on pdf** while **add transparency to pdf**, this guide provides a ready‑to‑run solution. You’ll learn how to load an existing PDF, create an `ExtGState` object that defines opacity, and render a yellow rectangle with 50 % fill transparency using Aspose.Pdf for .NET.

The tutorial covers everything you need: required NuGet packages, each line of code, why the graphics state matters, and how to avoid common pitfalls such as missing resource entries or invalid opacity values. By the end you’ll have a self‑contained example you can drop into any C# project.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later (the code also works with .NET Framework 4.7+).  
* Visual Studio 2022 or any IDE that supports C#.  
* An Aspose.Pdf for .NET license (the free evaluation works for testing).  
* A PDF file named `input.pdf` placed in a folder you can reference from your code.

No additional third‑party libraries are required.

## Draw rectangle on pdf – load the document

The first step is to open the source PDF. Using a `using` statement guarantees that the document is disposed correctly, preventing file locks.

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

*Why this matters*: `Document` represents the whole PDF file in memory. Opening it with a `using` block ensures the file handle is released as soon as we finish saving the changes.

## Add transparency to pdf – create an ExtGState entry

PDF graphics use an **ExtGState** dictionary to store graphics‑state parameters such as opacity. Aspose.Pdf exposes this through the `ExtGState` class, which you add to the page’s resources.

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

*Why this matters*: The `FillOpacity` property controls how transparent the interior of a shape becomes. Setting it to 0.5 makes the rectangle’s fill 50 % transparent, which is the core of **add transparency to pdf**.

### Practical tip

If you need the same opacity on multiple objects, reuse the same `GS0` entry instead of creating a new `ExtGState`. This reduces file size and keeps the resource dictionary tidy.

## Create the rectangle graphic

Now we can draw the shape. We associate the rectangle with the graphics state we just defined by setting its `GraphicsState` property.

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

*Why this matters*: By setting `GraphicsState = "GS0"` we tell the PDF renderer to use the opacity values defined earlier. The rectangle appears yellow, but the fill respects the 50 % transparency.

### Edge case

If the rectangle appears fully opaque, verify that the `ExtGState` entry was correctly added to `page.Resources.ExtGState`. Some PDFs contain multiple resource dictionaries (e.g., for XObjects); make sure you edit the dictionary belonging to the target page.

## Save the modified PDF

Finally, write the updated document back to disk.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

After running the program, open `output.pdf`. You should see a yellow rectangle whose interior is semi‑transparent, allowing any underlying content to show through.

## Complete, runnable example

Putting everything together, here is a single file you can compile and run.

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

**Expected output**

Running the program creates `output.pdf`. Open it in any PDF viewer and you’ll see a yellow rectangle whose interior is 50 % transparent, revealing any text or images underneath.

## Conclusion

You now know how to **draw rectangle on pdf** and **add transparency to pdf** using Aspose.Pdf for .NET. The key steps are:

1. Load the document.  
2. Add an `ExtGState` with the desired opacity.  
3. Create a `Rectangle` shape, assign the graphics state, and add it to the page.  
4. Save the document.

From here you can experiment with different colors, opacity levels, or other shapes (ellipses, polygons). You might also explore combining multiple graphics states for complex layering effects. Happy coding!

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step‑by‑step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}