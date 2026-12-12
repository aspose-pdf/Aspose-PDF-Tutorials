---
category: general
date: 2026-03-06
description: Create PDF document in C# and add bates number easily. Learn how to add
  blank page pdf and implement bates numbering.
draft: false
keywords:
- create pdf document
- add bates number
- add blank page pdf
- how to add bates numbering
language: en
og_description: Create PDF document in C# and add bates number. This guide shows how
  to add blank page pdf and apply bates numbering.
og_title: Create PDF Document with Bates Numbering – C# Tutorial
tags:
- Aspose.Pdf
- C#
- PDF automation
title: Create PDF Document with Bates Numbering in C# – Full Guide
url: /net/programming-with-stamps-and-watermarks/create-pdf-document-with-bates-numbering-in-c-full-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create PDF Document with Bates Numbering in C#

Ever needed to **create PDF document** in C# and wondered how to add a Bates number without pulling your hair out? You're not the only one—law firms, courts, and even some corporate compliance teams face exactly this puzzle every day. The good news? With a few lines of Aspose.Pdf code you can spin up a brand‑new PDF, tack on a blank page, and add a proper Bates number in one smooth flow.

In this tutorial we’ll walk through the entire process: from setting up the project, to adding a blank page PDF, to figuring out **how to add bates numbering**, and finally to apply the Bates numbering and save the result. By the end you’ll have a ready‑to‑use snippet you can drop into any .NET app. No vague references, just a complete, runnable example.

## What You’ll Need

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- **Aspose.Pdf for .NET** NuGet package (`Install-Package Aspose.PDF`)
- A decent IDE (Visual Studio, Rider, or VS Code with C# extension)

That’s it. No extra DLLs, no external services. Let’s dive in.

## Step 1: Create PDF Document – Initial Setup

First things first, we need a fresh `Document` object. Think of it as the empty canvas where everything else will live.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Text;

// Initialize a new PDF document
Document pdfDocument = new Document();
```

> **Why this matters:** Instantiating it gives you access to the `Pages` collection, metadata, and security settings—all the building blocks for a professional PDF.

## Step 2: Add Blank Page PDF

A PDF without pages is like a book with no pages—pretty useless. Adding a blank page is straightforward, and it gives us a surface to stamp the Bates number onto.

```csharp
// Add a single blank page to the document
Page page = pdfDocument.Pages.Add();
```

> **Pro tip:** If you need multiple pages, just call `pdfDocument.Pages.Add()` in a loop. Each call returns a fresh `Page` object you can customise independently.

## Step 3: How to Add Bates Numbering – Create the BatesNArtifact

Now comes the heart of the matter: the **Bates number**. In Aspose.Pdf it’s represented by a `BatesNArtifact`.

```csharp
// Create a BatesNArtifact that will serve as a Bates number
BatesNArtifact batesArtifact = new BatesNArtifact
{
    Text = "Bates-001",
    // Align the artifact to the bottom‑right corner of the page
    ArtifactHorizontalAlignment = HorizontalAlignment.Right,
    ArtifactVerticalAlignment = VerticalAlignment.Bottom,
    // Add a small margin so the number isn’t glued to the edge
    BottomMargin = 10,
    RightMargin = 10
};
```


## Step 4: Apply the Bates Numbering to the Document

With the artifact ready, we now **apply it to the document**.

```csharp
// Add the Bates number artifact to the document's pages
pdfDocument.Pages.AddBatesNumbering(batesArtifact);
```

> **Edge case:** If you need the number to increment on each page, you can use the `StartNumber`, `NumberOfDigits`, `Prefix`, and `Suffix` properties of `BatesNArtifact` instead of setting a static `Text`. The example here keeps it simple with a static “Bates‑001”.

## Step 5: Save and Verify the Result

Finally, we persist the PDF to disk. Choose a folder you have write access to; otherwise, you’ll hit a `UnauthorizedAccessException`.

```csharp
// Save the stamped PDF to a file
pdfDocument.Save("YOUR_DIRECTORY/BatesStamped.pdf");
```

When you open `BatesStamped.pdf` in any viewer you should see a tiny “Bates‑001” tucked neatly in the lower‑right corner of the blank page.

> **Expected output:**  
> ![PDF with Bates number stamp](image-placeholder.png "PDF with Bates number stamp")  
> *Alt text: PDF with Bates number stamp on the bottom‑right corner.*

## Full Working Example

Below is the complete, copy‑paste‑ready program. It includes all the `using` directives and comments to keep you oriented.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize a new PDF document
        Document pdfDocument = new Document();

        // 2️⃣ Add a blank page – this is where we’ll put the Bates number
        Page page = pdfDocument.Pages.Add();

        // 3️⃣ Create a BatesNArtifact for the Bates number
        BatesNArtifact batesArtifact = new BatesNArtifact
        {
            Text = "Bates-001",
            ArtifactHorizontalAlignment = HorizontalAlignment.Right,
            ArtifactVerticalAlignment = VerticalAlignment.Bottom,
            BottomMargin = 10,
            RightMargin = 10
        };

        // 4️⃣ Apply the Bates number artifact to the document's pages
        pdfDocument.Pages.AddBatesNumbering(batesArtifact);

        // 5️⃣ Save the PDF to disk
        string outputPath = @"C:\Temp\BatesStamped.pdf";
        pdfDocument.Save(outputPath);

        Console.WriteLine($"PDF created successfully: {outputPath}");
    }
}
```

Run the program, pop open the PDF, and you’ll see the Bates number exactly where we told it to go. 🎉

## Common Variations & Gotchas

| Scenario | What to Change | Why |
|----------|----------------|-----|
| **Multiple pages, incrementing numbers** | Set `batesArtifact.StartNumber = 1; batesArtifact.NumberOfDigits = 4; batesArtifact.Prefix = "CASE-";` and call `pdfDocument.Pages.AddBatesNumbering(batesArtifact);` | Gives each page a unique identifier, typical for legal bundles |
| **Different placement (top‑left)** | Change `ArtifactHorizontalAlignment = HorizontalAlignment.Left` and `ArtifactVerticalAlignment = VerticalAlignment.Top` | Some organizations prefer the number in the header instead of the footer |

## Wrapping Up

We’ve just shown how to **create PDF document**, **add blank page pdf**, and **add bates number** using Aspose.Pdf for .NET, then **apply the Bates numbering** and save the file. The code is deliberately compact so you can adapt it to larger workflows—whether you’re batching dozens of files or integrating into a web service.

If you’re ready to take this further, consider:

- Automating the increment logic for large case files.
- Embedding the PDF generation into an ASP.NET Core API.
- Adding security (password protection) with `pdfDocument.Encrypt(...)`.

Feel free to experiment, break things, and ask questions in the comments. Happy coding, and may your PDFs always be perfectly stamped!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}