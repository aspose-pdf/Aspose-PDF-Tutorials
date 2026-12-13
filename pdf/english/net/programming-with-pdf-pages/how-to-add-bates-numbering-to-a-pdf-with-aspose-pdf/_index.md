---
category: general
date: 2026-10-07
description: Learn how to add bates numbering to a PDF using C#. This step‑by‑step
  guide also covers pdf page numbering and other numbering tricks.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add bates numbering
- pdf page numbering
- number pdf pages
- how to add bates
- bates numbering pdf
language: en
lastmod: 2026-10-07
og_description: Add bates numbering to a PDF quickly. Follow this tutorial to master
  pdf page numbering, number pdf pages, and automate document tracking.
og_image_alt: Screenshot of a PDF with Bates numbers added using Aspose.Pdf
og_title: Add bates numbering to PDFs in C# – complete Aspose guide
schemas:
- author: Aspose
  dateModified: '2026-10-07'
  description: Learn how to add bates numbering to a PDF using C#. This step‑by‑step
    guide also covers pdf page numbering and other numbering tricks.
  headline: How to add bates numbering to a PDF with Aspose.Pdf
  type: TechArticle
- description: Learn how to add bates numbering to a PDF using C#. This step‑by‑step
    guide also covers pdf page numbering and other numbering tricks.
  name: How to add bates numbering to a PDF with Aspose.Pdf
  steps:
  - name: 1. Can I change the location of the numbers?
    text: Yes. Set `batesArtifact.Position = new Point(10, 10);` to specify the position.
  - name: 2. What if my PDF already contains page numbers?
    text: Adding Bates numbers will **stack** on top of existing numbers. To avoid
      visual clutter, either hide the original numbers (if they are part of a text
      layer) or adjust the `batesArtifact` font size and position.
  - name: 3. Does this work with encrypted PDFs?
    text: 'Aspose can open password‑protected PDFs if you supply the password:'
  - name: 4. How do I **number pdf pages** with a simple sequential counter (no prefix/suffix)?
    text: 'Just set `Prefix = string.Empty` and `Suffix = string.Empty`:'
  - name: 5. Can I use this approach in ASP.NET Core to serve PDFs on‑the‑fly?
    text: 'Absolutely. Load the document, apply the numbering, then write the stream
      to the HTTP response:'
  type: HowTo
tags:
- Aspose.Pdf
- C#
- PDF manipulation
title: How to add bates numbering to a PDF with Aspose.Pdf
url: /net/programming-with-pdf-pages/how-to-add-bates-numbering-to-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to add bates numbering to a PDF with Aspose.Pdf

If you need to **add bates numbering** to a PDF, this guide shows you exactly how to do it in C#. Whether you are preparing legal bundles, managing case files, or just want reliable **pdf page numbering**, the steps below give you a complete, runnable solution.

In this tutorial you will learn how to:

* Load an existing PDF file.
* Configure Bates numbering options such as prefix, start number, digit padding, and suffix.
* Apply the numbering to every page.
* Save the updated document.

No external tools are required beyond the Aspose.Pdf for .NET library.  

---

## Prerequisites

Before you start, make sure you have:

| Requirement | Why it matters |
|-------------|----------------|
| **Aspose.Pdf for .NET** (NuGet package `Aspose.PDF`) | Provides the `Document` class and the `BatesNArtifact` type used to define numbering. |
| **A source PDF** you want to number | The tutorial uses `source.pdf` as an example; replace the path with your own file. |
| **Write permission** to the output folder | The `Save` call needs to write the new file. |

You can install the library with the following CLI command:

```bash
dotnet add package Aspose.PDF
```

---

## Step 1: Create a new console project

Open a terminal and run:

```bash
dotnet new console -n BatesNumberingDemo
cd BatesNumberingDemo
```

This creates a minimal C# project that we will fill with the code needed to **add bates numbering**.

---

## Step 2: Add the required `using` directives

