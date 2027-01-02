---
category: document-processing
date: 2027-01-01
description: Přidejte textové pole do PDF pomocí Aspose.PDF pro .NET. Naučte se, jak
  načíst existující PDF, vytvořit formulářové pole PDF a uložit aktualizovaný dokument.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add textbox to pdf
- create pdf form field
- load existing pdf
- save updated pdf
- how to add textbox
language: cs
lastmod: 2027-01-01
og_description: Přidejte textové pole do PDF pomocí Aspose.PDF pro .NET. Tento průvodce
  ukazuje, jak načíst existující PDF, vytvořit formulářové pole a uložit aktualizovaný
  soubor.
og_image_alt: Screenshot of a textbox added to a PDF form using Aspose.PDF
og_title: Přidejte textové pole do PDF pomocí Aspose.PDF – kompletní C# tutoriál
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add textbox to PDF using Aspose.PDF for .NET. Learn how to load an
    existing PDF, create a PDF form field, and save the updated document.
  headline: Add textbox to PDF with Aspose.PDF in C# – step‑by‑step guide
  type: TechArticle
tags:
- PDF
- Aspose.PDF
- C#
- FormField
title: Přidání textového pole do PDF pomocí Aspose.PDF v C# – krok za krokem
url: /cs/net/programming-with-forms/add-textbox-to-pdf-with-aspose-pdf-in-c-step-by-step-guide/
---

# Přidat textové pole do PDF pomocí Aspose.PDF v C#

Pokud potřebujete **přidat textové pole do PDF** programově, tento návod vás provede kompletním procesem pomocí Aspose.PDF pro .NET. Naučíte se, jak **načíst existující PDF**, vytvořit **PDF formulářové pole** a **uložit aktualizované PDF** pomocí několika volání API.

Uvidíte plně spustitelný příklad, pochopíte, proč je každé volání důležité, a získáte tipy pro práci s více widgety, různými stránkami a běžnými úskalími. Žádná externí dokumentace není potřeba — vše, co potřebujete, je zde.

## Co se naučíte

- Jak **bezpečně načíst existující PDF** soubory.  
- Jak **vytvořit PDF formulářové pole** (`TextBoxField`).  
- Jak přidat další widgetové anotace, aby se stejné textové pole objevilo na několika místech.  
- Správný způsob **uložení aktualizovaného PDF** souboru bez poškození dokumentu.  
- Praktické tipy pro výkon, zabezpečení a stylování.

**Požadavky**: Visual Studio 2022 (nebo novější), .NET 6 nebo novější a licence Aspose.PDF pro .NET (zkušební verze stačí pro učení).

---

## Přidat textové pole do PDF – krok 1: načíst existující dokument

První operace otevře zdrojový soubor. Aspose.PDF načte PDF do paměti, aby bylo možné manipulovat s jeho objekty.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

 // Load an existing PDF (or create a new one if the file does not exist)
Document document = new Document(@"C:\PDFs\input.pdf");
```

**Proč je to důležité** – Načtení souboru vytvoří objekt `Document`, který obsahuje stránky, zdroje a interní kolekci formulářů. Pokud soubor chybí, Aspose.PDF vyhodí `FileNotFoundException`, proto ověřte cestu.

### Vizuální kontrola

Níže je snímek obrazovky PDF po načtení, ale před jakýmikoli úpravami.

![Add textbox to PDF example](add-textbox-to-pdf.png "Add textbox to PDF example")

*Alt text: “Add textbox to PDF example” posiluje primární klíčové slovo pro přístupnost a SEO.*

---

## Vytvořit PDF formulářové pole – krok 2: definovat textové pole

Textové pole v PDF je reprezentováno pomocí `TextBoxField`. Musíte zadat jeho umístění, velikost a jedinečný částečný název.

```csharp
// Create a TextBoxField with its primary widget (first appearance)
TextBoxField textBox = new TextBoxField(
    document.Pages[1],                     // 1‑based page index
    new Rectangle(100, 700, 300, 720))    // lower‑left (x,y) – upper‑right (x,y)
{
    PartialName = "myTextBox"
};
```

**Proč nastavujeme tyto vlastnosti**

* `document.Pages[1]` – umístí pole na první stránku.  
* `Rectangle` – určuje souřadnice levého dolního a pravého horního rohu; upravte pro pozicování textového pole.  
* `PartialName` – identifikátor používaný při odesílání dat formuláře; musí být v dokumentu jedinečný.

Pokud potřebujete textové pole na jiné stránce, nahraďte `Pages[1]` odpovídajícím indexem.

---

## Přidat další widgetové anotace (volitelné) – krok 3

Jedno formulářové pole může mít více vizuálních reprezentací, nazývaných **widgety**. Přidání widgetů umožní, aby se stejné textové pole objevilo na několika místech bez duplikace dat.

```csharp
// Widget 1 – second appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 650, 300, 670)));

