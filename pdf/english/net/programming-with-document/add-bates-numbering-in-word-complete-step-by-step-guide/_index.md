---
category: general
date: 2026-06-21
description: Add Bates numbering to a PDF quickly using Aspose.PDF. Learn how to add Bates, apply Bates numbering for legal docs, and automate numbering with C#.
draft: false
keywords:
- add bates numbering
- how to add bates
- bates numbering in pdf
- bates numbering for legal
- apply bates numbering
language: en
og_description: Add Bates numbering to a PDF using C#. This guide shows how to add Bates, apply Bates numbering for legal documents, and automate the process.
og_title: Add Bates Numbering to PDF – Full Programming Walkthrough
schemas:
- author: Aspose
  dateModified: '2026-06-21'
  description: Add Bates numbering to a PDF quickly. Learn how to add Bates, apply Bates numbering for legal docs, and automate numbering with C#.
  headline: Add Bates Numbering to PDF – Complete Step‑by‑Step Guide
  type: TechArticle
- description: Add Bates numbering to a PDF quickly. Learn how to add Bates, apply Bates numbering for legal docs, and automate numbering with C#.
  name: Add Bates Numbering to PDF – Complete Step‑by‑Step Guide
  steps:
  - name: Expected Output
    text: '| Page | Bates Number | |------|--------------| | 1 | ABC-1000 | | 2 |
      ABC-1001 | | … | … | | N | ABC‑(1000 + N‑1) |'
  - name: What if the document already contains page numbers?
    text: The `AddBatesNumbering` method will **not** overwrite existing page number fields; it simply adds a new artifact. If you want to replace the existing numbers, remove them first or set the artifact position to the same location as the current page numbers.
  - name: Can I skip pages (e.g., exclude a cover page)?
    text: The PDF API adds Bates numbering to all pages in the document. To exclude specific pages, you can add numbering to a subset of pages manually or remove the artifact after adding it.
  - name: How do I change the numbering format (Roman numerals, letters)?
    text: The `BatesNArtifact` class does not provide a built‑in number‑format property. If a different format is required, generate the desired string yourself and assign it to the `Prefix`/`Suffix` or use a custom artifact.
  - name: What about performance on huge files?
    text: Loading a large PDF can consume a lot of RAM. To mitigate, process the document in chunks using the `DocumentSplitter` utility, apply Bates numbering to each chunk, then merge the parts back together. This pattern keeps memory usage under control while still letting you **apply Bates numbering** efficiently.
  type: HowTo
tags:
- document‑automation
- csharp
- legal‑tech
title: Add Bates Numbering to PDF – Complete Step‑by‑Step Guide
url: /net/programming-with-document/add-bates-numbering-in-pdf-complete-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add Bates Numbering to PDF – Complete Step‑by‑Step Guide

Ever wondered how to add Bates numbering to a PDF file without manually typing each number? You’re not alone. Many lawyers, paralegals, and e‑discovery specialists need a reliable way to **add Bates numbering** to hundreds of pages, and doing it by hand is a nightmare.

In this tutorial we’ll walk through a clean C# solution that **applies Bates numbering** to a `.pdf` file, explains why each line matters, and shows you how to tweak the code for legal‑specific needs. By the end you’ll be able to generate a perfectly numbered document in seconds—no extra plugins required.

## What you’ll learn

- The exact code required to **add Bates numbering** to a PDF document.
- How the `BatesNArtifact` class works and why you might adjust the prefix or start value.
- Tips for using this approach on large case files, including memory‑wise considerations.
- A quick rundown of prerequisites so you can copy‑paste the solution and run it today.

**Prerequisites**  
- A .NET development environment (Visual Studio or the `dotnet` CLI).  
- A reference to the Aspose.PDF for .NET library.  
- Basic familiarity with C# and Visual Studio (or your favourite IDE).

If you’re comfortable with those, let’s dive in.

## Step 1: set up the project and import the library

First, create a new console app (or integrate into an existing service). Then add the Aspose.PDF NuGet package:

```bash
dotnet add package Aspose.PDF
```


```csharp
using Aspose.Pdf;
using Aspose.Pdf.Text;
using Aspose.Pdf.Drawing;
```

These `using` statements bring the `Document`, `BatesNArtifact`, and related classes into scope, which are essential for the **apply Bates numbering** step later on.

## Step 2: load the source document

You’ll need a PDF file to work on. The code below loads `input.pdf` from a folder you specify. Replace `"YOUR_DIRECTORY"` with the actual path on your machine.

```csharp
// Step 1: Load the source document
var document = new Document("YOUR_DIRECTORY/input.pdf");
```

Why load the file first? If the file is massive (think thousands of pages), consider using a `FileStream` with `FileAccess.ReadWrite` and the `Document(Stream, bool)` constructor to stream the content.

## Step 3: configure Bates numbering options

This is where the magic happens. You tell the library what prefix to use (`"ABC-"` in the example) and where to start counting (`1000`). Both values are fully customizable.

