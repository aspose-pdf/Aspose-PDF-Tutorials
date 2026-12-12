---
category: general
date: 2026-11-16
description: Convert PDF to PDF/X‑1A and add a custom ICC profile in C# using Aspose.PDF.
  Follow this step‑by‑step guide for reliable printing output.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert pdf to pdf/x-1a
- add icc profile
- set custom icc profile
language: en
lastmod: 2026-11-16
og_description: Convert PDF to PDF/X‑1A and embed a custom ICC profile in C#. This
  guide shows the complete Aspose.PDF code and best‑practice tips.
og_image_alt: Screenshot of C# code that converts a PDF to PDF/X‑1A while attaching
  an ICC profile
og_title: Convert PDF to PDF/X‑1A and embed a custom ICC profile in C#
schemas:
- author: Aspose
  dateModified: '2026-11-16'
  description: Convert PDF to PDF/X‑1A and add a custom ICC profile in C# using Aspose.PDF.
    Follow this step‑by‑step guide for reliable printing output.
  headline: Convert PDF to PDF/X‑1A and embed a custom ICC profile in C#
  type: TechArticle
- description: Convert PDF to PDF/X‑1A and add a custom ICC profile in C# using Aspose.PDF.
    Follow this step‑by‑step guide for reliable printing output.
  name: Convert PDF to PDF/X‑1A and add a custom ICC profile in C#
  steps:
  - name: '**Set PDF/X‑1A conformance** – required for print‑ready files.'
    text: '**Set PDF/X‑1A conformance** – required for print‑ready files.'
  - name: '**Attach the custom ICC profile** – guarantees color fidelity.'
    text: '**Attach the custom ICC profile** – guarantees color fidelity.'
  - name: '**Choose how to reference the profile** – either by file name or via an
      `OutputIntent`.'
    text: '**Choose how to reference the profile** – either by file name or via an
      `OutputIntent`.'
  type: HowTo
tags:
- PDF conversion
- C#
- Aspose.PDF
title: Use Aspose.PDF for .NET to Convert PDF to PDF/X‑1A and Add a Custom ICC Profile in C#
url: /net/printing-rendering/convert-pdf-to-pdf-x-1a-and-add-a-custom-icc-profile-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convert PDF to PDF/X‑1A and add a custom ICC profile in C#

If you need to **convert PDF to PDF/X‑1A**, this guide shows you how to embed a custom ICC profile at the same time. You’ll learn the exact code to **add ICC profile** and **set custom ICC profile** using Aspose.PDF for .NET, plus tips to avoid common pitfalls.

The tutorial covers everything from installing the library to validating the output PDF. No external documentation is needed—just copy the final program, adjust the file paths, and run it.

## Prerequisites

Before you start, make sure you have:

