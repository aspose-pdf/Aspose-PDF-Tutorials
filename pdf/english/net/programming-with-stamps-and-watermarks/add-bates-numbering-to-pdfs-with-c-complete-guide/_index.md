---
category: general
date: 2026-04-10
description: Add Bates numbering to PDFs with C# in minutes. Learn how to add custom
  page numbers, how to number PDF files, and apply Bates numbering efficiently.
draft: false
keywords:
- add bates numbering
- add custom page numbers
- how to number pdf
- how to add bates
- apply bates numbering
language: en
og_description: Add Bates numbering to PDFs with C# in minutes. This guide shows how
  to add custom page numbers, how to number PDF files, and apply Bates numbering step‑by‑step.
og_title: Add Bates Numbering to PDFs with C# – Complete Guide
tags:
- PDF
- C#
- Bates numbering
title: Add Bates Numbering to PDFs with C# – Complete Guide
url: /net/programming-with-stamps-and-watermarks/add-bates-numbering-to-pdfs-with-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add Bates Numbering to PDFs with C# – Complete Guide

Ever needed to **add bates numbering** to a PDF but weren’t sure where to start? You’re not alone—legal teams, auditors, and anyone handling large document sets hit this roadblock regularly. The good news? With a few lines of C# you can automatically stamp each page with a custom identifier, and you’ll also learn **how to add custom page numbers** along the way.

In this tutorial we’ll walk through everything you need: the required NuGet package, configuring the numbering artifact, applying the numbers, and verifying the result. By the end you’ll know **how to number PDF** files programmatically, and you’ll be ready to tweak the prefix, suffix, font size, or even target specific pages.

## Prerequisites

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- Visual Studio 2022 (or any IDE you prefer)
- The **Aspose.PDF for .NET** library (free trial works for learning)
- A sample PDF named `source.pdf` placed in a folder you control

If you’ve got those boxes checked, let’s dive in.

## Step 1: Install and Reference Aspose.PDF

First, add the Aspose.PDF package to your project:

```bash
dotnet add package Aspose.PDF
```

Or use the NuGet Package Manager UI. Once installed, include the namespace at the top of your file:

```csharp
using Aspose.Pdf;
```

> **Pro tip:** Keep your packages up‑to‑date; the latest version (as of April 2026) adds several performance improvements for large documents.

## Step 2: Open the Source PDF Document

Opening the file is straightforward. We’ll use a `using` block so the file handle is released automatically.

```csharp
// Step 2: Open the source PDF document
using (var sourceDocument = new Document("YOUR_DIRECTORY/source.pdf"))
{
    // The rest of the workflow lives inside this block.
}
```

The `Document` class represents the entire PDF, giving us access to pages, annotations, and, of course, Bates numbering.

## Step 3: Define Bates Numbering Artifact

Now comes the heart of the matter—configuring the **Bates numbering** artifact. You can control the start number, prefix, suffix, font size, margin, and more.

```csharp
// Step 3: Define Bates numbering artifact
var batesArtifact = new BatesNArtifact
{
    StartNumber = 1,                 // First number in the sequence
    Prefix = "ABC-",                 // Text before the number
    Suffix = "-2024",                // Text after the number
    BottomMargin = 10,               // Distance from the bottom edge (points)
    TextState = { FontSize = 12, ForegroundColor = Color.Gray }
};
```

### Why These Settings Matter

- **StartNumber** lets you continue a sequence from a previous batch.
- **Prefix/Suffix** are handy for case identifiers or year stamps.
- **FontSize** and **BottomMargin** affect readability; a too‑small font can be missed in print.

If you need to **add custom page numbers** that aren’t sequential, you can create multiple `BatesNArtifact` instances with different `StartNumber` values and add them as needed.

## Step 4: Apply the Bates Numbering to the Pages

With the artifact prepared, the library does the heavy lifting.

```csharp
// Step 4: Apply the Bates numbering to all pages
sourceDocument.Pages.AddBatesNumbering(batesArtifact);
```

This ensures the numbers appear exactly where you expect, whether you view the PDF on screen or print it out.

## Step 5: Save the Modified Document

