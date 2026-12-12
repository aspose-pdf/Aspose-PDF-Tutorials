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

> **Pro tip:** If you’re using a different library (e.g., Open XML SDK), the concepts stay the same—just swap the API calls.

## Step 1: Load the Source Document

First we need to bring the PDF file into memory.

```csharp
using Aspose.Pdf;

// Step 1: Load the source document
Document document = new Document("YOUR_DIRECTORY/input.pdf");
```

*Why this matters:* Loading the file creates a `Document` object that gives you access to pages, sections, and the low‑level node tree. Without it you can’t attach any numbering.

## Step 2: Configure Bates Numbering Artifact

Now we define exactly how the numbers should look. This is where you **add custom page numbers** or **add sequential page numbers**.

```csharp
using Aspose.Pdf.Drawing;

// Step 2: Define Bates numbering artifact (prefix, start number, font size)
BatesNArtifact bates = new BatesNArtifact
{
    Prefix = "ABC",          // Prefix that appears before every number
    StartNumber = 1000,      // The first number in the sequence
    NumberOfDigits = 4       // Ensure numbers are zero‑padded to 4 digits
};

// Set visual style
bates.TextState.FontSize = 9;                     // Font size in points
bates.TextState.ForegroundColor = Color.Gray;    // Text color
```

*Why this matters:* The `Prefix` lets you **add custom numbers** like a case ID, while `StartNumber` determines the initial counter. `NumberOfDigits` controls zero‑padding, and the `TextState` settings ensure the numbers are legible.

## Step 3: Apply Bates Numbering to Every Page

With the artifact ready, we tell the library to stamp each page.

```csharp
// Step 3: Apply Bates numbering to all pages of the document
document.Pages.AddBatesNumbering(bates);
```

It’s the core of **how to add bates** without writing a loop yourself.

## Step 4: Save the Updated Document

Finally, we write the modified file back to disk.

```csharp
// Step 4: Save the updated document
document.Save("YOUR_DIRECTORY/output.pdf");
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
| **No prefix needed** | `bates.Prefix = string.Empty;` | Removes the “ABC‑” part, leaving only the numeric sequence. |
| **Start at 1** | `bates.StartNumber = 1;` | Useful for simple **add sequential page numbers** without a custom prefix. |
| **Read‑only source file** | Open the file with a copy or use a writable stream (`new Document(new FileStream(..., FileAccess.ReadWrite))`) | Otherwise `document.Save` will throw an exception. |
| **Different placement** | Use `bates.ArtifactHorizontalAlignment = HorizontalAlignment.Left;` and/or `bates.ArtifactVerticalAlignment = VerticalAlignment.Top;` | Some firms require numbers at the top of the page. |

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
        Document document = new Document("YOUR_DIRECTORY/input.pdf");

        // Define Bates numbering artifact
        BatesNArtifact bates = new BatesNArtifact
        {
            Prefix = "ABC",
            StartNumber = 1000,
            NumberOfDigits = 4
        };
        bates.TextState.FontSize = 9;
        bates.TextState.ForegroundColor = Color.Gray;

        // Apply numbering to every page
        document.Pages.AddBatesNumbering(bates);

        // Save the result
        document.Save("YOUR_DIRECTORY/output.pdf");

        Console.WriteLine("Bates numbering added successfully!");
    }
}
```

Run the program, open `output.pdf`, and you’ll see the numbering exactly where you expected. 🎉

## Frequently Asked Questions

**Q: Can I change the color of the numbers?**  
A: Yes.

**Q: What if I need the numbers on the left side instead of the right?**  
A: Use `bates.ArtifactHorizontalAlignment = HorizontalAlignment.Left;` (or `Right`, `Center`). The API supports all horizontal alignments, and you can also adjust `ArtifactVerticalAlignment` for top or bottom placement.

**Q: Does this work with Word output?**  
The numbering itself is applied at the PDF level.

## Conclusion

You now know **how to add bates numbering** to a PDF file using C#. The tutorial covered loading a document, configuring **add custom numbers**, applying **add sequential page numbers**, and saving the final result. With the full code sample, you can drop this into any project and start stamping documents instantly.

Ready for the next challenge? Try combining this with a batch processor that loops through a folder of files, or explore **add custom page numbers** in the header/footer for a more polished look. Either way, you’ve got a solid foundation for any legal‑tech or compliance automation task.

Got questions or a cool use‑case? Leave a comment below, and happy coding!

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}