* A .NET development environment (Visual Studio or the `dotnet` CLI).
* Visual Studio 2022 (or any C# IDE)
* An Aspose.PDF for .NET license or a temporary evaluation key
* The source PDF you want to convert
* An ICC profile file (e.g., `FOGRA39.icc`) that matches your print workflow

You can install Aspose.PDF via NuGet:

```bash
dotnet add package Aspose.PDF
```

## Step 1: Install Aspose.PDF for .NET

After the command finishes, the package appears in your project’s references.

> **Pro tip:** If you are using a trial license, call `License license = new License(); license.SetLicense("Aspose.Pdf.lic");` at the start of `Main` to avoid evaluation watermarks.

## Step 2: Load the source PDF

Load the PDF you want to transform. The `Document` class reads the file into memory, ready for conversion.

```csharp
using System;
using System.IO;
using Aspose.Pdf;

class PdfX1AConverter
{
    static void Main()
    {
        // Path to the original PDF
        string sourcePdfPath = Path.Combine("YOUR_DIRECTORY", "input.pdf");

        // Load the PDF document
        Document pdfDocument = new Document(sourcePdfPath);
```

The `Document` object represents the entire PDF, including its pages, fonts, and resources. Keeping the document in memory ensures the conversion runs quickly.

## Step 3: Configure conversion options to convert PDF to PDF/X‑1A and add ICC profile

This step does three things:

3. **Choose how to reference the profile** – either by file name or via an `OutputIntent`.

```csharp
        // -----------------------------------------------------------------
        // 3.1 Create conversion options and request PDF/X‑1A conformance
        // -----------------------------------------------------------------
        PdfFormatConversionOptions conversionOptions = new PdfFormatConversionOptions(PdfFormat.PDF_X_1A_2001);

        // -----------------------------------------------------------------
        // 3.2 Path to the ICC profile you want to embed
        // -----------------------------------------------------------------
        string iccProfilePath = Path.Combine("YOUR_DIRECTORY", "FOGRA39.icc");

        // -----------------------------------------------------------------
        // 3.3 Option A – set the profile file name directly (simplest)
        // -----------------------------------------------------------------
        conversionOptions.IccProfileFileName = iccProfilePath;

        // -----------------------------------------------------------------
        // 3.4 Option B – set the profile via an OutputIntent (more control)
        // -----------------------------------------------------------------
        OutputIntent outputIntent = new OutputIntent("FOGRA39")
        {
            OutputCondition = "Coated FOGRA39",
            RegistryName = "http://www.color.org",
            Info = "Coated FOGRA39"
        };
        conversionOptions.OutputIntent = outputIntent;

        // You can use either Option A or Option B. Both effectively
        // **set custom ICC profile** for the PDF/X‑1A output.
```


**Choosing between Option A and B:**  
*Option A* is concise and works for most scenarios.  
*Option B* gives you access to the full `OutputIntent` object, allowing you to add additional metadata (e.g., `Info` dictionary) if needed.

## Step 4: Perform conversion and verify the result

Now run the conversion and write the PDF/X‑1A file to disk.

```csharp
        // -----------------------------------------------------------------
        // 4.1 Destination path for the PDF/X‑1A file
        // -----------------------------------------------------------------
        string outputPdfPath = Path.Combine("YOUR_DIRECTORY", "output_pdfx1.pdf");

        // -----------------------------------------------------------------
        // 4.2 Convert and save
        // -----------------------------------------------------------------
        bool success = pdfDocument.Convert(conversionOptions);
        if (success)
        {
            pdfDocument.Save(outputPdfPath);
            Console.WriteLine($"PDF/X‑1A file saved to: {outputPdfPath}");
        }
        else
        {
            Console.WriteLine("Conversion failed. Check the log for details.");
        }
    }
}
```

When `Convert` finishes, `output_pdfx1.pdf` complies with the PDF/X‑1A:2001 standard and contains the embedded ICC profile. You can verify compliance with tools such as **veraPDF** or **Adobe Acrobat Preflight**.

> **Pro tip:** Run `veraPDF` from the command line after conversion:  
> `verapdf --format text output_pdfx1.pdf` – it will list any conformance violations.

## Common pitfalls and best practices

| Issue | Why it happens | How to avoid it |
|-------|----------------|-----------------|
| **Missing ICC file** | `FileNotFoundException` when the path is wrong | Use `Path.Combine` and check `File.Exists` before assigning |
| **Wrong color space** | The source PDF uses CMYK but the ICC profile is RGB | Choose an ICC profile that matches the source color space, or convert colors before embedding |
| **License not applied** | Evaluation watermarks appear in the output | Load your license file at the start of `Main` |

### Edge case: Converting a PDF that already contains an ICC profile

This is usually desired for print production, but if you need to preserve the original intent, read the existing `Document.OutputIntents` collection first and merge as needed.

## Full, runnable example

Below is the complete program you can paste into a new console project. Replace `YOUR_DIRECTORY` with the actual folder that holds `input.pdf` and `FOGRA39.icc`.

```csharp
using System;
using System.IO;
using Aspose.Pdf;

class PdfX1AConverter
{
    static void Main()
    {
        // Load license (optional for evaluation)
        // var license = new License();
        // license.SetLicense("Aspose.Pdf.lic");

        // 1. Load the source PDF
        string sourcePdfPath = Path.Combine("YOUR_DIRECTORY", "input.pdf");
        Document pdfDocument = new Document(sourcePdfPath);

        // 2. Prepare conversion options for PDF/X‑1A
        PdfFormatConversionOptions conversionOptions = new PdfFormatConversionOptions(PdfFormat.PDF_X_1A_2001);

        // 3. Path to the ICC profile
        string iccProfilePath = Path.Combine("YOUR_DIRECTORY", "FOGRA39.icc");
        conversionOptions.IccProfileFileName = iccProfilePath;

        // Optional: set an OutputIntent for additional metadata
        OutputIntent outputIntent = new OutputIntent("FOGRA39")
        {
            OutputCondition = "Coated FOGRA39",
            RegistryName = "http://www.color.org",
            Info = "Coated FOGRA39"
        };
        conversionOptions.OutputIntent = outputIntent;

        // 4. Convert the document
        bool ok = pdfDocument.Convert(conversionOptions);
        if (ok)
        {
            // 5. Save the resulting PDF/X‑1A file
            string outputPdfPath = Path.Combine("YOUR_DIRECTORY", "output_pdfx1.pdf");
            pdfDocument.Save(outputPdfPath);
            Console.WriteLine($"PDF/X‑1A file saved to: {outputPdfPath}");
        }
        else
        {
            Console.WriteLine("Conversion failed.");
        }
    }
}
```

## What should you learn next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [add icc profile and convert PDF to PDF/X‑4 – C# guide](pdf/english/net/document-conversion/add-icc-profile-and-convert-pdf-to-pdf-x-4-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}