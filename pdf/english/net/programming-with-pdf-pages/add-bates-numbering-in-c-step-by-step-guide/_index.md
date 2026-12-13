---
category: general
date: 2026-03-27
description: Add Bates numbering in C# quickly. Learn how to add custom page numbers,
  add sequential page numbers, and add custom numbers to PDF docs.
draft: false
keywords:
- add bates numbering
- how to add bates
- add custom page numbers
- add sequential page numbers
- add custom numbers
language: en
og_description: Add Bates numbering in C# with a clear example. This guide shows how
  to add custom page numbers, add sequential page numbers, and more.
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

> **Pro tip:** If you’re using a different library (e.g., iTextSharp), the concepts stay the same—just swap the API calls.

## Step 1: Load the Source Document

First we need to bring the PDF file into memory.

```csharp
using Aspose.Pdf;

// Step 1: Load the source document
Document doc = new Document("YOUR_DIRECTORY/input.pdf");
```

*Why this matters:* Loading the file creates a `Document` object that gives you access to pages and low‑level content. Without it you can’t attach any numbering.

## Step 2: Configure Bates Numbering

Now we define exactly how the numbers should look. This is where you **add custom page numbers** or **add sequential page numbers**.

```csharp
// Step 2: Define Bates numbering artifact (prefix, start number, font size)
var bates = new BatesNArtifact
{
    Prefix = "ABC",          // custom prefix
    StartNumber = 1000,      // first number in the sequence
    NumberOfDigits = 6,      // zero‑pad to six digits
    TextState = { FontSize = 9 } // font size in points
};
```

*Why this matters:* The `Prefix` lets you **add custom numbers** like a case ID, while `StartNumber` determines the initial counter.

## Step 3: Apply Bates Numbering to Every Page

With the artifact ready, we tell the library to stamp each page.

```csharp
// Step 3: Apply Bates numbering to all pages of the document
doc.Pages.AddBatesNumbering(bates);
```

It’s the core of **how to add bates** without writing a loop yourself.

## Step 4: Save the Updated Document

Finally, we write the modified file back to disk.

```csharp
// Step 4: Save the updated document
doc.Save("YOUR_DIRECTORY/output.pdf");
```

*Why this matters:* Saving creates a new `output.pdf` that you can open in any PDF viewer to confirm the numbers appear.

## Expected Result

Open `output.pdf`. Every page should display something like:

```
ABC‑001000   (on page 1)
ABC‑001001   (on page 2)
ABC‑001002   (on page 3)
...
```

If you open the document’s print preview you’ll see the numbers in the lower‑right corner, matching the font size you set.

## Edge Cases & Variations

| Situation | What to Change | Why |
|-----------|----------------|-----|
| **No prefix needed** | `Prefix = string.Empty` | Removes the “ABC‑” part, leaving only the numeric sequence. |
| **Start at 1** | `StartNumber = 1` | Useful for simple **add sequential page numbers** without a custom prefix. |
| **Read‑only source file** | Open with a copy of the file first or use a writable stream | Otherwise `doc.Save` will throw an exception. |
| **Different placement** | Set `bates.ArtifactHorizontalAlignment = HorizontalAlignment.Left;` and/or `bates.ArtifactVerticalAlignment = VerticalAlignment.Top;` or assign `bates.Position = new Point(100, 50);` | Some firms require numbers at the top or left side of the page. |

> **Note:** Not all libraries expose a `BatesNArtifact` class. With other PDF libraries you’d insert a text element manually—same principle, more code.

## Full Working Example

Here’s the entire program in one place. Copy‑paste it into a console app and run.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Load the source document
        Document doc = new Document("YOUR_DIRECTORY/input.pdf");

        // Define Bates numbering artifact
        var bates = new BatesNArtifact
        {
            Prefix = "ABC",
            StartNumber = 1000,
            NumberOfDigits = 6,
            TextState = { FontSize = 9 }
        };

        // Apply numbering to every page
        doc.Pages.AddBatesNumbering(bates);

        // Save the result
        doc.Save("YOUR_DIRECTORY/output.pdf");

        Console.WriteLine("Bates numbering added successfully!");
    }
}
```

Run the program, open `output.pdf`, and you’ll see the numbering exactly where you expected. 🎉

## Frequently Asked Questions

**Q: Can I change the color of the numbers?**  
A: Yes. After creating the `BatesNArtifact`, set `bates.TextState.ForegroundColor = Color.Red;` (or any `Aspose.Pdf.Color`).

**Q: What if I need the numbers on the left side instead of the right?**  
A: Adjust the alignment properties, e.g. `bates.ArtifactHorizontalAlignment = HorizontalAlignment.Left;` and/or `bates.ArtifactVerticalAlignment = VerticalAlignment.Bottom;`.

**Q: Does this work with Word output?**  
A: The Bates numbering feature is part of Aspose.PDF. If you need numbers in a Word document, you would use Aspose.Words and a different approach.

## Conclusion

You now know **how to add bates numbering** to a PDF file using C#. The tutorial covered loading a document, configuring **add custom numbers**, applying **add sequential page numbers**, and saving the final result. With the full code sample, you can drop this into any project and start stamping documents instantly.

Ready for the next challenge? Try combining this with a batch processor that loops through a folder of files, or explore **add custom page numbers** in the header/footer for a more polished look. Either way, you’ve got a solid foundation for any legal‑tech or compliance automation task.

Got questions or a cool use‑case? Leave a comment below, and happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}