Finally, persist the changes to a new file so your original stays untouched.

```csharp
// Step 5: Save the modified document with Bates numbers
sourceDocument.Save("YOUR_DIRECTORY/bates.pdf");
```

You now have `bates.pdf` containing the stamped pages. Open it in any PDF viewer and you’ll see something like:

```
ABC-1-2024   (on page 1, bottom‑right)
ABC-2-2024   (on page 2, bottom‑right)
ABC-3-2024   (on page 3, bottom‑right)
```

### Verifying the Result

A quick sanity check is to programmatically read back the first page’s text using a `TextAbsorber`:

```csharp
using Aspose.Pdf.Text;

using (var doc = new Document("YOUR_DIRECTORY/bates.pdf"))
{
    var absorber = new TextAbsorber();
    doc.Pages[1].Accept(absorber);
    string extracted = absorber.Text;
    Console.WriteLine(extracted.Contains("ABC-1-2024") ? "Bates number applied!" : "Oops, something went wrong.");
}
```

If the console prints *Bates number applied!*, you’re golden.

## Edge Cases & Common Variations

| Situation | What to Change | Reason |
|-----------|----------------|--------|
| **Different margin per side** | Set `batesArtifact.BottomMargin`, `LeftMargin`, `RightMargin`, `TopMargin` individually | Gives you fine‑grained control over placement. |
| **Large documents (> 500 pages)** | Increase `batesArtifact.StartNumber` and consider a smaller `FontSize` (e.g., `10`) | Keeps the stamp readable without crowding the page. |
| **Need a different font** | Set `batesArtifact.TextState.Font = FontRepository.FindFont("Arial")` | Some legal firms require a specific typeface. |

> **Watch out:** If you add the artifact and later call `doc.Pages.DeleteBatesNumbering()`, all Bates numbering artifacts are removed from every page.

## Full Working Example

Below is the complete, ready‑to‑run program. Paste it into a console app, adjust the paths, and hit **F5**.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Adjust these paths to match your environment
        string sourcePath = @"YOUR_DIRECTORY\source.pdf";
        string outputPath = @"YOUR_DIRECTORY\bates.pdf";

        // Open the source PDF
        using (var sourceDocument = new Document(sourcePath))
        {
            // Configure Bates numbering artifact
            var batesArtifact = new BatesNArtifact
            {
                StartNumber = 1,
                Prefix = "ABC-",
                Suffix = "-2024",
                BottomMargin = 10,
                TextState = { FontSize = 12, ForegroundColor = Color.Gray }
            };

            // Apply the numbering to all pages
            sourceDocument.Pages.AddBatesNumbering(batesArtifact);

            // Save the new PDF
            sourceDocument.Save(outputPath);
        }

        // Verify the first page contains the expected stamp
        using (var doc = new Document(outputPath))
        {
            var absorber = new TextAbsorber();
            doc.Pages[1].Accept(absorber);
            string extracted = absorber.Text;
            bool success = extracted.Contains("ABC-1-2024");
            Console.WriteLine(success
                ? "Bates numbering added successfully!"
                : "Numbering failed – check your options.");
        }
    }
}
```

Running this code will generate `bates.pdf` with the three stamped pages shown earlier. Open the file, and you’ll see the numbers bottom‑right, 10 points from the edge, in 12‑point gray font.

## Visual Preview

![add bates numbering preview](/images/bates-numbering-sample.png)

*The screenshot above illustrates how the **add bates numbering** output looks after the script runs.*

## Conclusion

We’ve just covered how to **add bates numbering** to a PDF using C#. By configuring a `BatesNArtifact`, applying it with `AddBatesNumbering`, and saving the document, you now have a repeatable solution that can also **add custom page numbers**, **how to number pdf** files, and **apply bates numbering** across any project. 

Next steps? Try combining this with a batch processor that walks through a folder of PDFs, or experiment with different prefixes for each case type. You might also explore merging multiple PDFs after numbering them—useful for building comprehensive case bundles.

Got questions about edge cases, or want to see how to embed the numbers in the footer instead of the header? Drop a comment, and happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}