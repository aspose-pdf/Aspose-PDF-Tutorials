---
category: general
date: 2026-12-02
description: Naučte se, jak vytvořit vlastní grafický stav v PDF pomocí Aspose.Pdf.
  Průvodce zahrnuje úpravu ExtGState, nastavení průhlednosti a uložení upraveného
  dokumentu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: cs
lastmod: 2026-12-02
og_description: Vytvořte vlastní grafický stav v PDF pomocí Aspose.Pdf. Tento tutoriál
  ukazuje, jak upravit slovník ExtGState, nastavit průhlednost a uložit výsledek.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Vytvořte vlastní grafický stav v PDF – krok za krokem průvodce Aspose.Pdf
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
title: Jak vytvořit vlastní grafický stav v PDF pomocí Aspose.Pdf
url: /cs/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit vlastní grafický stav v PDF pomocí Aspose.Pdf

Pokud potřebujete **vytvořit vlastní grafický stav** v PDF, tento tutoriál ukazuje kompletní postup s Aspose.Pdf pro .NET. Uvidíte, jak upravit slovník zdrojů stránky, definovat parametry průhlednosti a režimu prolnutí a zapsat aktualizovaný soubor zpět na disk.

Práce s grafickým stavem vám umožňuje řídit neprůhlednost tahů, neprůhlednost výplně a operace prolnutí na úrovni jednotlivých objektů. Níže uvedený příklad upravuje první stránku existujícího PDF, přidá nový záznam ExtGState s názvem `GS0` a uloží výsledek jako `output.pdf`. Kromě knihovny Aspose.Pdf nejsou vyžadovány žádné externí nástroje.

Naučíte se také, jak:

* Přistupovat k **slovníku ExtGState** zdrojů stránky.
* Vytvořit **slovník grafického stavu PDF** s klíči `CA`, `ca` a `BM`.
* Použít vlastní stav později v obsahovém proudu (volitelný krok uvedený pro úplnost).

Tutoriál předpokládá, že máte základní vývojové prostředí .NET a odkaz na NuGet balíček Aspose.Pdf.

## Požadavky

* .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.6+).
* Aspose.Pdf pro .NET (instalace pomocí `dotnet add package Aspose.Pdf`).
* Vstupní PDF soubor umístěný v `YOUR_DIRECTORY/input.pdf`.

## Krok 1: Načtení PDF dokumentu

První operace otevře zdrojové PDF uvnitř bloku `using`, takže souborový handle je uvolněn automaticky.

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

**Proč je to důležité:** Načtení dokumentu vytvoří v‑paměti reprezentaci, která zpřístupňuje stránky, zdroje a nízkoúrovňové COS objekty potřebné pro úpravu grafického stavu.

## Krok 2: Získání první stránky a jejího slovníku zdrojů

PDF stránka ukládá své zdroje (písma, obrázky, grafické stavy atd.) do slovníku připojeného k objektu stránky.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Vysvětlení:** `DictionaryEditor` poskytuje pohodlný index‑založený přístup k podkladovému COS slovníku. Vlastnost `Resources` obsahuje položky jako `Font`, `XObject` a `ExtGState`.

## Krok 3: Přístup (nebo vytvoření) položky ExtGState

Klíč `ExtGState` může již existovat. Pokud ne, Aspose.Pdf pro vás vytvoří prázdný slovník.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Proč je tento krok nutný:** **Slovník ExtGState** je místem, kde žijí vlastní objekty grafického stavu. Každá položka je později v obsahových proudech odkazována podle jména (např. `GS0`).

## Krok 4: Vytvoření nového slovníku grafického stavu

Slovník grafického stavu obsahuje parametry, které ovlivňují vykreslování. V tomto příkladu nastavujeme:

* `CA` – neprůhlednost tahu (1 = plně neprůhledný).
* `ca` – neprůhlednost výplně (0,5 = 50 % průhledný).
* `BM` – režim prolnutí (`Normal`).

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

**Postřeh:** Klíče odpovídají specifikaci PDF (§8.4.5). `CA` a `ca` řídí alfa konstantu pro tahové a netahové operace. `BM` vybírá režim prolnutí používaný při kreslení.

