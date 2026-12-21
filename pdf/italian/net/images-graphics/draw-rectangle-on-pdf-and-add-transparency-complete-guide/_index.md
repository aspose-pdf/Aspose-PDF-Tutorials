---
category: general
date: 2026-12-20
description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
  Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: it
lastmod: 2026-12-20
og_description: Disegnare un rettangolo su PDF con opacità del 50 % usando Aspose.Pdf
  per .NET. Questo tutorial mostra il codice esatto e spiega perché ogni chiamata
  è importante.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: disegna un rettangolo su PDF e aggiungi trasparenza – guida passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  headline: draw rectangle on pdf and add transparency – complete guide
  type: TechArticle
- description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  name: draw rectangle on pdf and add transparency – complete guide
  steps:
  - name: Load the document.
    text: Load the document.
  - name: Add an `ExtGState` with the desired opacity.
    text: Add an `ExtGState` with the desired opacity.
  - name: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
    text: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
  - name: Save the document.
    text: Save the document.
  type: HowTo
tags:
- PDF manipulation
- C#
- Aspose.Pdf
title: disegnare un rettangolo su PDF e aggiungere trasparenza – guida completa
url: /it/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# disegnare un rettangolo su PDF e aggiungere trasparenza – guida completa

Se hai bisogno di **disegnare un rettangolo su PDF** mentre **aggiungi trasparenza a PDF**, questa guida fornisce una soluzione pronta all'uso. Imparerai come caricare un PDF esistente, creare un oggetto `ExtGState` che definisce l'opacità e renderizzare un rettangolo giallo con trasparenza di riempimento al 50 % usando Aspose.Pdf per .NET.

Il tutorial copre tutto ciò di cui hai bisogno: i pacchetti NuGet richiesti, ogni riga di codice, perché lo stato grafico è importante e come evitare errori comuni come voci di risorsa mancanti o valori di opacità non validi. Alla fine avrai un esempio autonomo che potrai inserire in qualsiasi progetto C#.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 SDK o successivo (il codice funziona anche con .NET Framework 4.7+).  
* Visual Studio 2022 o qualsiasi IDE che supporti C#.  
* Una licenza Aspose.Pdf per .NET (la valutazione gratuita è sufficiente per i test).  
* Un file PDF chiamato `input.pdf` posizionato in una cartella a cui puoi fare riferimento dal tuo codice.

Non sono richieste librerie di terze parti aggiuntive.

## Disegnare un rettangolo su PDF – caricare il documento

Il primo passo è aprire il PDF di origine. L'uso di una dichiarazione `using` garantisce che il documento venga eliminato correttamente, evitando blocchi di file.

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

string pdfPath = @"YOUR_DIRECTORY\input.pdf";

using (Document doc = new Document(pdfPath))
{
    // All processing happens inside this block
}
```

*Perché è importante*: `Document` rappresenta l'intero file PDF in memoria. Aprirlo con un blocco `using` assicura che il handle del file venga rilasciato non appena terminiamo di salvare le modifiche.

## Aggiungere trasparenza a PDF – creare una voce ExtGState

La grafica PDF utilizza un dizionario **ExtGState** per memorizzare parametri dello stato grafico come l'opacità. Aspose.Pdf espone questo tramite la classe `ExtGState`, che aggiungi alle risorse della pagina.

```csharp
// Access the first page
Page page = doc.Pages[1];

