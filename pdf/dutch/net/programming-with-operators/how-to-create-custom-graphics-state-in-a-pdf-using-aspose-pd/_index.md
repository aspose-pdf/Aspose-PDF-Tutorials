---
category: general
date: 2026-12-02
description: Leer hoe u een aangepaste grafische toestand in een PDF kunt maken met
  Aspose.Pdf. De gids behandelt het bewerken van ExtGState, transparantie-instellingen
  en het opslaan van het gewijzigde document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: nl
lastmod: 2026-12-02
og_description: Maak een aangepaste grafische toestand in een PDF met Aspose.Pdf.
  Deze tutorial laat zien hoe je de ExtGState-dictionary bewerkt, transparantie instelt
  en het resultaat opslaat.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Maak een aangepaste grafische toestand in PDF – stap‑voor‑stap Aspose.Pdf‑gids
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
title: Hoe maak je een aangepaste grafische toestand in een PDF met Aspose.Pdf
url: /nl/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een aangepaste graphics state te maken in een PDF met Aspose.Pdf

Als u een **custom graphics state** in een PDF moet **maken**, laat deze tutorial het volledige proces zien met Aspose.Pdf voor .NET. U ziet hoe u het resource‑dictionary van de pagina bewerkt, transparantie‑ en blend‑mode‑parameters definieert, en het bijgewerkte bestand terug naar schijf schrijft.

Werken met graphics state stelt u in staat de opacity van strokes, de opacity van fills en blend‑operaties per object te regelen. Het voorbeeld hieronder wijzigt de eerste pagina van een bestaande PDF, voegt een nieuwe ExtGState‑entry toe met de naam `GS0`, en slaat het resultaat op als `output.pdf`. Er zijn geen externe tools nodig buiten de Aspose.Pdf‑bibliotheek.

U leert ook hoe u:

* De **ExtGState dictionary** van de resources van een pagina kunt benaderen.
* Een **PDF graphics state dictionary** kunt bouwen met de sleutels `CA`, `ca` en `BM`.
* De aangepaste state later in een content‑stream kunt toepassen (optionele stap ter volledigheid).

De tutorial gaat ervan uit dat u een basis .NET‑ontwikkelomgeving hebt en een referentie naar het Aspose.Pdf NuGet‑pakket.

## Vereisten

* .NET 6.0 of later (de code werkt ook met .NET Framework 4.6+).
* Aspose.Pdf for .NET (installeren via `dotnet add package Aspose.Pdf`).
* Een invoer‑PDF‑bestand op `YOUR_DIRECTORY/input.pdf`.

## Stap 1: Laad het PDF‑document

De eerste bewerking opent de bron‑PDF binnen een `using`‑blok zodat de bestands‑handle automatisch wordt vrijgegeven.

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

**Waarom dit belangrijk is:** Het laden van het document creëert een in‑memory representatie die pagina’s, resources en low‑level COS‑objecten blootlegt die nodig zijn voor het bewerken van graphics state.

## Stap 2: Haal de eerste pagina en het resource‑dictionary op

Een PDF‑pagina slaat zijn resources (fonts, images, graphics states, enz.) op in een dictionary die aan het paginapunt is gekoppeld.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Uitleg:** `DictionaryEditor` biedt gemakkelijke index‑gebaseerde toegang tot de onderliggende COS‑dictionary. De eigenschap `Resources` bevat items zoals `Font`, `XObject` en `ExtGState`.

## Stap 3: Benader (of maak) de ExtGState‑entry

De sleutel `ExtGState` kan al bestaan. Als dat niet het geval is, maakt Aspose.Pdf automatisch een lege dictionary voor u aan.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Waarom deze stap vereist is:** De **ExtGState dictionary** is waar custom graphics state‑objecten worden bewaard. Elke entry wordt later door naam (bijv. `GS0`) in content‑streams gerefereerd.

## Stap 4: Bouw een nieuw graphics state‑dictionary

Een graphics state‑dictionary bevat parameters die de weergave beïnvloeden. In dit voorbeeld stellen we in:

* `CA` – stroke opacity (1 = volledig ondoorzichtig).
* `ca` – fill opacity (0.5 = 50 % transparant).
* `BM` – blend mode (`Normal`).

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