## Krok 5: Vložení vlastního grafického stavu pod jedinečný název

Můžete zvolit libovolný název, který nekoliduje s existujícími položkami. Zde používáme `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Výsledek:** Slovník zdrojů stránky nyní obsahuje položku `/GS0`, kterou lze odkazovat pomocí operátoru `gs` v libovolném obsahovém proudu.

## Volitelný krok 6: Použití vlastního grafického stavu při kreslení

Pokud chcete efekt vidět okamžitě, přidejte jednoduchý obdélník, který používá nový stav.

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

**Vysvětlení:** `SetExtGraphicsState` vloží operátor `gs` s názvem `GS0`. Následující obdélník je vyplněn s 50 % neprůhledností díky hodnotě `ca`, kterou jsme definovali.

## Krok 7: Uložení upraveného PDF

Nakonec zapište aktualizovaný dokument do nového souboru.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Když otevřete `output.pdf` v prohlížeči PDF, veškerý obsah vykreslený s `GS0` se zobrazí se zadanou průhledností a režimem prolnutí.

### Očekávaný výstup

* Soubor `output.pdf` obsahuje původní stránky a pokud jste spustili volitelný krok, červený obdélník vykreslený s 50 % neprůhledností.
* Slovník zdrojů stránky nyní zahrnuje položku podobnou:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

To potvrzuje, že **vlastní grafický stav** byl úspěšně přidán.

## Časté otázky a okrajové případy

| Question | Answer |
|----------|--------|
| **Co když stránka nemá položku ExtGState?** | `DictionaryEditor["ExtGState"]` automaticky vytvoří prázdný slovník, takže můžete bezpečně přidávat položky bez předchozí kontroly. |
| **Mohu použít stejný grafický stav na více stránkách?** | Ano. Vytvořte slovník jednou a přidejte odkaz do `/ExtGState` slovníku každé stránky, nebo přidejte stejnou položku do zdrojů každé stránky. |
| **Musím dokument zavřít ručně?** | Příkaz `using` uvolní objekt `Document`, který provede flush všech změn a uvolní souborové handly. |
| **Jaké režimy prolnutí jsou podporovány?** | PDF 1.4+ definuje `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` a `Luminosity`. Použijte kterýkoli z těchto názvů jako hodnotu pro klíč `BM`. |
| **Jak se to liší od použití high‑level API?** | High‑level API (např. `PdfPage.AddImage`) abstrahuje grafický stav. Úprava COS slovníku vám poskytuje jemnozrnné řízení parametrů vykreslování, které high‑level API neodhaluje. |

## Shrnutí

Nyní víte, jak **vytvořit vlastní grafický stav** v PDF pomocí Aspose.Pdf, upravit slovník ExtGState, definovat parametry neprůhlednosti a režimu prolnutí a uložit změny. Tato technika umožňuje pokročilé efekty vykreslování, jako jsou průhledné překryvy, vlastní operace prolnutí a řízení grafiky na úrovni jednotlivých objektů.

## Další kroky

* Prozkoumejte další klíče grafického stavu, jako jsou `LW` (šířka čáry) nebo `LC` (ukončení čáry), pro další přizpůsobení tahů. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Kombinujte více vlastních stavů a vytvořte knihovnu znovupoužitelných profilů vykreslování. *(secondary keyword: PDF graphics state dictionary)*
* Použijte operátor `SetExtGraphicsState` v kombinaci s vykreslováním textu k dosažení efektu vodoznaku s řízenou neprůhledností. *(secondary keyword: PDF transparency settings)*
* Prostudujte dokumentaci Aspose.Pdf o **low‑level COS manipulation** pro hlubší pochopení vnitřní struktury PDF. *(secondary keyword: modify PDF resources dictionary)*

Neváhejte upravit kód pro více‑stránkové dokumenty, různé hodnoty neprůhlednosti nebo alternativní režimy prolnutí. Experimentování odhalí plný potenciál vlastních grafických stavů ve vašich PDF pracovních postupech.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}