Open `Program.cs` and add the namespaces at the top of the file:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;
```

* `Aspose.Pdf` gives you access to the `Document` class for loading and saving PDFs.  
* `Aspose.Pdf.Text` provides utilities such as `FontRepository` if you want to customise the font later.

---

## Step 3: Load the source PDF

The first actionable line loads the PDF you want to number. Replace `"YOUR_DIRECTORY/source.pdf"` with the actual path to your file.

```csharp
// Load the source PDF
Document pdf = new Document("YOUR_DIRECTORY/source.pdf");
```

If the file cannot be found, Aspose throws a `FileNotFoundException`. To avoid this, you may want to validate the path beforehand:

```csharp
if (!System.IO.File.Exists("YOUR_DIRECTORY/source.pdf"))
{
    Console.WriteLine("Source PDF not found.");
    return;
}
```

---

## Step 4: Define Bates numbering artifact

`BatesNArtifact` lets you control the visual appearance of the numbering. The example below shows a typical configuration for legal case files:

```csharp
// Define Bates numbering artifact
BatesNArtifact batesArtifact = new BatesNArtifact
{
    Prefix = "CASE-",          // Text before the numeric part
    StartNumber = 1000,       // First number to use
    NumberOfDigits = 6,       // Pad with leading zeros (e.g., 001000)
    Suffix = "-2025"          // Text after the numeric part
};
```

**Why each property matters**

| Property | Purpose |
|----------|---------|
| `Prefix` | Helps you group documents by project, client, or case. |
| `StartNumber` | Sets the initial counter; useful when you already have existing numbered files. |
| `Suffix` | Allows you to add a year, version, or any trailing identifier. |

You can also control the placement and font style by accessing `batesArtifact.Position` and `batesArtifact.TextState`.

---

## Step 5: Apply the numbering to every page

Use the `AddBatesNumbering` extension method on the page collection to insert the numbers on each page in order.

```csharp
// Apply Bates numbering to every page
pdf.Pages.AddBatesNumbering(batesArtifact);
```

---

## Step 6: Save the updated PDF

Finally, write the modified document to disk. The file name usually reflects that the PDF now contains Bates numbers.

```csharp
// Save the PDF with Bates numbers applied
pdf.Save("YOUR_DIRECTORY/bates_numbered.pdf");
Console.WriteLine("Bates numbering added successfully.");
```

However, you should ensure you have write permissions to avoid a `UnauthorizedAccessException`.

---

## Full, runnable example

Putting all the pieces together, here is a complete program you can copy, paste, and run:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // -------------------------------------------------
        // 1️⃣ Load the source PDF
        // -------------------------------------------------
        const string inputPath = "YOUR_DIRECTORY/source.pdf";
        if (!System.IO.File.Exists(inputPath))
        {
            Console.WriteLine($"Input file not found: {inputPath}");
            return;
        }

        Document pdf = new Document(inputPath);

        // -------------------------------------------------
        // 2️⃣ Configure Bates numbering artifact
        // -------------------------------------------------
        BatesNArtifact batesArtifact = new BatesNArtifact
        {
            Prefix = "CASE-",
            StartNumber = 1000,
            NumberOfDigits = 6,
            Suffix = "-2025"
        };

        // -------------------------------------------------
        // 3️⃣ Apply the numbering to every page
        // -------------------------------------------------
        pdf.Pages.AddBatesNumbering(batesArtifact);

        // -------------------------------------------------
        // 4️⃣ Save the result
        // -------------------------------------------------
        const string outputPath = "YOUR_DIRECTORY/bates_numbered.pdf";
        pdf.Save(outputPath);
        Console.WriteLine($"Bates numbering added. Saved to {outputPath}");
    }
}
```

**Expected output** (console):

```
Bates numbering added. Saved to YOUR_DIRECTORY/bates_numbered.pdf
```

Open `bates_numbered.pdf` and you will see each page labeled something like `CASE-001000-2025`, `CASE-001001-2025`, etc., positioned in the default location.

---

## Frequently asked questions (FAQ)

### 1. Can I change the location of the numbers?
Yes.

### 2. What if my PDF already contains page numbers?
Adding Bates numbers will **stack** on top of existing numbers. To avoid visual clutter, either hide the original numbers (if they are part of a text layer) or adjust the `batesArtifact` font size and position.

### 3. Does this work with encrypted PDFs?
Aspose can open password‑protected PDFs if you supply the password:

```csharp
Document pdf = new Document("source.pdf", "mySecret");
```

Bates numbering is then applied in the same way.

### 4. How do I **number pdf pages** with a simple sequential counter (no prefix/suffix)?
Just set `Prefix = string.Empty` and `Suffix = string.Empty`:

```csharp
BatesNArtifact simple = new BatesNArtifact
{
    StartNumber = 1,
    NumberOfDigits = 4   // 0001, 0002, …
};
pdf.Pages.AddBatesNumbering(simple);
```

### 5. Can I use this approach in ASP.NET Core to serve PDFs on‑the‑fly?
Absolutely. Load the document, apply the numbering, then write the stream to the HTTP response:

```csharp
using (var ms = new MemoryStream())
{
    pdf.Save(ms);
    ms.Position = 0;
    return File(ms, "application/pdf", "bates_numbered.pdf");
}
```

---

## Edge cases and best‑practice tips

| Situation | Recommended approach |
|-----------|----------------------|
| **Performance‑critical batch jobs** | Reuse a single `Document` instance when processing many files in a loop; dispose of it after each iteration to free memory. |
| **International characters** | Use Unicode‑compatible fonts (e.g., `Times New Roman Unicode`) to ensure the prefix or suffix displays correctly. |

---

## Conclusion

You now know how to **add bates numbering** to a PDF using Aspose.Pdf for .NET. The tutorial covered loading a PDF, configuring a `BatesNArtifact`, applying the numbers to each page, and saving the result. With these building blocks you can also implement generic **pdf page numbering**, **number pdf pages** with custom formats, and integrate the process into larger automation pipelines.

**Next steps**

* Explore the **bates numbering pdf** API further to customize font, color, and placement.  
* Combine this technique with **digital signatures** to create tamper‑evident legal bundles.  
* Look into Aspose’s **PDF merging** capabilities if you need to concatenate multiple case files before numbering.

Feel free to experiment with different prefixes, suffixes, and digit lengths to match your organization’s filing standards. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create PDF Document C# – Add Bates Numbering Guide](/pdf/english/net/document-creation/create-pdf-document-c-add-bates-numbering-guide/)
- [How to Add Bates Numbering in PDF with C# – Complete Guide](/pdf/english/net/programming-with-stamps-and-watermarks/how-to-add-bates-numbering-in-pdf-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}