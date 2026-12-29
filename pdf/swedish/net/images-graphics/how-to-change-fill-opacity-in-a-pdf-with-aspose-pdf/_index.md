---
category: document-processing
date: 2026-12-28
description: Lär dig hur du ändrar fyllnadens opacitet i en PDF med Aspose.PDF, sparar
  modifierade PDF-filer och tillämpar blandningsläge för anpassad transparens.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: sv
lastmod: 2026-12-28
og_description: Ändra fyllningsopacitet i en PDF, spara den modifierade PDF-filen
  och tillämpa blandningsläge med Aspose.PDF. Följ detta kompletta exempel för att
  kontrollera PDF-transparens.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Ändra fyllnadens opacitet i en PDF med Aspose.PDF – steg‑för‑steg‑guide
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
title: Hur man ändrar fyllningsopacitet i en PDF med Aspose.PDF
url: /sv/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man ändrar fyllnadens opacitet i en PDF med Aspose.PDF

Om du behöver **ändra fyllnadsopacitet** i en befintlig PDF, ger den här guiden en komplett, körbar lösning. Du kommer att lära dig hur du justerar fyllnadsopacitet, tillämpar ett blandningsläge och **spara modifierad PDF**‑filer med Aspose.PDF‑biblioteket för .NET.

Att ändra fyllnadsopacitet är ett vanligt krav när du vill skapa vattenstämplar, överlagra grafik eller lägga till subtil skuggning. Stegen nedan täcker allt från projektuppsättning till verifiering av den resulterande PDF‑filen.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare installerat  
* Visual Studio 2022 (eller någon C#‑IDE)  
* En Aspose.PDF för .NET‑licens eller en gratis utvärderingsnyckel  
* En PDF‑fil med namnet `input.pdf` placerad i en mapp som du kan referera till från koden  

Dessa krav är minimala; koden fungerar på Windows, macOS och Linux eftersom Aspose.PDF är plattformsoberoende.

## Steg 1: Skapa ett nytt C#‑konsolprojekt

Öppna en terminal eller Visual Studio‑kommandoprompt och kör:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Kommandot `dotnet add package` hämtar den senaste stabila versionen av Aspose.PDF, som stödjer graphics‑state‑dictionary som behövs för att **change PDF transparency**.

## Steg 2: Ladda PDF‑dokumentet

Byt ut `YOUR_DIRECTORY/` mot den absoluta eller relativa sökvägen som innehåller `input.pdf`.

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

Att ladda dokumentet inom ett `using`‑block garanterar att alla filhandtag frigörs automatiskt när operationen är klar.

## Steg 3: Skapa ett graphics‑state‑objekt med önskad opacitet

Aspose.PDF exponerar klassen `GraphicsState`, som mappar direkt till PDF‑**ExtGState**‑dictionary. Du kan sätta fyllnadsopacitet (`FillOpacity`), linjeopacitet (`StrokeOpacity`) och blandningsläge (`BlendMode`) på detta objekt.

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

* `FillOpacity` styr opaciteten för fyllda banor – detta är den **ändra fyllnadsopacitet** du efterfrågade.  
* `StrokeOpacity` styr opaciteten för linjerade banor.  
* `BlendMode` låter dig tillämpa ett anpassat blandningsläge; `Normal` är standard, men du kan ersätta det med vilket PDF‑standardnamn som helst, t.ex. `Multiply` eller `Overlay`.

### Proffstips
Om du behöver flera opacitetsinställningar, skapa ytterligare poster (`GS1`, `GS2`, …) och referera till rätt nyckel i content‑streamen.

## Steg 4: Använd graphics‑state i ett content‑stream (valfritt)

För att se effekten omedelbart kan du rita en halvtransparent rektangel som använder den nya graphics‑state. Klassen `ContentStream` låter dig bygga låg‑nivå PDF‑operatorer.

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

Om du bara behöver modifiera befintliga objekt kan du redigera den ursprungliga content‑streamen istället för att lägga till en ny. Detta tillvägagångssätt är mer avancerat och behandlas i avsnittet **Aspose PDF example** nedan.

## Steg 5: Spara den modifierade PDF‑filen

Skriv slutligen det uppdaterade dokumentet till en ny fil:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Metoden `Save` skriver över eventuell befintlig fil med samma namn, så du kan också använda originalfilnamnet om du vill ersätta källan.

### Förväntat resultat

När programmet körs skrivs en bekräftelsesats ut:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

När du öppnar `output.pdf` visas den ursprungliga sidan plus en halvtransparent blå rektangel (om du lade till den valfria content‑streamen). Rektangelns fyllnadsopacitet är 50 %, vilket demonstrerar att **ändra fyllnadsopacitet**‑operationen lyckades.

## Fullständig källkod – ett komplett **Aspose PDF‑exempel**

Kopiera följande kod till din `Program.cs`‑fil, justera `pdfDir`‑sökvägen och kör den utan ytterligare ändringar.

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

När detta program körs skapas en `output.pdf` som innehåller samma sidor som `input.pdf` plus de transparensändringar du definierade.

## Vanliga frågor och hantering av kantfall

### Hur skiljer detta sig från att använda `PdfCanvas`?

`PdfCanvas` erbjuder hög‑nivå ritmetoder men abstraherar bort den låg‑nivå graphics‑state‑dictionary. Att redigera `ExtGState` direkt (som visat) ger dig fin‑granulär kontroll över **change pdf transparency** för allt befintligt innehåll, inte bara nyritade objekt.

### Vad händer om PDF‑filen redan innehåller en `ExtGState`‑post med namnet `GS0`?

Att tilldela en ny post med samma nyckel skriver över den tidigare definitionen. Om du vill bevara originalet, välj en annan nyckel (t.ex. `GS1`) och referera till den nyckeln i din content‑stream.

### Kan jag ändra opacitet för endast en delmängd av objekt på sidan?

Ja. Infoga `q` (spara graphics state) före de objekt du vill påverka, applicera `GS0 gs`, rita objekten, och avsluta med `Q` (återställ graphics state). Detta isolerar opacitetsändringen till de valda ritkommandona.

### Finns `GraphicsState`‑klassen i alla Aspose.PDF‑versioner?

`GraphicsState` har varit en del av Aspose.PDF för .NET sedan version 21.12. Om du använder en äldre version, uppgradera till det senaste paketet för att få tillgång till egenskaperna som visas ovan.

## Slutsats

Du vet nu hur du **ändrar fyllnadsopacitet** i en PDF med Aspose.PDF, hur du **tillämpar blandningsläge**, och hur du **sparar modifierade PDF**‑filer på ett säkert sätt. Exemplet demonstrerar både låg‑nivå manipulation av graphics‑state‑dictionaryn och ett valfritt content‑stream‑tillägg för att visualisera effekten.

Nästa steg är att utforska relaterade ämnen som **ändra linjeopacitet**, **lägga till bildvattenstämplar med transparens** eller **batch‑processa flera PDF‑filer**. Alla dessa bygger på samma `GraphicsState`‑grundprinciper som du just har bemästrat. Lycka till med kodandet!

## Vad du bör lära dig härnäst?

Följande handledningar täcker nära besläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Change PDF Opacity with Aspose.PDF – Complete C# Guide](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [How to change PDF transparency in C# using Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [How to Change Stamp Positions in PDFs Using Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}