**Inzicht:** De sleutels volgen de PDF‑specificatie (§8.4.5). `CA` en `ca` regelen de alfa‑constante voor respectievelijk stroken en niet‑stroken operaties. `BM` selecteert de blend‑mode die bij het tekenen wordt gebruikt.

## Stap 5: Voeg de custom graphics state toe onder een unieke naam

U kunt elke naam kiezen die niet conflicteert met bestaande entries. Hier gebruiken we `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Resultaat:** Het resource‑dictionary van de pagina bevat nu een entry `/GS0` die met de `gs`‑operator in elke content‑stream kan worden aangeroepen.

## Optionele stap 6: Pas de custom graphics state toe op een tekenoperatie

Als u het effect meteen wilt zien, voeg dan een eenvoudige rechthoek toe die de nieuwe state gebruikt.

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

**Uitleg:** `SetExtGraphicsState` voegt de `gs`‑operator toe met de naam `GS0`. De daaropvolgende rechthoek wordt gevuld met 50 % opacity vanwege de `ca`‑waarde die we hebben gedefinieerd.

## Stap 7: Sla de gewijzigde PDF op

Schrijf tenslotte het bijgewerkte document naar een nieuw bestand.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Wanneer u `output.pdf` opent in een PDF‑viewer, zal alle inhoud die met `GS0` is getekend verschijnen met de opgegeven transparantie en blend‑mode.

### Verwachte output

* Het bestand `output.pdf` bevat de originele pagina’s plus, als u de optionele stap hebt uitgevoerd, een rode rechthoek die wordt gerenderd met 50 % opacity.
* Het resource‑dictionary van de pagina bevat nu een entry die lijkt op:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Dit bevestigt dat de **custom graphics state** succesvol is toegevoegd.

## Veelgestelde vragen en randgevallen

| Vraag | Antwoord |
|----------|--------|
| **Wat als de pagina geen ExtGState‑entry heeft?** | `DictionaryEditor["ExtGState"]` maakt automatisch een lege dictionary, zodat u veilig entries kunt toevoegen zonder vooraf te controleren. |
| **Kan ik dezelfde graphics state op meerdere pagina’s hergebruiken?** | Ja. Maak de dictionary één keer aan en voeg een referentie toe aan het `/ExtGState`‑dictionary van elke pagina, of voeg dezelfde entry toe aan de resources van elke pagina. |
| **Moet ik het document handmatig sluiten?** | De `using`‑statement vernietigt het `Document`‑object, wat alle wijzigingen doorvoert en bestands‑handles vrijgeeft. |
| **Welke blend‑modes worden ondersteund?** | PDF 1.4+ definieert `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` en `Luminosity`. Gebruik een van deze namen als waarde voor de `BM`‑key. |
| **Hoe verschilt dit van het gebruik van de high‑level API?** | De high‑level API (bijv. `PdfPage.AddImage`) abstraheert graphics state. Het bewerken van de COS‑dictionary geeft u fijnmazige controle over render‑parameters die de high‑level API niet blootlegt. |

## Samenvatting

U weet nu hoe u een **custom graphics state** in een PDF kunt **maken** met Aspose.Pdf, het ExtGState‑dictionary kunt bewerken, opacity‑ en blend‑mode‑parameters kunt definiëren, en de wijzigingen kunt opslaan. Deze techniek maakt geavanceerde render‑effecten mogelijk, zoals transparante overlays, aangepaste blend‑operaties en per‑object graphics‑controle.

## Volgende stappen

* Verken andere graphics state‑keys zoals `LW` (line width) of `LC` (line cap) om strokes verder aan te passen. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Combineer meerdere custom states om een bibliotheek van herbruikbare render‑profielen op te bouwen. *(secondary keyword: PDF graphics state dictionary)*
* Gebruik de `SetExtGraphicsState`‑operator in combinatie met tekstrendering om watermerk‑effecten te bereiken met gecontroleerde opacity. *(secondary keyword: PDF transparency settings)*
* Bekijk de Aspose.Pdf‑documentatie over **low‑level COS manipulation** voor diepere inzichten in PDF‑internals. *(secondary keyword: modify PDF resources dictionary)*

Voel u vrij om de code aan te passen voor documenten met meerdere pagina’s, andere opacity‑waarden, of alternatieve blend‑modes. Experimenteren zal het volledige potentieel van custom graphics states in uw PDF‑workflows onthullen.

## Wat moet u hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om u te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in uw eigen projecten te verkennen.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}