---
category: general
date: 2026-01-02
description: Add page numbers pdf quickly using Aspose.Pdf in C#. Learn to add bates
  numbering, footer text, custom watermark, and loop through pdf pages in a single
  script.
draft: false
keywords:
- add page numbers pdf
- add bates numbering
- add footer text
- add custom watermark
- loop through pdf pages
language: en
og_description: Add page numbers pdf instantly with Aspose.Pdf. This guide also covers
  adding bates numbering, footer text, custom watermark, and looping through pdf pages.
og_title: Add page numbers pdf with C# – Complete Programming Tutorial
tags:
- C#
- Aspose.Pdf
- PDF manipulation
title: Add page numbers pdf with C# – Full Step‑by‑Step Guide
url: /net/programming-with-pdf-pages/add-page-numbers-pdf-with-c-full-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add page numbers pdf with C# – Complete Programming Tutorial

Ever needed to **add page numbers pdf** files but weren’t sure where to start? You’re not the only one—developers constantly ask how to stamp numbers, footers, or even a Bates‑style identifier on every page of a PDF.  

In this tutorial you’ll see a ready‑to‑run C# example that **loops through pdf pages**, stamps a page‑number footer, and (if you wish) adds a custom watermark. We’ll also show you how to switch the stamp to a Bates number, which is just a fancy way of saying “add bates numbering” for legal or forensic documents. By the end, you’ll have a single, reusable method that handles all of these tasks without breaking a sweat.

## Add page numbers pdf – Overview

Before we dive into code, let’s clarify what “add page numbers pdf” really means in the Aspose.Pdf world. The library provides several ways to add text, including `TextStamp`, `TextFragment`, and other text objects. A stamp can contain any text you assign, so you can include extra footer text such as “Confidential” together with the page number by using a formatted string or adding a second stamp.

> **Why use a stamp instead of editing the PDF content stream?**  
> They can be configured via properties, making it straightforward to adjust their appearance.

## Loop through PDF pages to apply stamps

The first practical step is to open the source PDF and iterate over its pages. This is the classic **loop through pdf pages** pattern that most Aspose examples use.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Text;

// Paths – change these to match your environment
string sourcePdfPath = @"C:\Docs\input.pdf";
string outputPdfPath = @"C:\Docs\PageNumbered.pdf";

using (var pdfDocument = new Document(sourcePdfPath))
{
    // The loop – every Page object lives in pdfDocument.Pages
    foreach (Page page in pdfDocument.Pages)
    {
        // We'll attach a stamp later (see next section)
    }

    // Save the modified document
    pdfDocument.Save(outputPdfPath);
}
```

> **Pro tip:** If your PDF is huge (hundreds of pages), consider processing it in batches to keep memory usage low.

## Add bates numbering and footer text

Now that we can walk through each page, let’s create a **reusable TextStamp** that carries both the page number and optional footer text.

```csharp
// Create a stamp that will be reused for every page
var batesStamp = new TextStamp("Bates-{page} – Confidential")
{
    // Position the stamp 20 points from the left and bottom edges
    XIndent = 20,
    YIndent = 20,
    // Align left‑bottom so it behaves like a traditional footer
    HorizontalAlignment = HorizontalAlignment.Left,
    VerticalAlignment   = VerticalAlignment.Bottom,
    // Font styling – Times New Roman, 10pt, gray
    TextState = {
        Font = FontRepository.FindFont("Times New Roman"),
        FontSize = 10,
        ForegroundColor = Color.Gray
    }
};

// Attach the stamp to every page
foreach (Page page in pdfDocument.Pages)
    page.AddStamp(batesStamp);
```

### Why this works

* **`Confidential`** – This is the **add footer text** part. You can replace it with any string, even data pulled from a database.

If you only need plain numbers, drop the “Bates‑” prefix and the extra text:

```csharp
var simpleStamp = new TextStamp("{page}")
{
    XIndent = 20,
    YIndent = 20,
    HorizontalAlignment = HorizontalAlignment.Center,
    VerticalAlignment   = VerticalAlignment.Bottom,
    TextState = {
        Font = FontRepository.FindFont("Helvetica"),
        FontSize = 12,
        ForegroundColor = Color.Black
    }
};
```

## Add a custom watermark (optional)

Sometimes you want more than a footer—you need a semi‑transparent logo or a “DRAFT” overlay across the whole page. That’s where **add custom watermark** comes in. The same `TextStamp` class can be repurposed, just change its alignment and opacity.

```csharp
var watermark = new TextStamp("DRAFT")
{
    // Center it both horizontally and vertically
    HorizontalAlignment = HorizontalAlignment.Center,
    VerticalAlignment   = VerticalAlignment.Center,
    // Make it big and light
    TextState = {
        Font = FontRepository.FindFont("Helvetica"),
        FontSize = 72,
        ForegroundColor = Color.Red
    },
    Opacity = 0.5 // 50% transparent
};

