---
category: document-processing
date: 2026-12-28
description: Scopri come modificare l'opacità di riempimento in un PDF usando Aspose.PDF,
  salvare i file PDF modificati e applicare la modalità di fusione per una trasparenza
  personalizzata.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: it
lastmod: 2026-12-28
og_description: Modifica l'opacità di riempimento in un PDF, salva il PDF modificato
  e applica la modalità di fusione usando Aspose.PDF. Segui questo esempio completo
  per controllare la trasparenza del PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Modifica l'opacità di riempimento in un PDF con Aspose.PDF – guida passo
  passo
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  headline: How to change fill opacity in a PDF with Aspose.PDF
  type: TechArticle
- description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  name: How to change fill opacity in a PDF with Aspose.PDF
  steps:
  - name: Pro tip
    text: If you need multiple opacity settings, create additional entries (`GS1`,
      `GS2`, …) and reference the appropriate key in the content stream.
  - name: Expected output
    text: 'Running the program prints a confirmation line:'
  - name: How does this differ from using `PdfCanvas`?
    text: '`PdfCanvas` offers high‑level drawing methods but abstracts away the low‑level
      graphics‑state dictionary. Editing `ExtGState` directly (as shown) gives you
      fine‑grained control over **change pdf transparency** for any existing content,
      not just newly drawn objects.'
  - name: What if the PDF already contains an `ExtGState` entry named `GS0`?
    text: Assigning a new entry with the same key overwrites the previous definition.
      If you want to preserve the original, choose a different key (e.g., `GS1`) and
      reference that key in your content stream.
  - name: Can I change opacity for only a subset of objects on the page?
    text: Yes. Insert `q` (save graphics state) before the objects you want to affect,
      apply `GS0 gs`, draw the objects, then `Q` (restore graphics state). This isolates
      the opacity change to the selected drawing commands.
  - name: Is the `GraphicsState` class available in all Aspose.PDF versions?
    text: '`GraphicsState` has been part of Aspose.PDF for .NET since version 21.12.
      If you are using an older version, upgrade to the latest package to access the
      properties shown above.'
  type: HowTo
tags:
- Aspose.PDF
- C#
- PDF manipulation
title: Come modificare l'opacità di riempimento in un PDF con Aspose.PDF
url: /it/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come modificare l'opacità di riempimento in un PDF con Aspose.PDF

Se hai bisogno di **modificare l'opacità di riempimento** in un PDF esistente, questa guida fornisce una soluzione completa e eseguibile. Imparerai come regolare l'opacità di riempimento, applicare una modalità di fusione e **salvare PDF modificati** utilizzando la libreria Aspose.PDF per .NET.

Modificare l'opacità di riempimento è una necessità comune quando si desidera creare filigrane, sovrapporre grafiche o aggiungere ombreggiature sottili. I passaggi seguenti coprono tutto, dalla configurazione del progetto alla verifica del PDF risultante.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 SDK o versioni successive installate  
* Visual Studio 2022 (o qualsiasi IDE C#)  
* Una licenza Aspose.PDF per .NET o una chiave di valutazione gratuita  
* Un file PDF denominato `input.pdf` posizionato in una cartella a cui puoi fare riferimento dal codice  

Questi requisiti sono minimi; il codice funziona su Windows, macOS e Linux perché Aspose.PDF è indipendente dalla piattaforma.

## Passo 1: Crea un nuovo progetto console C#

Apri un terminale o il prompt dei comandi di Visual Studio e esegui:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Il comando `dotnet add package` scarica l'ultima versione stabile di Aspose.PDF, che supporta il dizionario graphics‑state necessario per **modificare la trasparenza del PDF**.

## Passo 2: Carica il documento PDF

Sostituisci `YOUR_DIRECTORY/` con il percorso assoluto o relativo che contiene `input.pdf`.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Subsequent steps are placed inside this using block
        }
    }
}
```

Caricare il documento all'interno di un blocco `using` garantisce che tutti i handle dei file vengano rilasciati automaticamente al termine dell'operazione.

## Passo 3: Crea un oggetto graphics‑state con l'opacità desiderata

Aspose.PDF espone la classe `GraphicsState`, che mappa direttamente al dizionario PDF **ExtGState**. Puoi impostare l'opacità di riempimento (`FillOpacity`), l'opacità del contorno (`StrokeOpacity`) e la modalità di fusione (`BlendMode`) su questo oggetto.

```csharp
// Inside the using block
Page firstPage = pdfDocument.Pages[1];

// Define a new graphics state
var gs = new GraphicsState
{
    FillOpacity = 0.5,          // 50 % transparent fill
    StrokeOpacity = 1.0,        // Fully opaque stroke
    BlendMode = BlendMode.Normal // Standard blend mode; change to Multiply, Screen, etc.
};

// Add the graphics state to the page's resources dictionary
firstPage.Resources.ExtGState["GS0"] = gs;
```

* `FillOpacity` controlla l'opacità dei percorsi riempiti – questa è la **modifica dell'opacità di riempimento** che hai richiesto.  
* `StrokeOpacity` controlla l'opacità dei percorsi con contorno.  
* `BlendMode` ti consente di applicare una modalità di fusione personalizzata; `Normal` è il valore predefinito, ma puoi sostituirla con qualsiasi nome standard PDF come `Multiply` o `Overlay`.

### Consiglio professionale
Se hai bisogno di più impostazioni di opacità, crea voci aggiuntive (`GS1`, `GS2`, …) e fai riferimento alla chiave appropriata nel flusso di contenuto.

## Passo 4: Usa lo stato grafico in un flusso di contenuto (opzionale)

Per vedere immediatamente l'effetto, puoi disegnare un rettangolo semi‑trasparente che utilizza il nuovo graphics state. La classe `ContentStream` ti permette di costruire operatori PDF a basso livello.

```csharp
// Build a content stream that uses the new graphics state
var cs = new ContentStream(pdfDocument);

