---
category: general
date: 2026-06-30
description: Add Bates numbering to PDF using Aspose.PDF in C#. Learn how to number
  PDF pages, set a custom prefix, and create a reliable Bates numbering document.
draft: false
keywords:
- add bates numbering
- how to add bates
- number pdf pages
- how to number pdf
- bates numbering document
language: en
og_description: Add Bates numbering to PDF with Aspose.PDF. This guide shows how to
  number PDF pages and create a Bates numbering document in C#.
og_title: Add Bates Numbering to PDF – Aspose.PDF Guide
schemas:
- author: Aspose
  dateModified: '2026-06-30'
  description: Add Bates numbering to PDF using Aspose.PDF in C#. Learn how to number
    PDF pages, set a custom prefix, and create a reliable Bates numbering document.
  headline: Add Bates Numbering to PDF with Aspose.PDF – Complete Guide
  type: TechArticle
- description: Add Bates numbering to PDF using Aspose.PDF in C#. Learn how to number
    PDF pages, set a custom prefix, and create a reliable Bates numbering document.
  name: Add Bates Numbering to PDF with Aspose.PDF – Complete Guide
  steps:
  - name: Customizing Appearance (Optional)
    text: 'If you need a different font, size, or placement, you can tweak the `BatesNArtifact`
      properties:'
  - name: Expected Output
    text: Open `bates_numbered.pdf` in any PDF viewer. You’ll see a label like **CASE‑1000**
      on the first page, **CASE‑1001** on the second, and so on.
  - name: 1. What if the PDF is huge (hundreds of MB)?
    text: 'Aspose.PDF streams pages to disk by default, so memory consumption stays
      low. However, you can explicitly enable resource compression:'
  - name: 2. Need a different numbering format (e.g., suffix instead of prefix)?
    text: 'Set the `Suffix` property:'
  - name: 3. How to restart numbering for a new section?
    text: Call `bates.StartNumber = 1;` before processing the next batch, or create
      a second `BatesNArtifact` instance.
  - name: 4. The PDF already contains watermarks—will the numbers overlap?
    text: 'You can also set an explicit `Position` point to place the numbers exactly where you need them:'
  - name: 5. Does this work with encrypted PDFs?
    text: 'If the source PDF is password‑protected, open it like this:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- PDF processing
- Bates numbering
title: Add Bates Numbering to PDF with Aspose.PDF – Complete Guide
url: /net/programming-with-pdf-pages/add-bates-numbering-to-pdf-with-aspose-pdf-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add Bates Numbering to PDF with Aspose.PDF – Complete Guide

Ever needed to **add bates numbering** to a PDF but weren’t sure where to start? You’re not the only one—legal teams, auditors, and even developers often ask *how to add bates* for tracking large document sets. In this tutorial we’ll walk through a complete, ready‑to‑run solution that numbers PDF pages, applies a custom prefix, and saves a fresh **bates numbering document**. No fluff, just the code you can copy‑paste today.

We’ll cover everything from setting up Aspose.PDF, choosing a start number, handling edge cases like huge files, and even tweaking the format if you need something beyond the default. By the end you’ll be able to **number pdf pages** automatically, and you’ll understand why this approach is both robust and easy to maintain.

## Prerequisites

Before we dive in, make sure you have:

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- An Aspose.PDF for .NET license (the free evaluation works for testing)
- A PDF file you want to process (named `source.pdf` in the example)
- Visual Studio 2022 or any C# editor you prefer

That’s it—no extra NuGet packages beyond Aspose.PDF.

## Step 1: Install Aspose.PDF for .NET

Open your terminal or Package Manager Console and run:

```bash
dotnet add package Aspose.PDF
```

or, inside Visual Studio:

```
Tools → NuGet Package Manager → Manage NuGet Packages for Solution…
Search “Aspose.PDF” and click Install.
```

## Step 2: Create a Simple Console App Skeleton

Let’s scaffold a minimal console app so you can run the code instantly:

```csharp
using System;
using Aspose.Pdf;

namespace BatesNumberingDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // We'll fill this in the next steps.
        }
    }
}
```

Save the file as `Program.cs`. This skeleton gives us a clean place to drop the **bates numbering** logic.

## Step 3: Open the Source PDF Document

The first real operation is opening the PDF you want to stamp. We’ll use a `using` block so the file handle is released automatically:

```csharp
// Step 3: Open the source PDF document
using (var doc = new Document("YOUR_DIRECTORY/source.pdf"))
{
    // Subsequent steps go here.
}
```

> **Why a `using` block?** It guarantees the underlying file stream is closed, preventing file‑locking issues when you later try to overwrite the same file.

## Step 4: Set Up the Bates Numbering Artifact

Aspose.PDF uses the `BatesNArtifact` class to define Bates numbering. It lets you specify the start number, prefix, suffix, font, color, and exact position.

```csharp
// Step 4: Configure Bates numbering artifact
var bates = new BatesNArtifact
{
    // Choose the starting number
    StartNumber = 1000,

    // Add an optional prefix (e.g., CASE-)
    Prefix = "CASE-",

    // Optional customizations:
    // Font size and color are set via TextState
    TextState = { FontSize = 10, ForegroundColor = Color.Black },

    // Position can be set directly; here we place it 20 points from the left
    // and 30 points from the bottom of each page
    Position = new Point(20, 30)
};
```