```csharp
// Step 2: Define Bates numbering artifact
var batesArtifact = new BatesNArtifact
{
    Prefix = "ABC-",
    StartNumber = 1000,
    NumberOfDigits = 4,               // ensures numbers like 1000, 1001, …
    Position = new Point(500, 20),    // X‑Y coordinates (points) on the page
    ArtifactHorizontalAlignment = HorizontalAlignment.Right,
    ArtifactVerticalAlignment = VerticalAlignment.Bottom,
    TextState = {
        Font = FontRepository.FindFont("Times New Roman"),
        FontSize = 9,
        ForegroundColor = Color.Gray
    }
};
```

**Why a prefix?** In legal practice, prefixes often identify the case or the producing party (`"ABC-"` could stand for *Acme Bank Corp.*). Starting at `1000` is common because many firms reserve the first 999 numbers for internal drafts.

If you’re dealing with **Bates numbering for legal** documents, you might also want to adjust the `Position`, `ArtifactHorizontalAlignment`, or `ArtifactVerticalAlignment` to match court rules. The library supports these tweaks out of the box.

## Step 4: Apply Bates numbering to the entire document

Now we actually inject the numbers.

```csharp
// Step 3: Apply Bates numbering to all pages
document.Pages.AddBatesNumbering(batesArtifact);
```

Behind the scenes, Aspose.PDF creates a hidden artifact on each page that renders as `ABC-1000`, `ABC-1001`, and so on.

## Step 5: save the modified document

Finally, write the output to a new file. Keeping the original untouched is a best practice, especially when dealing with evidence that must remain pristine.

```csharp
// Step 4: Save the modified document
document.Save("YOUR_DIRECTORY/output.pdf");
```

You now have `output.pdf` with sequential Bates numbers appended to every page. Open it in any PDF viewer, and you’ll see the numbers exactly where you specified (bottom‑right by default).

### Expected Output

| Page | Bates Number |
|------|--------------|
| 1    | ABC-1000     |
| 2    | ABC-1001     |
| …    | …            |
| N    | ABC‑(1000 + N‑1) |

If you inspect the PDF with a tool like **PdfInspector**, you’ll see a `BatesNArtifact` entry on each page.

## Edge cases & common questions

### What if the document already contains page numbers?

If you want to replace the existing numbers, remove them first with `document.Pages.DeleteBatesNumbering()` and then add a new artifact with the desired settings.

### Can I skip pages (e.g., exclude a cover page)?

The PDF API adds Bates numbering to all pages in the document.

### How do I change the numbering format (Roman numerals, letters)?

The `BatesNArtifact` class does not provide a built‑in number‑format property. If a different format is required, generate the desired string yourself and assign it to the `Prefix`/`Suffix` or create a custom artifact that writes the formatted value.

### What about performance on huge files?

To mitigate, process the document in chunks using the `DocumentSplitter` utility, apply Bates numbering to each chunk, then merge the parts back together.

## Full working example

Putting everything together, here’s a ready‑to‑run console program:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;
using Aspose.Pdf.Drawing;

namespace BatesNumberingDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Load the source PDF
            var inputPath = @"C:\Docs\input.pdf";
            var document = new Document(inputPath);

            // 2️⃣ Define Bates numbering artifact
            var batesArtifact = new BatesNArtifact
            {
                Prefix = "ABC-",
                StartNumber = 1000,
                NumberOfDigits = 4,
                Position = new Point(500, 20),
                ArtifactHorizontalAlignment = HorizontalAlignment.Right,
                ArtifactVerticalAlignment = VerticalAlignment.Bottom,
                TextState = {
                    Font = FontRepository.FindFont("Times New Roman"),
                    FontSize = 9,
                    ForegroundColor = Color.Gray
                }
            };

            // 3️⃣ Apply Bates numbering across all pages
            document.Pages.AddBatesNumbering(batesArtifact);

            // 4️⃣ Save the result
            var outputPath = @"C:\Docs\output.pdf";
            document.Save(outputPath);

            Console.WriteLine($"✅ Bates numbering applied! Saved to {outputPath}");
        }
    }
}
```

Run the program, open `output.pdf`, and you’ll see a clean series of numbers ready for filing, discovery, or court submission.

## Conclusion

You now know exactly **how to add Bates** to a PDF document using C#. The steps—load, configure, apply, and save—are straightforward, yet flexible enough to satisfy **Bates numbering for legal** workflows, custom prefixes, and even large‑scale batch processing. 

If you’re ready to take this further, consider:

- Integrating the code into a web API so colleagues can upload files and receive numbered PDFs instantly.  
- Adding error handling for missing files or permission issues (a quick `try/catch` around `new Document(...)`).  
- Exploring other Aspose.PDF features like watermarks or redaction for a full‑suite e‑discovery toolkit.

Feel free to experiment with different prefixes, start numbers, or even combine multiple numbering schemes in the same document. The world of **apply Bates numbering** is surprisingly versatile once you have the core logic under your belt.

Got questions or a tricky scenario? Drop a comment below, and we’ll troubleshoot together. Happy coding!


## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Apply Numbering Style in Heading of PDF using Java]({{< relref "/java/pdf-images/apply-numbering-style-in-heading-of-pdf-using-java/" >}})

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}