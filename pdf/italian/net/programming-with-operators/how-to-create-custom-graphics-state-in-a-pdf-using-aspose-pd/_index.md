---
category: general
date: 2026-12-02
description: Scopri come creare uno stato grafico personalizzato in un PDF con Aspose.Pdf.
  La guida copre la modifica di ExtGState, le impostazioni di trasparenza e il salvataggio
  del documento modificato.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: it
lastmod: 2026-12-02
og_description: Crea uno stato grafico personalizzato in un PDF con Aspose.Pdf. Questo
  tutorial mostra come modificare il dizionario ExtGState, impostare la trasparenza
  e salvare il risultato.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Crea uno stato grafico personalizzato in PDF – guida passo passo Aspose.Pdf
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Learn how to create custom graphics state in a PDF with Aspose.Pdf.
    The guide covers ExtGState editing, transparency settings, and saving the modified
    document.
  headline: How to create custom graphics state in a PDF using Aspose.Pdf
  type: TechArticle
tags:
- Aspose.Pdf
- PDF manipulation
- C#
- Graphics state
title: Come creare uno stato grafico personalizzato in un PDF usando Aspose.Pdf
url: /it/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare uno stato grafico personalizzato in un PDF usando Aspose.Pdf

Se hai bisogno di **creare uno stato grafico personalizzato** in un PDF, questo tutorial mostra l’intero processo con Aspose.Pdf per .NET. Vedrai come modificare il dizionario delle risorse della pagina, definire i parametri di trasparenza e modalità di fusione, e scrivere il file aggiornato su disco.

Lavorare con lo stato grafico ti consente di controllare l’opacità del tratto, l’opacità di riempimento e le operazioni di fusione per ciascun oggetto. L’esempio qui sotto modifica la prima pagina di un PDF esistente, aggiunge una nuova voce ExtGState denominata `GS0` e salva il risultato come `output.pdf`. Non sono necessari strumenti esterni oltre alla libreria Aspose.Pdf.

Imparerai anche a:

* Accedere al **dizionario ExtGState** delle risorse di una pagina.
* Costruire un **dizionario di stato grafico PDF** con le chiavi `CA`, `ca` e `BM`.
* Applicare lo stato personalizzato in un flusso di contenuti (passo opzionale mostrato per completezza).

Il tutorial presuppone che tu abbia un ambiente di sviluppo .NET di base e un riferimento al pacchetto NuGet Aspose.Pdf.

## Prerequisiti

* .NET 6.0 o successivo (il codice funziona anche con .NET Framework 4.6+).
* Aspose.Pdf per .NET (installalo tramite `dotnet add package Aspose.Pdf`).
* Un file PDF di input situato in `YOUR_DIRECTORY/input.pdf`.

## Passo 1: Caricare il documento PDF

La prima operazione apre il PDF di origine all’interno di un blocco `using` in modo che il handle del file venga rilasciato automaticamente.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Text;
using Aspose.Pdf.Operators;
using Aspose.Pdf.COS;

using (var pdfDocument = new Document("YOUR_DIRECTORY/input.pdf"))
{
    // The document is now loaded and ready for manipulation.
```

**Perché è importante:** Il caricamento del documento crea una rappresentazione in memoria che espone pagine, risorse e oggetti COS a basso livello necessari per la modifica dello stato grafico.

## Passo 2: Recuperare la prima pagina e il suo dizionario delle risorse

Una pagina PDF memorizza le proprie risorse (font, immagini, stati grafici, ecc.) in un dizionario allegato all’oggetto pagina.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Spiegazione:** `DictionaryEditor` fornisce un comodo accesso basato su indice al dizionario COS sottostante. La proprietà `Resources` contiene voci come `Font`, `XObject` e `ExtGState`.

## Passo 3: Accedere (o creare) la voce ExtGState

La chiave `ExtGState` potrebbe già esistere. Se non esiste, Aspose.Pdf crea per te un dizionario vuoto.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Perché questo passo è necessario:** Il **dizionario ExtGState** è dove vivono gli oggetti di stato grafico personalizzati. Ogni voce viene poi referenziata per nome (ad es., `GS0`) all’interno dei flussi di contenuto.

## Passo 4: Costruire un nuovo dizionario di stato grafico

Un dizionario di stato grafico contiene parametri che influenzano il rendering. In questo esempio impostiamo:

* `CA` – opacità del tratto (1 = completamente opaco).
* `ca` – opacità di riempimento (0.5 = 50 % trasparente).
* `BM` – modalità di fusione (`Normal`).

```csharp
    // Step 4: Create a new graphics state dictionary with desired parameters
    var customGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
    };

    foreach (var entry in graphicsStateEntries)
        customGraphicsState.Add(entry);
