---
category: general
date: 2026-03-27
description: Add Bates numbering in C# quickly. Learn how to add custom page numbers, add sequential page numbers, and add custom numbers to PDF docs.
draft: false
keywords:
- add bates numbering
- how to add bates
- add custom page numbers
- add sequential page numbers
- add custom numbers
language: en
og_description: Add Bates numbering in C# with a clear example. This guide shows how to add custom page numbers, add sequential page numbers, and more.
og_title: Add Bates Numbering in C# – Complete Tutorial
tags:
- C#
- Document Processing
- Bates Numbering
title: Add Bates Numbering in C# – Step‑by‑Step Guide
url: /net/programming-with-pdf-pages/add-bates-numbering-in-c-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add Bates Numbering in C# – Step‑by‑Step Guide

Ever wondered how to **add bates numbering** to a PDF document without pulling your hair out? You're not the only one. In many legal or compliance projects, every page needs a unique identifier, and doing it by hand is a nightmare.  

In this tutorial we’ll walk through a complete, runnable example that **adds bates numbering**, shows you **how to add bates** in a few lines, and even covers how to **add custom page numbers** and **add sequential page numbers** when you need them. By the end you’ll have a PDF file stamped with the numbers you choose—no third‑party tools required.

## What You’ll Learn

- Load a PDF file with the Aspose.PDF for .NET API.  
- Configure **add custom numbers** such as a prefix, a start value, and a font size.  
- Apply the numbering to every page in one call.  
- Save the result and verify that the numbers appear as expected.  

No prior experience with Bates numbering is required; just a basic C# setup and a copy of the source document. Let’s dive in.

## Prerequisites

- A .NET development environment (Visual Studio or the `dotnet` CLI).
- Aspose.PDF for .NET installed via NuGet (`Install-Package Aspose.PDF`).  
- A PDF document named `input.pdf` placed in a folder you can reference (`YOUR_DIRECTORY`).  
- Visual Studio, VS Code, or any C# IDE you like.

> **Pro tip:** If you’re using a different library (e.g., Open XML SDK), the concepts stay the same—just swap the API calls.

## Step 1: Load the Source Document

First we need to bring the PDF file into memory.

```csharp
using Aspose.Pdf;

// Step 1: Load the source document
Document pdfDocument = new Document("YOUR_DIRECTORY/input.pdf");
```

*Why this matters:* Loading the file creates a `Document` object that gives you access to pages and low‑level PDF structures. Without it you can’t attach any numbering.

## Step 2: Configure Bates Numbering

Now we define exactly how the numbers should look. This is where you **add custom page numbers** or **add sequential page numbers**.

```csharp
using Aspose.Pdf.Drawing;
using Aspose.Pdf;

// Step 2: Define Bates numbering artifact (prefix, start number, font size, etc.)
var bates = new BatesNArtifact
{
    Prefix = "ABC",               // Text that appears before every number
    StartNumber = 1000,           // First number in the sequence
    NumberOfDigits = 4,           // Pad the number with leading zeros if needed
    TextState = { FontSize = 9, ForegroundColor = Color.Gray },
    ArtifactHorizontalAlignment = HorizontalAlignment.Right,
    ArtifactVerticalAlignment = VerticalAlignment.Bottom
};
```

*Why this matters:* The `Prefix` lets you **add custom numbers** like a case ID, while `StartNumber` determines the initial counter. Setting `TextState` controls the appearance, and the alignment properties place the number in the lower‑right corner (the default location).

## Step 3: Apply Bates Numbering to Every Page

With the artifact ready, we tell the library to stamp each page.

```csharp
// Step 3: Apply Bates numbering to all pages of the document
pdfDocument.Pages.AddBatesNumbering(bates);
```

*Why this matters:* The `AddBatesNumbering` extension method walks through the internal page collection and injects the configured artifact on each page. It’s the core of **how to add bates** without writing a loop yourself.

## Step 4: Save the Updated Document

Finally, we write the modified file back to disk.

```csharp
// Step 4: Save the updated document
pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
```

*Why this matters:* Saving creates a new `output.pdf` that you can open in any PDF viewer to confirm the numbers appear.

## Expected Result

Open `output.pdf`. Every page should display something like:

```
ABC‑1000   (on page 1)
ABC‑1001   (on page 2)
ABC‑1002   (on page 3)
...
```

If you open the document’s print preview you’ll see the numbers in the lower‑right corner, matching the font size you set.

## Edge Cases & Variations

| Situation | What to Change | Why |
|-----------|----------------|-----|
| **No prefix needed** | `Prefix = string.Empty` | Removes the “ABC‑” part, leaving only the numeric sequence. |
| **Start at 1** | `StartNumber = 1` | Useful for simple **add sequential page numbers** without a custom prefix. |
| **Read‑only source file** | Copy the file before loading, or open with a writable stream | Otherwise `pdfDocument.Save` will throw an exception. |
| **Different placement** | Change `ArtifactHorizontalAlignment` and `ArtifactVerticalAlignment` (e.g., `HorizontalAlignment.Left`, `VerticalAlignment.Top`) | Some firms require numbers at the top of the page. |

> **Note:** Not all libraries expose a `BatesNArtifact` class. With Open XML SDK you’d insert a `TextBox` manually—same principle, more code.

## Full Working Example

Here’s the entire program in one place. Copy‑paste it into a console app and run.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class Program
{
    static void Main()
    {
        // Load the source PDF
        Document pdfDocument = new Document("YOUR_DIRECTORY/input.pdf");

        // Define Bates numbering artifact
        var bates = new BatesNArtifact
        {
            Prefix = "ABC",               // custom prefix
            StartNumber = 1000,           // starting number
            NumberOfDigits = 4,           // pad with leading zeros
            TextState = { FontSize = 9, ForegroundColor = Color.Gray },
            ArtifactHorizontalAlignment = HorizontalAlignment.Right,
            ArtifactVerticalAlignment = VerticalAlignment.Bottom
        };

        // Apply numbering to every page
        pdfDocument.Pages.AddBatesNumbering(bates);

        // Save the result
        pdfDocument.Save("YOUR_DIRECTORY/output.pdf");

        Console.WriteLine("Bates numbering added successfully!");
    }
}
```

Run the program, open `output.pdf`, and you’ll see the numbering exactly where you expected. 🎉

## Frequently Asked Questions

**Q: Can I change the color of the numbers?**  
A: Yes. Adjust `bates.TextState.ForegroundColor` to any `Aspose.Pdf.Color` value before calling `AddBatesNumbering`.

**Q: What if I need the numbers on the left side instead of the right?**  
A: Set `bates.ArtifactHorizontalAlignment = HorizontalAlignment.Left` (or `Center`) and adjust `ArtifactVerticalAlignment` as needed. The API supports all four corners.

**Q: Does this work with other output formats (e.g., DOCX)?**  
A: The example uses Aspose.PDF, which works directly with PDF files. For other formats you would need the corresponding Aspose product (e.g., Aspose.Words for DOCX) and a different approach.

## Conclusion

You now know **how to add bates numbering** to a PDF file using C#. The tutorial covered loading a document, configuring **add custom numbers**, applying **add sequential page numbers**, and saving the final result. With the full code sample, you can drop this into any project and start stamping documents instantly.

Ready for the next challenge? Try combining this with a batch processor that loops through a folder of PDFs, or explore **add custom page numbers** in the header/footer for a more polished look. Either way, you’ve got a solid foundation for any legal‑tech or compliance automation task.

Got questions or a cool use‑case? Leave a comment below, and happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}