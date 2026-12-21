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
language: nl
lastmod: 2026-12-20
og_description: Teken een rechthoek op een PDF met 50 % doorzichtigheid met Aspose.Pdf
  voor .NET. Deze tutorial toont de exacte code en legt uit waarom elke aanroep van
  belang is.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: rechthoek tekenen op pdf en transparantie toevoegen – stapsgewijze handleiding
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
title: rechthoek tekenen op pdf en transparantie toevoegen – volledige gids
url: /nl/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# rechthoek tekenen op pdf en transparantie toevoegen – volledige gids

Als je een **rechthoek op pdf wilt tekenen** terwijl je **transparantie aan pdf toevoegt**, biedt deze gids een kant‑klaar werkende oplossing. Je leert hoe je een bestaande PDF laadt, een `ExtGState`‑object maakt dat de opacity definieert, en een gele rechthoek rendert met 50 % vultransparantie met behulp van Aspose.Pdf voor .NET.

De tutorial behandelt alles wat je nodig hebt: vereiste NuGet‑pakketten, elke regel code, waarom de graphics‑state belangrijk is, en hoe je veelvoorkomende valkuilen zoals ontbrekende resource‑items of ongeldige opacity‑waarden kunt vermijden. Aan het einde heb je een zelfstandige voorbeeldcode die je in elk C#‑project kunt gebruiken.

## Vereisten

* .NET 6.0 SDK of later (de code werkt ook met .NET Framework 4.7+).  
* Visual Studio 2022 of een IDE die C# ondersteunt.  
* Een Aspose.Pdf for .NET‑licentie (de gratis evaluatie werkt voor testen).  
* Een PDF‑bestand genaamd `input.pdf` geplaatst in een map die je vanuit je code kunt refereren.

Er zijn geen extra third‑party bibliotheken nodig.

## Rechthoek tekenen op pdf – document laden

De eerste stap is het openen van de bron‑PDF. Het gebruik van een `using`‑statement garandeert dat het document correct wordt vrijgegeven, waardoor bestandsvergrendelingen worden voorkomen.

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

*Waarom dit belangrijk is*: `Document` vertegenwoordigt het volledige PDF‑bestand in het geheugen. Het openen met een `using`‑block zorgt ervoor dat de bestands‑handle wordt vrijgegeven zodra we klaar zijn met het opslaan van de wijzigingen.

## Transparantie toevoegen aan pdf – een ExtGState‑item maken

PDF‑graphics gebruiken een **ExtGState**‑dictionary om graphics‑state‑parameters zoals opacity op te slaan. Aspose.Pdf maakt dit beschikbaar via de `ExtGState`‑klasse, die je toevoegt aan de resources van de pagina.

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

*Waarom dit belangrijk is*: De `FillOpacity`‑eigenschap bepaalt hoe transparant het binnenste van een vorm wordt. Instellen op 0.5 maakt de vulling van de rechthoek 50 % transparant, wat de kern is van **transparantie toevoegen aan pdf**.

### Praktische tip

Als je dezelfde opacity op meerdere objecten nodig hebt, hergebruik dan hetzelfde `GS0`‑item in plaats van een nieuwe `ExtGState` te maken. Dit verkleint de bestandsgrootte en houdt de resource‑dictionary overzichtelijk.

## De rechthoek‑grafiek maken

Nu kunnen we de vorm tekenen. We koppelen de rechthoek aan de graphics‑state die we zojuist hebben gedefinieerd door de `GraphicsState`‑eigenschap in te stellen.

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

*Waarom dit belangrijk is*: Door `GraphicsState = "GS0"` in te stellen, vertellen we de PDF‑renderer de eerder gedefinieerde opacity‑waarden te gebruiken. De rechthoek wordt geel, maar de vulling houdt rekening met de 50 % transparantie.

### Randgeval

Als de rechthoek volledig ondoorzichtig verschijnt, controleer dan of het `ExtGState`‑item correct is toegevoegd aan `page.Resources.ExtGState`. Sommige PDF‑bestanden bevatten meerdere resource‑dictionaries (bijv. voor XObjects); zorg ervoor dat je de dictionary bewerkt die bij de doelpagina hoort.

## Het gewijzigde PDF opslaan

Schrijf tenslotte het bijgewerkte document terug naar de schijf.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Na het uitvoeren van het programma, open `output.pdf`. Je zou een gele rechthoek moeten zien waarvan het binnenste semi‑transparant is, zodat onderliggende inhoud erdoorheen zichtbaar wordt.

## Volledig, uitvoerbaar voorbeeld

Alles bij elkaar gebracht, hier is een enkel bestand dat je kunt compileren en uitvoeren.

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

**Verwachte output**

Het uitvoeren van het programma maakt `output.pdf`. Open het in een PDF‑viewer en je ziet een gele rechthoek waarvan het binnenste 50 % transparant is, waardoor eventuele tekst of afbeeldingen eronder zichtbaar worden.

## Conclusie

Je weet nu hoe je **een rechthoek op pdf kunt tekenen** en **transparantie aan pdf kunt toevoegen** met Aspose.Pdf voor .NET. De belangrijkste stappen zijn:

1. Het document laden.  
2. Een `ExtGState` toevoegen met de gewenste opacity.  
3. Een `Rectangle`‑vorm maken, de graphics‑state toewijzen en toevoegen aan de pagina.  
4. Het document opslaan.

Vanaf hier kun je experimenteren met verschillende kleuren, opacity‑niveaus of andere vormen (ellipsen, polygonen). Je kunt ook onderzoeken hoe je meerdere graphics‑states combineert voor complexe lagen‑effecten. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Rechthoek tekenen op PDF met Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [PDF‑document maken in C# – pagina toevoegen aan PDF & rechthoek tekenen](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Diagonale lijnen tekenen in PDF met Aspose.PDF voor .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}