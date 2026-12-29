---
category: document-processing
date: 2026-12-28
description: Leer hoe u de vulopaciteit in een PDF kunt wijzigen met Aspose.PDF, gewijzigde
  PDF‑bestanden kunt opslaan en een mengmodus kunt toepassen voor aangepaste transparantie.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: nl
lastmod: 2026-12-28
og_description: Verander de vulopaciteit in een PDF, sla de gewijzigde PDF op en pas
  de mengmodus toe met Aspose.PDF. Volg dit volledige voorbeeld om de transparantie
  van PDF's te regelen.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Vulopaciteit wijzigen in een PDF met Aspose.PDF – stapsgewijze handleiding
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
title: Hoe de vulopaciteit in een PDF te wijzigen met Aspose.PDF
url: /nl/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe vulopaciteit wijzigen in een PDF met Aspose.PDF

Als je de **vulopaciteit** in een bestaande PDF wilt **wijzigen**, biedt deze gids een volledige, uitvoerbare oplossing. Je leert hoe je de vulopaciteit aanpast, een blend‑mode toepast en **aangepaste PDF**‑bestanden opslaat met de Aspose.PDF‑bibliotheek voor .NET.

Het wijzigen van vulopaciteit is een veelvoorkomende behoefte wanneer je watermerken, overlay‑graphics of subtiele schaduwen wilt maken. De onderstaande stappen behandelen alles, van projectopzet tot verificatie van de resulterende PDF.

## Vereisten

Zorg ervoor dat je het volgende hebt:

* .NET 6.0 SDK of later geïnstalleerd  
* Visual Studio 2022 (of een andere C#‑IDE)  
* Een Aspose.PDF voor .NET‑licentie of een gratis evaluatiesleutel  
* Een PDF‑bestand met de naam `input.pdf` in een map die je vanuit code kunt refereren  

Deze vereisten zijn minimaal; de code werkt op Windows, macOS en Linux omdat Aspose.PDF platform‑onafhankelijk is.

## Stap 1: Maak een nieuw C#‑consoleproject

Open een terminal of de Visual Studio‑opdrachtprompt en voer uit:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Het `dotnet add package`‑commando haalt de nieuwste stabiele Aspose.PDF‑versie op, die de graphics‑state‑dictionary ondersteunt die nodig is om **PDF‑transparantie te wijzigen**.

## Stap 2: Laad het PDF‑document

Vervang `YOUR_DIRECTORY/` door het absolute of relatieve pad dat `input.pdf` bevat.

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

Het laden van het document binnen een `using`‑blok garandeert dat alle bestands‑handles automatisch worden vrijgegeven nadat de bewerking is voltooid.

## Stap 3: Maak een graphics‑state‑object met de gewenste opaciteit

Aspose.PDF biedt de `GraphicsState`‑klasse, die direct overeenkomt met de PDF **ExtGState**‑dictionary. Je kunt vulopaciteit (`FillOpacity`), lijnopaciteit (`StrokeOpacity`) en blend‑mode (`BlendMode`) op dit object instellen.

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

* `FillOpacity` bepaalt de opaciteit van gevulde paden – dit is de **wijzig vulopaciteit** die je wilt.  
* `StrokeOpacity` bepaalt de opaciteit van getekende paden.  
* `BlendMode` laat je een aangepaste blend‑mode toepassen; `Normal` is de standaard, maar je kunt deze vervangen door elke PDF‑standaardnaam zoals `Multiply` of `Overlay`.

### Pro‑tip
Als je meerdere opaciteitsinstellingen nodig hebt, maak dan extra items (`GS1`, `GS2`, …) en verwijs naar de juiste sleutel in de content‑stream.

## Stap 4: Gebruik de graphics‑state in een content‑stream (optioneel)

Om het effect direct te zien, kun je een half‑transparante rechthoek tekenen die de nieuwe graphics‑state gebruikt. De `ContentStream`‑klasse laat je low‑level PDF‑operatoren bouwen.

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

Als je alleen bestaande objecten wilt aanpassen, kun je de originele content‑stream bewerken in plaats van een nieuwe toe te voegen. Die aanpak is geavanceerder en wordt behandeld in de **Aspose PDF‑voorbeeld**‑sectie hieronder.

## Stap 5: Sla de aangepaste PDF op

Schrijf tenslotte het bijgewerkte document naar een nieuw bestand:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

De `Save`‑methode overschrijft elk bestaand bestand met dezelfde naam, dus je kunt ook de originele bestandsnaam gebruiken als je de bron wilt vervangen.

### Verwachte output

Het uitvoeren van het programma geeft een bevestigingsregel weer:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Het openen van `output.pdf` toont de originele pagina plus een half‑transparante blauwe rechthoek (als je de optionele content‑stream hebt toegevoegd). De vulopaciteit van de rechthoek is 50 %, wat aantoont dat de **wijzig vulopaciteit**‑operatie geslaagd is.

## Volledige broncode – een compleet **Aspose PDF‑voorbeeld**

Kopieer de volgende code naar je `Program.cs`‑bestand, pas het pad `pdfDir` aan en voer het uit zonder verdere wijzigingen.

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

Het uitvoeren van dit programma produceert een `output.pdf` die dezelfde pagina's bevat als `input.pdf` plus de transparantie‑aanpassingen die je hebt gedefinieerd.

## Veelgestelde vragen en afhandeling van randgevallen

### Hoe verschilt dit van het gebruik van `PdfCanvas`?

`PdfCanvas` biedt high‑level tekenmethoden maar abstraheert de low‑level graphics‑state‑dictionary. Direct `ExtGState` bewerken (zoals hier getoond) geeft je fijnmazige controle over **pdf‑transparantie wijzigen** voor elke bestaande inhoud, niet alleen voor nieuw getekende objecten.

### Wat als de PDF al een `ExtGState`‑item met de naam `GS0` bevat?

Het toewijzen van een nieuw item met dezelfde sleutel overschrijft de vorige definitie. Als je het origineel wilt behouden, kies dan een andere sleutel (bijv. `GS1`) en verwijs naar die sleutel in je content‑stream.

### Kan ik de opaciteit alleen voor een subset van objecten op de pagina wijzigen?

Ja. Plaats `q` (save graphics state) vóór de objecten die je wilt beïnvloeden, pas `GS0 gs` toe, teken de objecten, en sluit af met `Q` (restore graphics state). Dit beperkt de opaciteitswijziging tot de geselecteerde tekenopdrachten.

### Is de `GraphicsState`‑klasse beschikbaar in alle Aspose.PDF‑versies?

`GraphicsState` maakt deel uit van Aspose.PDF voor .NET sinds versie 21.12. Als je een oudere versie gebruikt, upgrade dan naar het nieuwste pakket om toegang te krijgen tot de hierboven getoonde eigenschappen.

## Conclusie

Je weet nu hoe je **vulopaciteit** in een PDF kunt **wijzigen** met Aspose.PDF, hoe je een **blend‑mode** kunt **toepassen**, en hoe je **aangepaste PDF**‑bestanden veilig kunt **opslaan**. Het voorbeeld toont zowel low‑level manipulatie van de graphics‑state‑dictionary als een optionele content‑stream‑toevoeging om het effect te visualiseren.

Verken vervolgens gerelateerde onderwerpen zoals **lijnopaciteit wijzigen**, **afbeeldingswatermerken met transparantie toevoegen**, of **batch‑verwerking van meerdere PDF‑bestanden**. Elk van deze bouwt voort op dezelfde `GraphicsState`‑fundamenten die je nu beheerst. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [PDF‑opaciteit wijzigen met Aspose.PDF – Complete C#‑gids](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Hoe PDF‑transparantie wijzigen in C# met Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Hoe stempelposities wijzigen in PDF’s met Aspose.PDF .NET | Formulieren & Annotaties](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}