// Apply the watermark on top of the page‑number stamp
foreach (Page page in pdfDocument.Pages)
{
    page.AddStamp(watermark);   // watermark on top
    page.AddStamp(batesStamp);  // then the footer
}
```


## Save the PDF and verify results

After stamping, the final step is to write the changes back to disk. The `Save` call we placed earlier does the heavy lifting, but let’s add a quick verification snippet that opens the new file and prints how many pages were processed.

```csharp
pdfDocument.Save(outputPdfPath);

// Quick verification
using (var resultDoc = new Document(outputPdfPath))
{
    Console.WriteLine($"✅ Successfully added page numbers to {resultDoc.Pages.Count} pages.");
}
```

When you run the full program, you should see a PDF where every page ends with something like **“Bates‑3 – Confidential”** (or just “3” if you used the simple stamp) and, if you enabled the watermark, a faint “DRAFT” across the middle.

### Expected output

| Page | Footer (example) |
|------|------------------|
| 1    | Bates‑1 – Confidential |
| 2    | Bates‑2 – Confidential |
| …    | … |
| N    | Bates‑N – Confidential |

If you opened the file in a viewer, the numbers will sit 20 pts from the left and bottom margins, matching typical legal‑document conventions.

## Full working example (copy‑paste ready)

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Text;

string sourcePdfPath = @"C:\Docs\input.pdf";
string outputPdfPath = @"C:\Docs\PageNumbered.pdf";

using (var pdfDocument = new Document(sourcePdfPath))
{
    // ---------- Create the page‑number/footer stamp ----------
    var batesStamp = new TextStamp("Bates-{page} – Confidential")
    {
        XIndent = 20,
        YIndent = 20,
        HorizontalAlignment = HorizontalAlignment.Left,
        VerticalAlignment   = VerticalAlignment.Bottom,
        TextState = {
            Font = FontRepository.FindFont("Times New Roman"),
            FontSize = 10,
            ForegroundColor = Color.Gray
        }
    };

    // ---------- Optional watermark ----------
    var watermark = new TextStamp("DRAFT")
    {
        HorizontalAlignment = HorizontalAlignment.Center,
        VerticalAlignment   = VerticalAlignment.Center,
        TextState = {
            Font = FontRepository.FindFont("Helvetica"),
            FontSize = 72,
            ForegroundColor = Color.Red
        },
        Opacity = 0.5 // 50% transparent
    };

    // ---------- Apply stamps to every page ----------
    foreach (Page page in pdfDocument.Pages)
    {
        page.AddStamp(watermark);   // comment out if you don't need a watermark
        page.AddStamp(batesStamp);
    }

    // ---------- Save and verify ----------
    pdfDocument.Save(outputPdfPath);
    Console.WriteLine($"✅ Added page numbers and watermark to {pdfDocument.Pages.Count} pages.");
}
```

Save this as `AddPageNumbers.cs`, restore the Aspose.Pdf NuGet package (`Install-Package Aspose.PDF`), and run it. You’ll get a **add page numbers pdf** file that also demonstrates **add bates numbering**, **add footer text**, **add custom watermark**, and the classic **loop through pdf pages** pattern—all in one tidy script.

![add page numbers pdf example](https://example.com/images/add-page-numbers-pdf.png "Screenshot showing numbered PDF pages with footer and watermark")

## Conclusion

We’ve covered everything you need to **add page numbers pdf** files using Aspose.Pdf in C#. From looping through each page, to stamping Bates numbers, appending custom footer text, and even layering a semi‑transparent watermark, the code is compact enough to drop into any existing project.  

Next, you might want to explore more advanced scenarios—like pulling the footer text from a database, applying different fonts per section, or generating a separate index PDF that lists all Bates numbers. All of those extensions build on the same core ideas we’ve shown here, so you’re well‑positioned to expand the solution as your requirements grow.  

Give it a try, tweak the styling, and let me know in the comments how it worked for you. Happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}