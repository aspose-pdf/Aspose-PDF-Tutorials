---
category: document-processing
date: 2027-01-01
description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
  a summary from a PDF and save it as a new PDF file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: en
lastmod: 2027-01-01
og_description: Summarize PDF with AI in C#. Learn how to extract a summary from a
  PDF using Aspose.PDF AI and OpenAI, then save the result as a new PDF.
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: Summarize PDF with AI – complete C# guide
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  headline: Summarize PDF with AI using Aspose.PDF – complete C# guide
  type: TechArticle
- description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  name: Summarize PDF with AI using Aspose.PDF – complete C# guide
  steps:
  - name: Create a new .NET console project
    text: 'Open a terminal and run:'
  - name: Add the complete source code
    text: Replace the content of `Program.cs` with the following code. It follows
      the exact workflow needed to **extract summary from PDF** and optionally write
      the summary back to a PDF file.
  - name: Run the program
    text: '1. Create a folder named `Data` inside the project directory (the code
      will also create it automatically). 2. Copy the PDF you want to summarize into
      `Data/input.pdf`. 3. Execute the application:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- OpenAI
- AI
title: Summarize PDF with AI using Aspose.PDF – complete C# guide
url: /net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# Summarize PDF with AI using Aspose.PDF – complete C# guide

If you need to **summarize PDF with AI**, this tutorial gives you a ready‑to‑run solution. Using Aspose.PDF AI together with OpenAI, you can **extract summary from PDF** in just a few lines of C# code.

You’ll see how to configure the OpenAI client, generate a plain‑text summary, create a PDF version of that summary, and write the result to disk—no manual copy‑pasting required.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 or later installed (the example targets .NET 6)
* An Aspose.PDF AI license (a free trial works for development)
* An OpenAI API key (obtain one from the OpenAI portal)
* Visual Studio 2022 or any IDE that supports .NET 6

## Summarize PDF with AI – step‑by‑step implementation

### Step 1: Create a new .NET console project

Open a terminal and run:

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

Add the required NuGet packages:

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

These packages give you access to the `Aspose.Pdf.AI` namespace and the official OpenAI .NET client.

### Step 2: Add the complete source code

Replace the content of `Program.cs` with the following code. It follows the exact workflow needed to **extract summary from PDF** and optionally write the summary back to a PDF file.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.AI;
using OpenAI;
using OpenAI.Authentication;
using System;
using System.IO;
using System.Threading.Tasks;

namespace PdfSummarizer
{
    class Program
    {
        // Replace this with your actual OpenAI key.
        private const string ApiKey = "YOUR_OPENAI_API_KEY";

        static async Task Main(string[] args)
        {
            try
            {
                await SummarizeDocumentAsync();
                Console.WriteLine("\nSummarization completed successfully.");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Demonstrates how to summarize a PDF with AI and optionally save the summary as a PDF.
        /// </summary>
        private static async Task SummarizeDocumentAsync()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Prepare input and output folders
            // -----------------------------------------------------------------
            string dataDir = Path.Combine(Directory.GetCurrentDirectory(), "Data");
            Directory.CreateDirectory(dataDir); // Ensure the folder exists.

            // The PDF you want to summarize.
            string inputPdfPath = Path.Combine(dataDir, "input.pdf");

            if (!File.Exists(inputPdfPath))
                throw new FileNotFoundException($"Input file not found: {inputPdfPath}");

            // -----------------------------------------------------------------
            // 2️⃣ Initialise the OpenAI client (real API call)
            // -----------------------------------------------------------------
            using var openAiClient = new OpenAIClient(new OpenAIAuthentication(ApiKey));

            // -----------------------------------------------------------------
            // 3️⃣ Configure the summary copilot options
            // -----------------------------------------------------------------
            var options = OpenAISummaryCopilotOptions.Create()
                .WithTemperature(0.5)          // 0 = deterministic, 1 = very creative
                .WithDocument(inputPdfPath);   // Pass the PDF file path

            // -----------------------------------------------------------------
            // 4️⃣ Create the summary copilot instance
            // -----------------------------------------------------------------
            ISummaryCopilot summaryCopilot = AICopilotFactory.CreateSummaryCopilot(openAiClient, options);

            // -----------------------------------------------------------------
            // 5️⃣ Retrieve the plain‑text summary
            // -----------------------------------------------------------------
            string summaryText = await summaryCopilot.GetSummaryAsync();
            Console.WriteLine("=== Text Summary ===");
            Console.WriteLine(summaryText);

            // -----------------------------------------------------------------
            // 6️⃣ (Optional) Get the summary as a PDF document
            // -----------------------------------------------------------------
            Document summaryPdf = await summaryCopilot.GetSummaryDocumentAsync();

            // -----------------------------------------------------------------
            // 7️⃣ Save the PDF summary
            // -----------------------------------------------------------------
            string outputPdfPath = Path.Combine(dataDir, "Summary_out.pdf");
            await summaryCopilot.SaveSummaryAsync(outputPdfPath);
            Console.WriteLine($"\nPDF summary saved to: {outputPdfPath}");
        }
    }
}
```

#### Why each part matters

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` creates a fully‑authenticated client. Wrapping it in a `using` block disposes the underlying HTTP resources.
* **Temperature** – `0.5` gives a balanced mix of factual accuracy and a touch of creativity, which works well for document summarization.
* **`WithDocument`** – Accepts a file path, a `Stream`, or raw text. Supplying the path is the simplest way to **extract summary from PDF**.
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – The first returns plain text, the second returns a ready‑to‑save `Aspose.Pdf.Document`. Use whichever fits your workflow.
* **`SaveSummaryAsync`** – Writes the PDF summary to disk asynchronously, keeping the UI responsive in larger applications.

### Step 3: Run the program

1. Create a folder named `Data` inside the project directory (the code will also create it automatically).  
2. Copy the PDF you want to summarize into `Data/input.pdf`.  
3. Execute the application:

```bash
dotnet run
```

You should see the plain‑text summary printed to the console and a new `Summary_out.pdf` file in the same folder.

#### Expected console output

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

Opening `Summary_out.pdf` displays the same summary formatted as a PDF document.

## Common variations and edge cases

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Large PDFs (>10 MB)** | Open a `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) and pass the stream to `WithDocument(stream)` to avoid loading the whole file into memory. |
| **Custom prompt** | Add `.WithPrompt("Summarize the executive highlights only:")` to the options to steer the AI toward a specific style. |
| **Different model** | Append `.WithModel("gpt-4o-mini")` if you need a cheaper or faster model. |
| **No PDF output needed** | Omit `GetSummaryDocumentAsync` and `SaveSummaryAsync`; the plain‑text result is often sufficient for logging or further processing. |

## Pro tips

* **Reuse the OpenAI client** – If you need to summarize many PDFs in one run, create the client once outside the
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to initialize OpenAI API client in C# with Aspose.Pdf.AI and summarize PDF with AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [How to Extract & Save Specific PDF Pages Using Aspose.PDF for .NET - A Comprehensive Guide](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [Extract PDF Field Values Using Aspose.PDF for .NET: A Step-by-Step Guide](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)