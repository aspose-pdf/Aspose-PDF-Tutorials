---
category: general
date: 2026-12-20
description: Nakreslete obdélník do PDF a přidejte průhlednost pomocí Aspose.Pdf pro
  .NET. Naučte se přesné kroky, kód a tipy pro vykreslení poloprůhledného žlutého
  obdélníku.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: cs
lastmod: 2026-12-20
og_description: Nakreslete obdélník do PDF s 50 % neprůhledností pomocí Aspose.Pdf
  pro .NET. Tento tutoriál ukazuje přesný kód a vysvětluje, proč je každé volání důležité.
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
title: Nakreslete obdélník do PDF a přidejte průhlednost – kompletní průvodce
url: /cs/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# nakreslit obdélník do pdf a přidat průhlednost – kompletní průvodce

Pokud potřebujete **nakreslit obdélník do pdf** a **přidat průhlednost do pdf**, tento průvodce poskytuje připravené řešení k okamžitému spuštění. Naučíte se, jak načíst existující PDF, vytvořit objekt `ExtGState`, který definuje neprůhlednost, a vykreslit žlutý obdélník s 50 % průhledností výplně pomocí Aspose.Pdf pro .NET.

Tutoriál pokrývá vše, co potřebujete: požadované NuGet balíčky, každý řádek kódu, proč je důležitý grafický stav a jak se vyhnout běžným úskalím, jako jsou chybějící položky zdrojů nebo neplatné hodnoty neprůhlednosti. Na konci budete mít samostatný příklad, který můžete vložit do libovolného C# projektu.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 SDK nebo novější (kód také funguje s .NET Framework 4.7+).  
* Visual Studio 2022 nebo jakékoli IDE podporující C#.  
* Licence Aspose.Pdf for .NET (bezplatná zkušební verze funguje pro testování).  
* Soubor PDF pojmenovaný `input.pdf` umístěný ve složce, na kterou můžete odkazovat ve svém kódu.

Žádné další knihovny třetích stran nejsou vyžadovány.

## Nakreslit obdélník do pdf – načtení dokumentu

Prvním krokem je otevřít zdrojové PDF. Použití příkazu `using` zaručuje, že dokument bude správně uvolněn, čímž se zabrání zamknutí souboru.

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

*Proč je to důležité*: `Document` představuje celý PDF soubor v paměti. Otevření pomocí bloku `using` zajistí uvolnění souborového handle, jakmile dokončíme ukládání změn.

## Přidat průhlednost do pdf – vytvořit položku ExtGState

Grafika PDF používá slovník **ExtGState** k uložení parametrů grafického stavu, jako je neprůhlednost. Aspose.Pdf tuto funkcionalitu zpřístupňuje prostřednictvím třídy `ExtGState`, kterou přidáte do zdrojů stránky.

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

*Proč je to důležité*: Vlastnost `FillOpacity` řídí, jak transparentní bude vnitřek tvaru. Nastavením na 0,5 se výplň obdélníku stane 50 % průhlednou, což je jádro **přidat průhlednost do pdf**.

### Praktický tip

Pokud potřebujete stejnou neprůhlednost u více objektů, znovu použijte stejnou položku `GS0` místo vytváření nového `ExtGState`. Tím snížíte velikost souboru a udržíte slovník zdrojů přehledný.

## Vytvořit grafiku obdélníku

Nyní můžeme tvar vykreslit. Obdélník spojíme s grafickým stavem, který jsme právě definovali, nastavením jeho vlastnosti `GraphicsState`.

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

*Proč je to důležité*: Nastavením `GraphicsState = "GS0"` říkáme PDF rendereru, aby použil dříve definované hodnoty neprůhlednosti. Obdélník se zobrazí žlutě, ale výplň respektuje 50 % průhlednost.

### Okrajový případ

Pokud se obdélník zobrazuje zcela neprůhledně, ověřte, že položka `ExtGState` byla správně přidána do `page.Resources.ExtGState`. Některá PDF obsahují více slovníků zdrojů (např. pro XObjects); ujistěte se, že upravujete slovník patřící cílové stránce.

## Uložit upravené PDF

Nakonec zapíšeme aktualizovaný dokument zpět na disk.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Po spuštění programu otevřete `output.pdf`. Měli byste vidět žlutý obdélník, jehož vnitřek je poloprůhledný, takže se zobrazí veškerý podkladový obsah.

## Kompletní, spustitelný příklad

Spojením všech částí získáte jeden soubor, který můžete zkompilovat a spustit.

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

**Očekávaný výstup**

Spuštěním programu se vytvoří `output.pdf`. Otevřete jej v libovolném PDF prohlížeči a uvidíte žlutý obdélník, jehož vnitřek je 50 % průhledný, čímž se odhalí jakýkoli text nebo obrázek pod ním.

## Závěr

Nyní víte, jak **nakreslit obdélník do pdf** a **přidat průhlednost do pdf** pomocí Aspose.Pdf pro .NET. Klíčové kroky jsou:

1. Načtěte dokument.  
2. Přidejte `ExtGState` s požadovanou neprůhledností.  
3. Vytvořte tvar `Rectangle`, přiřaďte grafický stav a přidejte jej na stránku.  
4. Uložte dokument.

Odtud můžete experimentovat s různými barvami, úrovněmi neprůhlednosti nebo jinými tvary (elipsy, mnohoúhelníky). Můžete také zkoumat kombinaci více grafických stavů pro složité vrstvené efekty. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vlastních projektech.

- [Nakreslit obdélník do PDF pomocí Aspose.Pdf API v C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Vytvořit PDF dokument v C# – Přidat stránku do PDF a nakreslit obdélník](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Nakreslit úhlopříčné čáry v PDF pomocí Aspose.PDF pro .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}