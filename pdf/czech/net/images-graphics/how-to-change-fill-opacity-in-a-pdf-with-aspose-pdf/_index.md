---
category: document-processing
date: 2026-12-28
description: Naučte se, jak změnit neprůhlednost výplně v PDF pomocí Aspose.PDF, uložit
  upravené PDF soubory a použít režim prolnutí pro vlastní průhlednost.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: cs
lastmod: 2026-12-28
og_description: Změňte neprůhlednost výplně v PDF, uložte upravené PDF a použijte
  režim prolnutí pomocí Aspose.PDF. Postupujte podle tohoto kompletního příkladu a
  ovládejte průhlednost PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Změna průhlednosti výplně v PDF pomocí Aspose.PDF – krok za krokem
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
title: Jak změnit neprůhlednost výplně v PDF pomocí Aspose.PDF
url: /cs/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak změnit průhlednost výplně v PDF pomocí Aspose.PDF

Pokud potřebujete **změnit průhlednost výplně** v existujícím PDF, tento průvodce poskytuje kompletní, spustitelné řešení. Naučíte se, jak upravit průhlednost výplně, použít režim prolnutí a **uložit upravené PDF** soubory pomocí knihovny Aspose.PDF pro .NET.

Změna průhlednosti výplně je častý požadavek, když chcete vytvořit vodoznaky, překrývající grafiku nebo přidat jemné stínování. Níže uvedené kroky pokrývají vše od nastavení projektu až po ověření výsledného PDF.

## Požadavky

* .NET 6.0 SDK nebo novější nainstalováno  
* Visual Studio 2022 (nebo jakékoli C# IDE)  
* Licence Aspose.PDF pro .NET nebo bezplatný evaluační klíč  
* Soubor PDF pojmenovaný `input.pdf` umístěný ve složce, na kterou můžete odkazovat z kódu  

Tyto požadavky jsou minimální; kód funguje na Windows, macOS a Linuxu, protože Aspose.PDF je platformově nezávislý.

## Krok 1: Vytvořte nový C# konzolový projekt

Otevřete terminál nebo příkazový řádek Visual Studio a spusťte:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Příkaz `dotnet add package` stáhne nejnovější stabilní verzi Aspose.PDF, která podporuje slovník grafického stavu potřebný k **změně průhlednosti PDF**.

## Krok 2: Načtěte PDF dokument

Nahraďte `YOUR_DIRECTORY/` absolutní nebo relativní cestou, která obsahuje `input.pdf`.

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

Načtení dokumentu uvnitř bloku `using` zaručuje, že všechny souborové handly jsou po dokončení operace automaticky uvolněny.

## Krok 3: Vytvořte objekt grafického stavu s požadovanou průhledností

Aspose.PDF poskytuje třídu `GraphicsState`, která se přímo mapuje na PDF slovník **ExtGState**. Na tomto objektu můžete nastavit průhlednost výplně (`FillOpacity`), průhlednost obrysu (`StrokeOpacity`) a režim prolnutí (`BlendMode`).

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

* `FillOpacity` řídí průhlednost vyplněných cest – to je **změna průhlednosti výplně**, o kterou jste požádali.  
* `StrokeOpacity` řídí průhlednost obrysovaných cest.  
* `BlendMode` vám umožní použít vlastní režim prolnutí; `Normal` je výchozí, ale můžete jej nahradit libovolným názvem standardním pro PDF, jako je `Multiply` nebo `Overlay`.

### Tip
Pokud potřebujete více nastavení průhlednosti, vytvořte další položky (`GS1`, `GS2`, …) a odkažte na příslušný klíč v content streamu.

## Krok 4: Použijte grafický stav v content streamu (volitelné)

Pro okamžité zobrazení efektu můžete nakreslit poloprůhledný obdélník, který používá nový grafický stav. Třída `ContentStream` vám umožní sestavit nízkoúrovňové PDF operátory.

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

Pokud potřebujete upravit pouze existující objekty, můžete editovat původní content stream místo přidání nového. Tento přístup je pokročilejší a je popsán v sekci **Aspose PDF example** níže.

## Krok 5: Uložte upravené PDF

Nakonec zapište aktualizovaný dokument do nového souboru:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Metoda `Save` přepíše jakýkoli existující soubor se stejným názvem, takže můžete také použít původní název souboru, pokud chcete nahradit zdroj.

### Očekávaný výstup

Spuštění programu vypíše potvrzovací řádek:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Otevření `output.pdf` ukazuje původní stránku plus poloprůhledný modrý obdélník (pokud jste přidali volitelný content stream). Průhlednost výplně obdélníku je 50 %, což dokazuje, že operace **změna průhlednosti výplně** byla úspěšná.

## Kompletní zdrojový kód – kompletní **Aspose PDF příklad**

Zkopírujte následující kód do souboru `Program.cs`, upravte cestu `pdfDir` a spusťte jej bez dalších úprav.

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

Spuštění tohoto programu vytvoří `output.pdf`, který obsahuje stejné stránky jako `input.pdf` plus změny průhlednosti, které jste definovali.

## Časté otázky a řešení okrajových případů

### Jak se to liší od použití `PdfCanvas`?

`PdfCanvas` nabízí vysoceúrovňové metody kreslení, ale abstrahuje nízkoúrovňový slovník grafického stavu. Přímá úprava `ExtGState` (jak je ukázáno) vám poskytuje detailní kontrolu nad **změnou průhlednosti PDF** pro jakýkoli existující obsah, ne jen pro nově kreslené objekty.

### Co když PDF již obsahuje položku `ExtGState` s názvem `GS0`?

Přiřazení nové položky se stejným klíčem přepíše předchozí definici. Pokud chcete zachovat originál, zvolte jiný klíč (např. `GS1`) a odkažte na tento klíč ve svém content streamu.

### Mohu změnit průhlednost jen pro podmnožinu objektů na stránce?

Ano. Vložte `q` (uložit grafický stav) před objekty, které chcete ovlivnit, aplikujte `GS0 gs`, nakreslete objekty a poté `Q` (obnovit grafický stav). Tím se změna průhlednosti izoluje na vybrané kreslicí příkazy.

### Je třída `GraphicsState` dostupná ve všech verzích Aspose.PDF?

`GraphicsState` je součástí Aspose.PDF pro .NET od verze 21.12. Pokud používáte starší verzi, aktualizujte na nejnovější balíček, abyste získali přístup k výše uvedeným vlastnostem.

## Závěr

Nyní víte, jak **změnit průhlednost výplně** v PDF pomocí Aspose.PDF, jak **aplikovat režim prolnutí** a jak **bezpečně uložit upravené PDF** soubory. Příklad ukazuje jak nízkoúrovňovou manipulaci se slovníkem grafického stavu, tak volitelné přidání content streamu pro vizualizaci efektu.

Dále prozkoumejte související témata, jako je **změna průhlednosti obrysu**, **přidání obrázkových vodoznaků s průhledností** nebo **hromadné zpracování více PDF**. Každé z nich staví na stejných základech `GraphicsState`, které jste právě zvládli. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Změna průhlednosti PDF pomocí Aspose.PDF – Kompletní C# průvodce](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Jak změnit průhlednost PDF v C# pomocí Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Jak změnit pozice razítek v PDF pomocí Aspose.PDF .NET | Formuláře a anotace](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}