// Save the current graphics state
cs.Operators.Add(new Operator("q"));

// Set the custom graphics state (GS0)
cs.Operators.Add(new Operator("GS0 gs"));

// Set fill color (RGB) – a soft blue
cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));

// Define a rectangle (x y width height)
cs.Operators.Add(new Operator("100 500 200 100 re"));

// Fill the rectangle using the current graphics state
cs.Operators.Add(new Operator("f"));

// Restore the previous graphics state
cs.Operators.Add(new Operator("Q"));

// Attach the content stream to the first page
firstPage.Contents.Add(cs);
```

Se devi modificare solo gli oggetti esistenti, puoi modificare il flusso di contenuto originale invece di aggiungerne uno nuovo. Questo approccio è più avanzato ed è trattato nella sezione **esempio Aspose PDF** più sotto.

## Passo 5: Salva il PDF modificato

Infine, scrivi il documento aggiornato in un nuovo file:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Il metodo `Save` sovrascrive qualsiasi file esistente con lo stesso nome, quindi puoi anche usare il nome originale se desideri sostituire la sorgente.

### Output previsto

L'esecuzione del programma stampa una riga di conferma:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Aprendo `output.pdf` vedrai la pagina originale più un rettangolo blu semi‑trasparente (se hai aggiunto il flusso di contenuto opzionale). L'opacità di riempimento del rettangolo è del 50 %, dimostrando che l'operazione di **modifica dell'opacità di riempimento** è riuscita.

## Codice sorgente completo – un **esempio completo di Aspose PDF**

Copia il codice seguente nel tuo file `Program.cs`, regola il percorso `pdfDir` e eseguilo senza ulteriori modifiche.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;

class Program
{
    static void Main()
    {
        // Step 1: Define the directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Step 2: Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Step 3: Get the first page and create a graphics‑state object
            Page firstPage = pdfDocument.Pages[1];
            var gs = new GraphicsState
            {
                FillOpacity = 0.5,          // 50 % fill opacity
                StrokeOpacity = 1.0,        // Fully opaque stroke
                BlendMode = BlendMode.Normal
            };
            firstPage.Resources.ExtGState["GS0"] = gs;

            // Step 4: (Optional) draw a rectangle that uses the new graphics state
            var cs = new ContentStream(pdfDocument);
            cs.Operators.Add(new Operator("q"));
            cs.Operators.Add(new Operator("GS0 gs"));
            cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));
            cs.Operators.Add(new Operator("100 500 200 100 re"));
            cs.Operators.Add(new Operator("f"));
            cs.Operators.Add(new Operator("Q"));
            firstPage.Contents.Add(cs);

            // Step 5: Save the updated PDF
            pdfDocument.Save(pdfDir + "output.pdf");
            Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
        }
    }
}
```

L'esecuzione di questo programma produce un `output.pdf` che contiene le stesse pagine di `input.pdf` più le modifiche di trasparenza che hai definito.

## Domande comuni e gestione dei casi limite

### In che modo questo differisce dall'uso di `PdfCanvas`?

`PdfCanvas` offre metodi di disegno di alto livello ma astrae il dizionario graphics‑state a basso livello. Modificare direttamente `ExtGState` (come mostrato) ti dà un controllo fine sulla **modifica della trasparenza del PDF** per qualsiasi contenuto esistente, non solo per gli oggetti appena disegnati.

### Cosa succede se il PDF contiene già una voce `ExtGState` denominata `GS0`?

Assegnare una nuova voce con la stessa chiave sovrascrive la definizione precedente. Se vuoi preservare l'originale, scegli una chiave diversa (ad es., `GS1`) e fai riferimento a quella chiave nel tuo flusso di contenuto.

### Posso modificare l'opacità solo per un sottoinsieme di oggetti nella pagina?

Sì. Inserisci `q` (salva lo stato grafico) prima degli oggetti che vuoi influenzare, applica `GS0 gs`, disegna gli oggetti, quindi `Q` (ripristina lo stato grafico). Questo isola la modifica di opacità ai comandi di disegno selezionati.

### La classe `GraphicsState` è disponibile in tutte le versioni di Aspose.PDF?

`GraphicsState` fa parte di Aspose.PDF per .NET dalla versione 21.12. Se stai usando una versione più vecchia, aggiorna al pacchetto più recente per accedere alle proprietà mostrate sopra.

## Conclusione

Ora sai come **modificare l'opacità di riempimento** in un PDF con Aspose.PDF, come **applicare una modalità di fusione** e come **salvare PDF modificati** in modo sicuro. L'esempio dimostra sia la manipolazione a basso livello del dizionario graphics‑state sia l'aggiunta opzionale di un flusso di contenuto per visualizzare l'effetto.

Successivamente, esplora argomenti correlati come **modifica dell'opacità del contorno**, **aggiunta di filigrane immagine con trasparenza** o **elaborazione batch di più PDF**. Ognuno di questi si basa sugli stessi fondamenti di `GraphicsState` che hai appena padroneggiato. Buon coding!

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Modifica l'opacità del PDF con Aspose.PDF – Guida completa C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Come modificare la trasparenza del PDF in C# usando Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Come cambiare le posizioni dei timbri nei PDF usando Aspose.PDF .NET | Moduli e Annotazioni](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}