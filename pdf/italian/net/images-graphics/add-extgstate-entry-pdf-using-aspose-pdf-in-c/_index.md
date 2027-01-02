---
category: pdf-manipulation
date: 2027-01-01
description: Aggiungi voce extgstate al PDF con Aspose.Pdf per .NET – guida passo‑passo
  per modificare lo stato grafico del PDF e controllare la trasparenza in C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add extgstate entry pdf
- Aspose.Pdf for .NET
- C# PDF graphics state
- modify PDF resources
- ExtGState dictionary
- PDF transparency settings
language: it
lastmod: 2027-01-01
og_description: Aggiungi rapidamente una voce extgstate al PDF con Aspose.Pdf per
  .NET. Scopri come modificare le risorse PDF, impostare la trasparenza e controllare
  lo stato grafico in C#.
og_image_alt: Illustration of adding an ExtGState entry to a PDF using Aspose.Pdf
  in C#
og_title: Aggiungi voce extgstate al PDF con Aspose.Pdf – tutorial C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add extgstate entry pdf with Aspose.Pdf for .NET – step‑by‑step guide
    to modify PDF graphics state and control transparency in C#.
  headline: Add extgstate entry pdf using Aspose.Pdf in C#
  type: TechArticle
tags:
- Aspose.Pdf
- C#
- PDF
title: Aggiungi voce extgstate PDF usando Aspose.Pdf in C#
url: /it/net/images-graphics/add-extgstate-entry-pdf-using-aspose-pdf-in-c/
---

# Aggiungere voce extgstate pdf usando Aspose.Pdf in C#

**Add extgstate entry pdf** è una necessità comune quando devi controllare la trasparenza, i blend mode o altri parametri dello stato grafico in un file PDF. Questo tutorial ti mostra come caricare un PDF, modificare le risorse della pagina, creare un nuovo dizionario di stato grafico, inserirlo nel dizionario ExtGState e salvare il documento modificato—tutto con Aspose.Pdf per .NET.

Vedrai un esempio completo e eseguibile che funziona con .NET 6.0 o versioni successive, così potrai integrare la tecnica in applicazioni console, API web o servizi in background senza strumenti aggiuntivi.

## What you’ll need

- .NET 6.0 o versioni successive (il codice funziona anche su .NET Framework 4.6+)
- Pacchetto NuGet **Aspose.Pdf for .NET** (`Aspose.Pdf`)
- Un file PDF da modificare (denominato `input.pdf` negli esempi)
- Un IDE come Visual Studio o VS Code

## Step 1: Load the source PDF (add extgstate entry pdf – load)

Il primo passo è aprire il file PDF esistente. La classe `Document` di Aspose.Pdf rappresenta l’intero PDF e ti dà accesso diretto a pagine, risorse e oggetti PDF a basso livello.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