// Widget 2 – third appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 600, 300, 620)));
```

**Kdy použít widgety**

* **Opakující se pole** – smlouvy, kde se stejná informace objevuje na více stránkách.  
* **Různé vizuální styly** – můžete změnit barvu okraje nebo pozadí u jednotlivých widgetů, aniž byste ovlivnili podkladová data.

Pokud potřebujete jen jedno textové pole, můžete tento krok přeskočit.

---

## Uložit aktualizované PDF – krok 4: zapsat změny na disk

Po nastavení pole (a případných widgetů) přidejte pole do kolekce formulářů dokumentu a soubor uložte.

```csharp
// Register the textbox with the document’s AcroForm
document.Form.Add(textBox);

// Save the updated PDF
document.Save(@"C:\PDFs\output.pdf");
```

**Proč voláme `Form.Add` před `Save`** – Kolekce `Form` obsahuje všechny interaktivní prvky. Přidání pole jej zaregistruje ve slovníku AcroForm dokumentu. Pokud zavoláte `Save` bez přidání pole, PDF bude uloženo beze změn.

---

## Kompletní, spustitelný příklad

Zkopírujte, vložte a spusťte níže uvedený kód a uvidíte celý pracovní postup v akci.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

class Program
{
    static void Main()
    {
        // 1. Load the source PDF
        Document document = new Document(@"C:\PDFs\input.pdf");

        // 2. Create a textbox field with its primary widget
        TextBoxField textBox = new TextBoxField(
            document.Pages[1],
            new Rectangle(100, 700, 300, 720))
        {
            PartialName = "myTextBox"
        };

        // 3. (Optional) Add extra widget annotations for additional appearances
        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 650, 300, 670)));

        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 600, 300, 620)));

        // 4. Register the textbox with the form collection
        document.Form.Add(textBox);

        // 5. Save the updated PDF
        document.Save(@"C:\PDFs\output.pdf");

        Console.WriteLine("Textbox added and PDF saved successfully.");
    }
}
```

**Očekávaný výsledek** – Po spuštění programu `output.pdf` obsahuje tři identická textová pole pojmenovaná `myTextBox`. Otevření souboru v Adobe Acrobat Reader ukáže, že zadání textu do kteréhokoli výskytu aktualizuje všechny ostatní, což potvrzuje, že widgety sdílejí stejnou podkladovou hodnotu.

---

## Časté otázky a okrajové případy

| Otázka | Odpověď |
|----------|--------|
| *Mohu přidat textové pole do PDF, které nemá žádný existující formulář?* | Ano. Přidání prvního pole automaticky vytvoří slovník AcroForm. |
| *Co když má PDF více stránek?* | Použijte `document.Pages[n]`, kde `n` je číslo cílové stránky. Stejný `TextBoxField` lze znovu použít na různých stránkách přidáním widgetů na každou stránku. |
| *Jak nastavit výchozí hodnotu?* | Přiřaďte `textBox.Value = "Default text";` před voláním `document.Form.Add`. |
| *Potřebuji licenci, aby tento kód fungoval?* | Zkušební licence stačí pro vývoj a testování. Pro produkční použití je nutná zakoupená licence, která odstraní vodotisk hodnocení. |
| *Co s kompatibilitou PDF/A?* | Po přidání polí zavolejte `document.Convert(new PdfAConversionOptions(PdfAStandard.PdfA1b));` před uložením. |

---

## Profesionální tipy

- **Performance** – Při zpracování mnoha PDF souborů znovu použijte jediný `

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [Add Textbox Field Aspose Pdf Net](/pdf/spanish/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/german/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/french/net/forms-annotations/add-textbox-field-aspose-pdf-net/)