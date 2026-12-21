---
category: general
date: 2026-12-20
description: Rita en rektangel på PDF och lägg till transparens med Aspose.Pdf för
  .NET. Lär dig de exakta stegen, koden och tipsen för att rendera en halvtransparent
  gul rektangel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: sv
lastmod: 2026-12-20
og_description: rita en rektangel på PDF med 50 % opacitet med Aspose.Pdf för .NET.
  Denna handledning visar den exakta koden och förklarar varför varje anrop är viktigt.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: draw rectangle on pdf and add transparency – step‑by‑step guide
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
title: rita rektangel på PDF och lägg till transparens – komplett guide
url: /sv/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# rita rektangel på pdf och lägg till transparens – komplett guide

Om du behöver **rita rektangel på pdf** medan du **lägger till transparens i pdf**, ger den här guiden en färdig‑att‑köra‑lösning. Du lär dig hur du laddar en befintlig PDF, skapar ett `ExtGState`‑objekt som definierar opacitet, och renderar en gul rektangel med 50 % fyllnadstransparens med Aspose.Pdf för .NET.

Handledningen täcker allt du behöver: nödvändiga NuGet‑paket, varje kodrad, varför grafik‑tillståndet är viktigt, och hur du undviker vanliga fallgropar såsom saknade resurs‑poster eller ogiltiga opacitetsvärden. I slutet har du ett självständigt exempel som du kan lägga in i vilket C#‑projekt som helst.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare (koden fungerar också med .NET Framework 4.7+).  
* Visual Studio 2022 eller någon IDE som stödjer C#.  
* En Aspose.Pdf for .NET‑licens (den fria utvärderingen fungerar för testning).  
* En PDF‑fil med namnet `input.pdf` placerad i en mapp som du kan referera till från din kod.

Inga ytterligare tredjepartsbibliotek krävs.

## Rita rektangel på pdf – ladda dokumentet

Det första steget är att öppna käll‑PDF‑filen. Genom att använda ett `using`‑statement försäkrar du dig om att dokumentet tas bort korrekt, vilket förhindrar fil‑lås.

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

*Varför detta är viktigt*: `Document` representerar hela PDF‑filen i minnet. Att öppna den med ett `using`‑block säkerställer att filhandtaget släpps så snart vi är klara med att spara ändringarna.

## Lägg till transparens i pdf – skapa en ExtGState‑post

PDF‑grafik använder en **ExtGState**‑ordbok för att lagra grafik‑tillståndsparametrar såsom opacitet. Aspose.Pdf exponerar detta via klassen `ExtGState`, som du lägger till i sidans resurser.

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

*Varför detta är viktigt*: `FillOpacity`‑egenskapen styr hur genomskinligt en form blir inuti. Att sätta den till 0.5 gör rektangelns fyllning 50 % transparent, vilket är kärnan i **lägga till transparens i pdf**.

### Praktiskt tips

Om du behöver samma opacitet på flera objekt, återanvänd samma `GS0`‑post istället för att skapa en ny `ExtGState`. Detta minskar filstorleken och håller resursordboken prydlig.

## Skapa rektangelgrafiken

Nu kan vi rita formen. Vi associerar rektangeln med grafik‑tillståndet vi just definierade genom att sätta dess `GraphicsState`‑egenskap.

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

*Varför detta är viktigt*: Genom att sätta `GraphicsState = "GS0"` talar vi om för PDF‑renderaren att använda de opacitetsvärden som definierades tidigare. Rektangeln visas gul, men fyllningen respekterar 50 % transparens.

### Kantfall

Om rektangeln visas helt ogenomskinlig, kontrollera att `ExtGState`‑posten har lagts till korrekt i `page.Resources.ExtGState`. Vissa PDF‑filer innehåller flera resursordböcker (t.ex. för XObjects); se till att du redigerar den ordbok som tillhör målsidan.

## Spara den modifierade PDF‑filen

Till sist skriver du det uppdaterade dokumentet tillbaka till disk.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Efter att ha kört programmet, öppna `output.pdf`. Du bör se en gul rektangel vars insida är halvgenomskinlig, så att underliggande innehåll visas igenom.

## Komplett, körbart exempel

När vi sätter ihop allt, är här en enda fil som du kan kompilera och köra.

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

**Förväntat resultat**

När programmet körs skapas `output.pdf`. Öppna den i någon PDF‑visare så ser du en gul rektangel vars insida är 50 % transparent, vilket avslöjar eventuell text eller bilder under.

## Slutsats

Du vet nu hur du **rita rektangel på pdf** och **lägga till transparens i pdf** med Aspose.Pdf för .NET. Nyckelstegen är:

1. Ladda dokumentet.  
2. Lägg till en `ExtGState` med önskad opacitet.  
3. Skapa en `Rectangle`‑form, tilldela grafik‑tillståndet och lägg till den på sidan.  
4. Spara dokumentet.

Härifrån kan du experimentera med olika färger, opacitetsnivåer eller andra former (ellipser, polygoner). Du kan också utforska att kombinera flera grafik‑tillstånd för komplexa lager‑effekter. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Rita rektangel på PDF med Aspose.Pdf API i C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Skapa PDF‑dokument i C# – Lägg till sida i PDF & rita rektangel](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Rita diagonala linjer i PDF med Aspose.PDF för .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}