// Load the PDF from disk
string pdfPath = @"YOUR_DIRECTORY\input.pdf";
using (var pdfDocument = new Document(pdfPath))
{
    // All subsequent operations are performed inside this using block
```

> **Pro tip:** Avvolgere il `Document` in un’istruzione `using` rilascia automaticamente il handle del file, anche in caso di eccezione.

## Step 2: Access the first page’s resources editor (modify PDF resources)

Ogni pagina PDF ha un dizionario *Resources* che contiene font, immagini e oggetti di stato grafico. Per modificare quel dizionario è necessario un `DictionaryEditor`.

```csharp
    // Get the first page (pages are 1‑based)
    var firstPage = pdfDocument.Pages[1];

    // Create an editor for the page’s Resources dictionary
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

`DictionaryEditor` ti consente di leggere, aggiungere o sostituire voci senza dover gestire direttamente gli oggetti COS a basso livello.

## Step 3: Retrieve (or create) the ExtGState dictionary (ExtGState dictionary)

Il **dizionario ExtGState** contiene oggetti di stato grafico denominati, come le impostazioni di trasparenza. Se il dizionario non esiste, Aspose.Pdf ne crea automaticamente uno vuoto.

```csharp
    // Obtain the ExtGState dictionary; create it if missing
    var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                        ?? new CosPdfDictionary(pdfDocument);
```

Ora `extGStateDict` è pronto a ricevere una nuova voce.

## Step 4: Build a new graphics‑state dictionary (C# PDF graphics state)

Un dizionario di stato grafico contiene chiavi come `CA` (opacità del tratto), `ca` (opacità del riempimento) e `BM` (blend mode). Puoi impostare qualsiasi combinazione supportata dalla specifica PDF.

```csharp
    // Create an empty dictionary for the new graphics state
    var newGraphicsState = new CosPdfDictionary(pdfDocument);

    // Define the entries you need
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),          // Stroke opacity = 100 %
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),        // Fill opacity = 50 %
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))     // Blend mode = Normal
    };

    // Add each entry to the dictionary
    foreach (var entry in graphicsStateEntries)
        newGraphicsState.Add(entry);
```

> **Perché queste chiavi sono importanti:**  
> • `CA` e `ca` controllano come appaiono i tratti e i riempimenti trasparenti.  
> • `BM` definisce il blend mode; `Normal` è il valore predefinito, ma puoi usare `Multiply`, `Screen`, ecc., per effetti creativi.

## Step 5: Insert the new graphics state into ExtGState (PDF transparency settings)

Assegna al nuovo stato un nome univoco (ad es. `GS0`). Aggiungerlo al dizionario ExtGState lo rende indirizzabile da qualsiasi stream di contenuto nella pagina.

```csharp
    // Add the new graphics state under a custom name
    extGStateDict.Add("GS0", newGraphicsState);

    // Store the updated ExtGState dictionary back into the page resources
    resourcesEditor["ExtGState"] = extGStateDict;
```

Qualsiasi stream di contenuto può ora fare riferimento a `/GS0` con l’operatore `gs` per applicare la trasparenza e il blend mode definiti.

## Step 6: Save the modified PDF (add extgstate entry pdf – save)

Infine, scrivi le modifiche in un nuovo file. Puoi sovrascrivere il file originale o mantenere entrambe le versioni per confronto.

```csharp
    // Save the updated PDF
    pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
}
```

### Expected result

Quando apri `output.pdf` in un visualizzatore PDF, qualsiasi operazione di disegno che utilizza lo stato grafico `/GS0` verrà renderizzata con un’opacità di riempimento del 50 % mantenendo l’opacità del tratto al 100 %. Se aggiungi un rettangolo con l’operatore `gs` in uno stream di contenuto, vedrai immediatamente l’effetto di trasparenza.

## Full working example

Copia‑incolla il codice qui sotto in un progetto console per vedere il flusso completo.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

class AddExtGStateExample
{
    static void Main()
    {
        // Step 1: Load the source PDF
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        using (var pdfDocument = new Document(pdfPath))
        {
            // Step 2: Get the first page and its resources dictionary editor
            var firstPage = pdfDocument.Pages[1];
            var resourcesEditor = new DictionaryEditor(firstPage.Resources);

            // Step 3: Access (or create) the ExtGState dictionary
            var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                                ?? new CosPdfDictionary(pdfDocument);

            // Step 4: Create a new graphics state dictionary
            var newGraphicsState = new CosPdfDictionary(pdfDocument);
            var graphicsStateEntries = new[]
            {
                new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
                new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
                new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
            };
            foreach (var entry in graphicsStateEntries)
                newGraphicsState.Add(entry);

            // Step 5: Add the new graphics state to ExtGState
            extGStateDict.Add("GS0", newGraphicsState);
            resourcesEditor["ExtGState"] = extGStateDict;

            // Step 6: Save the modified PDF
            pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
        }

        Console.WriteLine("ExtGState entry added successfully.");
    }
}
```

Esegui il programma, poi apri `output.pdf` per verificare che lo stato grafico sia stato aggiunto.

## Common variations and edge cases

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Multiple pages** | Loop through `pdfDocument.Pages` and repeat steps 2‑5 for each page that needs the new state. |
| **Different opacity values** | Change the numbers passed to `CosPdfNumber` (e.g., `0.2` for 20 % opacity). |
| **Custom blend mode** | Replace `"Normal"` with `"Multiply"`, `"Screen"`, or any PDF‑specified blend mode. |
| **Name conflict** | Check `extGStateDict.ContainsKey("GS0")` before adding, or use a different key such as `"GS1"`. |
| **Saving to a stream** | Call `pdfDocument.Save(outputStream)` instead of a file path when working in a web API. |

## Performance considerations

- **Memory usage:** Loading a large PDF fully into memory can be expensive. If you only need to modify a single page, consider using `PdfProcessor` (available in newer Aspose.Pdf versions) which works in a streaming fashion.
- **Thread safety:** `Document` instances are not thread‑safe. Create a separate `Document` per thread if you process many PDFs in parallel.

## Next steps

Ora che sai **how to add extgstate entry pdf**, puoi:

- Applicare il nuovo stato grafico agli stream di contenuto esistenti (operatore `gs /GS0`).  
- Combinare più stati grafici per effetti come ombre portate o soft mask.  
- Esplorare altre funzionalità di Aspose.Pdf for .NET come la compressione delle immagini, la gestione dei campi modulo e la conversione PDF/A.

Per approfondimenti, consulta la documentazione ufficiale di Aspose.Pdf su [graphics state objects](https://docs.aspose.com/pdf/net/graphics-state/) e la sezione 8.4.4 della specifica PDF per l’elenco completo delle chiavi supportate.

---

*Happy coding! If you encounter any issues, feel free to leave a comment or explore the Aspose community forums for additional tips.*

## What Should You Learn Next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Add custom ExtGState PDF with Aspose.PDF – step‑by‑step guide](/pdf/english/net/images-graphics/add-custom-extgstate-pdf-with-aspose-pdf-step-by-step-guide/)
- [Add graphics state to PDF using Aspose.PDF for .NET (C#)](/pdf/english/net/programming-with-operators/how-to-add-graphics-state-pdf-using-aspose-pdf-in-c/)
- [Add Transparency to PDF with Aspose PDF in C# – Step‑by‑Step Guide](/pdf/english/net/images-graphics/add-transparency-to-pdf-with-aspose-pdf-in-c-step-by-step-gu/)