// Ensure the ExtGState dictionary exists
if (!page.Resources.ExtGState.ContainsKey("GS0"))
{
    // Create a new graphics state with 50 % fill opacity
    ExtGState transparentState = new ExtGState
    {
        FillOpacity = 0.5,   // 0 = fully transparent, 1 = fully opaque
        StrokeOpacity = 1.0, // keep the border fully opaque
        BlendMode = BlendMode.Normal
    };

    // Add the state under the name GS0
    page.Resources.ExtGState["GS0"] = transparentState;
}
```

*Perché è importante*: la proprietà `FillOpacity` controlla quanto diventa trasparente l'interno di una forma. Impostandola a 0.5 il riempimento del rettangolo sarà trasparente al 50 %, che è il fulcro di **aggiungere trasparenza a PDF**.

### Consiglio pratico

Se hai bisogno della stessa opacità su più oggetti, riutilizza la stessa voce `GS0` invece di creare un nuovo `ExtGState`. Questo riduce le dimensioni del file e mantiene ordinato il dizionario delle risorse.

## Creare la grafica del rettangolo

Ora possiamo disegnare la forma. Associare il rettangolo allo stato grafico appena definito impostando la sua proprietà `GraphicsState`.

```csharp
// Define the rectangle dimensions (lower‑left x, lower‑left y, upper‑right x, upper‑right y)
Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
{
    FillColor = Color.Yellow,   // Visible color before transparency is applied
    Border = new BorderInfo(BorderSide.All, 1), // Optional thin border
    GraphicsState = "GS0"       // Use the opacity settings we added earlier
};

// Add the rectangle to the page's paragraphs collection
page.Paragraphs.Add(rect);
```

*Perché è importante*: impostando `GraphicsState = "GS0"` indichiamo al renderer PDF di usare i valori di opacità definiti in precedenza. Il rettangolo appare giallo, ma il riempimento rispetta la trasparenza al 50 %.

### Caso limite

Se il rettangolo appare completamente opaco, verifica che la voce `ExtGState` sia stata aggiunta correttamente a `page.Resources.ExtGState`. Alcuni PDF contengono più dizionari di risorse (ad es., per XObject); assicurati di modificare il dizionario appartenente alla pagina di destinazione.

## Salvare il PDF modificato

Infine, scrivi il documento aggiornato su disco.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Dopo aver eseguito il programma, apri `output.pdf`. Dovresti vedere un rettangolo giallo il cui interno è semi‑trasparente, consentendo la visualizzazione del contenuto sottostante.

## Esempio completo, eseguibile

Riunendo tutto, ecco un unico file che puoi compilare ed eseguire.

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class Program
{
    static void Main()
    {
        // Adjust these paths to your environment
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        string outputPath = @"YOUR_DIRECTORY\output.pdf";

        using (Document doc = new Document(pdfPath))
        {
            // -------------------------------------------------
            // Step 1: Load the first page
            // -------------------------------------------------
            Page page = doc.Pages[1];

            // -------------------------------------------------
            // Step 2: Ensure an ExtGState entry exists
            // -------------------------------------------------
            if (!page.Resources.ExtGState.ContainsKey("GS0"))
            {
                ExtGState transparentState = new ExtGState
                {
                    FillOpacity = 0.5,
                    StrokeOpacity = 1.0,
                    BlendMode = BlendMode.Normal
                };
                page.Resources.ExtGState["GS0"] = transparentState;
            }

            // -------------------------------------------------
            // Step 3: Define and draw the rectangle
            // -------------------------------------------------
            Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
            {
                FillColor = Color.Yellow,
                Border = new BorderInfo(BorderSide.All, 1),
                GraphicsState = "GS0"
            };
            page.Paragraphs.Add(rect);

            // -------------------------------------------------
            // Step 4: Save the modified PDF
            // -------------------------------------------------
            doc.Save(outputPath);
        }

        Console.WriteLine($"PDF saved to {outputPath}");
    }
}
```

**Output previsto**

L'esecuzione del programma crea `output.pdf`. Aprilo con qualsiasi visualizzatore PDF e vedrai un rettangolo giallo il cui interno è trasparente al 50 %, rivelando eventuali testi o immagini sottostanti.

## Conclusione

Ora sai come **disegnare un rettangolo su PDF** e **aggiungere trasparenza a PDF** usando Aspose.Pdf per .NET. I passaggi chiave sono:

1. Caricare il documento.  
2. Aggiungere un `ExtGState` con l'opacità desiderata.  
3. Creare una forma `Rectangle`, assegnare lo stato grafico e aggiungerla alla pagina.  
4. Salvare il documento.

Da qui puoi sperimentare con colori diversi, livelli di opacità o altre forme (ellissi, poligoni). Potresti anche esplorare la combinazione di più stati grafici per effetti di stratificazione complessi. Buon coding!

## Cosa dovresti imparare dopo?


I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}