### Customizing Appearance (Optional)

If you need a different font, size, or placement, adjust the `TextState` and `Position` properties as shown above. You can also set a suffix:

```csharp
bates.Suffix = "-2026";
```

## Step 5: Apply the Bates Numbering to the Document

Now we actually stamp the numbers onto each page using the extension method on the page collection:

```csharp
// Step 5: Apply the Bates numbering to the document
doc.Pages.AddBatesNumbering(bates);
```

## Step 6: (Optional) Enable Resource Compression

For very large PDFs you can compress images and other resources to reduce file size:

```csharp
// Optional: compress images and other resources
var opt = new Aspose.Pdf.Optimization.OptimizationOptions();
opt.ImageCompressionOptions.CompressImages = true;
opt.ImageCompressionOptions.ImageQuality = 75;
doc.OptimizeResources(opt);
```

## Step 7: Save the Newly Numbered PDF

Finally, write the result to disk. You can overwrite the original file or create a fresh one—here we’ll keep both for safety:

```csharp
// Step 7: Save the newly numbered PDF
doc.Save("YOUR_DIRECTORY/bates_numbered.pdf");
Console.WriteLine("Bates numbering applied successfully!");
```

Running the program should produce a file named `bates_numbered.pdf` with each page clearly labeled.

### Expected Output

Open `bates_numbered.pdf` in any PDF viewer. You’ll see a label like **CASE‑1000** on the first page, **CASE‑1001** on the second, and so on.

## Full Working Example

Putting all the pieces together, here’s the complete code you can copy‑paste:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;
using Aspose.Pdf.Optimization;

namespace BatesNumberingDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Adjust these paths to match your environment
            const string sourcePath = "YOUR_DIRECTORY/source.pdf";
            const string outputPath = "YOUR_DIRECTORY/bates_numbered.pdf";

            // Open the source PDF
            using (var doc = new Document(sourcePath))
            {
                // Configure Bates numbering artifact
                var bates = new BatesNArtifact
                {
                    StartNumber = 1000,
                    Prefix = "CASE-",
                    // Optional customizations:
                    TextState = { FontSize = 10, ForegroundColor = Color.Black },
                    Position = new Point(20, 30) // 20 pts from left, 30 pts from bottom
                };

                // Apply numbering to all pages
                doc.Pages.AddBatesNumbering(bates);

                // Optional: compress images and other resources
                var opt = new OptimizationOptions();
                opt.ImageCompressionOptions.CompressImages = true;
                opt.ImageCompressionOptions.ImageQuality = 75;
                doc.OptimizeResources(opt);

                // Save the result
                doc.Save(outputPath);
                Console.WriteLine($"Bates numbering added. Saved to: {outputPath}");
            }
        }
    }
}
```

Run `dotnet run` from the project folder, and you’ll see the console message confirming success.

## Edge Cases & Common Questions

### 1. What if the PDF is huge (hundreds of MB)?

The optional compression shown above can further reduce the output file size.

### 2. Need a different numbering format (e.g., suffix instead of prefix)?

Set the `Suffix` property:

```csharp
bates.Suffix = "-2026";
```

You can combine both:

```csharp
bates.Prefix = "CASE-";
bates.Suffix = "-2026";
```

Result: `CASE-1000-2026`.

### 3. How to restart numbering for a new section?

Create a new `BatesNArtifact` instance with a different `StartNumber`, or modify the existing one before processing the next batch:

```csharp
bates.StartNumber = 1;
```

### 4. The PDF already contains watermarks—will the numbers overlap?

Adjust the `Position` point to place the numbers exactly where you need them, for example:

```csharp
bates.Position = new Point(500, 20); // Top‑right corner
```

### 5. Does this work with encrypted PDFs?

If the source PDF is password‑protected, open it like this:

```csharp
var doc = new Document(sourcePath, "yourPassword");
```

The rest of the workflow remains unchanged.

## Tips for Production‑Ready Implementations

- **License early**: Insert `Aspose.Pdf.License license = new Aspose.Pdf.License(); license.SetLicense("Aspose.Pdf.lic");` at the start of `Main` to avoid the evaluation watermark.
- **Parallel processing**: For batch operations on many files, wrap the per‑file logic in a `Parallel.ForEach` loop—just be mindful of I/O limits.
- **Logging**: Use `Serilog` or another logging framework to capture any exceptions when processing large batches.

## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Add Page Number Stamps in PDFs Using Aspose.PDF for .NET | Watermarks & Backgrounds](/pdf/english/net/watermarks-backgrounds/add-page-number-stamp-using-aspose-pdf-dotnet/)
- [How to Add and Customize Page Numbers in PDFs Using Aspose.PDF for .NET | Document Manipulation Guide](/pdf/english/net/document-manipulation/add-customize-page-numbers-aspose-pdf-dot-net/)
- [How to Add a Text Stamp to PDF Using Aspose.PDF .NET: Comprehensive Guide](/pdf/english/net/watermarks-backgrounds/add-text-stamp-pdf-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}