```

**Approfondimento:** Le chiavi seguono la specifica PDF (§8.4.5). `CA` e `ca` controllano la costante alfa per le operazioni di tracciamento e non‑tracciamento, rispettivamente. `BM` seleziona la modalità di fusione usata durante il disegno.

## Passo 5: Inserire lo stato grafico personalizzato con un nome univoco

Puoi scegliere qualsiasi nome che non confligga con le voci esistenti. Qui usiamo `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Risultato:** Il dizionario delle risorse della pagina ora contiene una voce `/GS0` che può essere referenziata con l’operatore `gs` all’interno di qualsiasi flusso di contenuto.

## Passo opzionale 6: Applicare lo stato grafico personalizzato a un’operazione di disegno

Se vuoi vedere immediatamente l’effetto, aggiungi un semplice rettangolo che utilizza il nuovo stato.

```csharp
    // Optional: draw a semi‑transparent rectangle using the custom graphics state
    var pageContent = new Operator[] {
        new SetExtGraphicsState("GS0"),          // Activate GS0
        new SetFillColor(new ColorDeviceRGB(1,0,0)), // Red fill
        new Rectangle(100, 500, 200, 100),       // x, y, width, height
        new Fill()
    };
    firstPage.Contents.AddRange(pageContent);
```

**Spiegazione:** `SetExtGraphicsState` inserisce l’operatore `gs` con il nome `GS0`. Il rettangolo successivo viene riempito con un’opacità del 50 % a causa del valore `ca` che abbiamo definito.

## Passo 7: Salvare il PDF modificato

Infine, scrivi il documento aggiornato in un nuovo file.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Quando apri `output.pdf` in un visualizzatore PDF, qualsiasi contenuto disegnato con `GS0` apparirà con la trasparenza e la modalità di fusione specificate.

### Output previsto

* Il file `output.pdf` contiene le pagine originali più, se hai eseguito il passo opzionale, un rettangolo rosso renderizzato al 50 % di opacità.
* Il dizionario delle risorse della pagina ora include una voce simile a:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Ciò conferma che lo **stato grafico personalizzato** è stato aggiunto con successo.

## Domande comuni e casi particolari

| Domanda | Risposta |
|----------|--------|
| **E se la pagina non ha una voce ExtGState?** | `DictionaryEditor["ExtGState"]` crea automaticamente un dizionario vuoto, quindi puoi aggiungere voci in sicurezza senza un controllo preliminare. |
| **Posso riutilizzare lo stesso stato grafico su più pagine?** | Sì. Crea il dizionario una volta e aggiungi un riferimento al dizionario `/ExtGState` di ciascuna pagina, oppure aggiungi la stessa voce alle risorse di ogni pagina. |
| **Devo chiudere manualmente il documento?** | L’istruzione `using` elimina l’oggetto `Document`, che flusha tutte le modifiche e rilascia i handle dei file. |
| **Quali modalità di fusione sono supportate?** | PDF 1.4+ definisce `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` e `Luminosity`. Usa uno di questi nomi come valore per la chiave `BM`. |
| **In che modo questo differisce dall’uso dell’API di alto livello?** | L’API di alto livello (ad es., `PdfPage.AddImage`) astrae lo stato grafico. Modificare il dizionario COS ti dà un controllo più fine sui parametri di rendering che l’API di alto livello non espone. |

## Riepilogo

Ora sai come **creare uno stato grafico personalizzato** in un PDF con Aspose.Pdf, modificare il dizionario ExtGState, definire parametri di opacità e modalità di fusione, e persistere le modifiche. Questa tecnica consente effetti di rendering avanzati come sovrapposizioni trasparenti, operazioni di fusione personalizzate e controllo grafico per oggetto.

## Prossimi passi

* Esplora altre chiavi di stato grafico come `LW` (larghezza linea) o `LC` (cap line) per personalizzare ulteriormente i tratti. *(parola chiave secondaria: Aspose.Pdf ExtGState editing)*
* Combina più stati personalizzati per costruire una libreria di profili di rendering riutilizzabili. *(parola chiave secondaria: PDF graphics state dictionary)*
* Usa l’operatore `SetExtGraphicsState` in combinazione con il rendering del testo per ottenere effetti di filigrana con opacità controllata. *(parola chiave secondaria: PDF transparency settings)*
* Consulta la documentazione di Aspose.Pdf sulla **manipolazione a basso livello del COS** per approfondire gli internals dei PDF. *(parola chiave secondaria: modify PDF resources dictionary)*

Sentiti libero di adattare il codice per documenti multi‑pagina, valori di opacità diversi o modalità di fusione alternative. La sperimentazione rivelerà tutto il potenziale degli stati grafici personalizzati nei tuoi flussi di lavoro PDF.

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell’API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}