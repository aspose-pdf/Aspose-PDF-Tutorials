---
category: general
date: 2026-12-02
description: Vytvořte klienta OpenAI v C# a shrňte PDF pomocí AI s využitím Aspose.Pdf.AI.
  Naučte se během několika minut generovat souhrn PDF a převést PDF na souhrn.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: cs
lastmod: 2026-12-02
og_description: Vytvořte klienta OpenAI v C# a shrňte PDF pomocí AI. Tento tutoriál
  ukazuje, jak vytvořit souhrn PDF a převést PDF na souhrn pomocí Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Vytvořte klienta OpenAI a shrňte PDF pomocí AI – kompletní průvodce C#
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Create OpenAI client in C# and summarize PDF with AI using Aspose.Pdf.AI.
    Learn to generate PDF summary and convert PDF to summary in minutes.
  headline: How to create OpenAI client and summarize PDF with AI
  type: TechArticle
tags:
- OpenAI
- PDF
- C#
- Aspose.Pdf.AI
title: Jak vytvořit klienta OpenAI a shrnout PDF pomocí AI
url: /cs/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit OpenAI klienta a shrnout PDF pomocí AI

Pokud potřebujete **vytvořit OpenAI klienta** v .NET projektu, tento průvodce vám přesně ukáže, jak to provést, a poté použít klienta k **shrnutí PDF pomocí AI**. Výsledkem bude stručný souhrnný dokument a verze v prostém textu, kterou můžete vložit kamkoli.

Tutoriál pokrývá každý potřebný krok, od instalace balíčku Aspose.Pdf.AI až po uložení vygenerovaného souhrnného PDF. Není potřeba žádných externích odkazů; ukázkové kódy jsou kompletní a připravené ke spuštění.

## Požadavky

Před zahájením se ujistěte, že máte:

* .NET 6.0 nebo novější nainstalovaný  
* Licence Aspose.Pdf.AI (nebo bezplatná zkušební verze)  
* Klíč OpenAI API s přístupem k endpointu chat/completion  
* Visual Studio 2022 (nebo jakékoli IDE podporující C#)  

Tyto položky jsou jedinými závislostmi pro řešení uvedené níže.

## Krok 1: Instalace NuGet balíčku Aspose.Pdf.AI

Otevřete terminál ve složce řešení a spusťte:

```bash
dotnet add package Aspose.Pdf.AI
```

Balíček obsahuje `OpenAIClient`, továrny na copiloty a třídy pro práci s PDF, které později použijete.

## Krok 2: Vytvoření OpenAI klienta

První spustitelný řádek kódu vytvoří klienta, který komunikuje se službou OpenAI. Nahraďte `YOUR_API_KEY` klíčem, který jste získali z portálu OpenAI.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Proč je to důležité*: Objekt `OpenAIClient` udržuje HTTP spojení, autentizační hlavičky a logiku opakování. Jednorázová inicializace a opakované používání napříč voláními snižuje latenci a zabraňuje zbytečným výměnám tokenů.

## Krok 3: Konfigurace možností summary copilot

Musíte copilotovi sdělit, které PDF má číst a jak deterministický chcete výstup. Teplota řídí náhodnost; hodnota `0.5` vyvažuje kreativitu a reprodukovatelnost.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Proč je to důležité*: Metoda `WithDocument` nahrává zdrojové PDF do AI enginu, což modelu umožňuje extrahovat kontext. Úprava teploty ovlivňuje formulaci vygenerovaného souhrnu.

## Krok 4: Vytvoření summary copilot

Objekt copilot orchestruje interakci mezi OpenAI klientem a engine pro shrnutí.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Proč je to důležité*: Vzor továrny zapouzdřuje složité inicializační kroky a zajišťuje, že je copilot správně propojen jak s klientem, tak se zdrojem PDF.

## Krok 5: Generování souhrnu v prostém textu (jak shrnout PDF)

Asynchronní volání vrací řetězec, který obsahuje zhuštěný obsah zdrojového PDF.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Očekávaný výstup** – odstavec (nebo několik), který zachycuje hlavní myšlenky `SampleDocument.pdf`. Délka závisí na původním dokumentu a nastavení teploty.

## Krok 6: Získání PDF dokumentu obsahujícího souhrn (vytvoření PDF souhrnu)

Pokud dáváte přednost vizuální reprezentaci, požádejte o PDF verzi souhrnu. Metoda vrací objekt `Aspose.Pdf.Document`.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Můžete si prohlédnout `summaryDoc` v paměti, přidat další stránky nebo jej sloučit s jinými PDF před uložením.

## Krok 7: Uložení PDF souhrnu na disk (převod PDF na souhrn)

Nakonec zapište PDF souhrn na vámi zvolené místo.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

Metoda `SaveSummaryAsync` automaticky zajišťuje vytvoření souboru, kompresi a vložení metadat.

## Kompletní, spustitelný příklad

Níže je samostatná konzolová aplikace, která provádí všechny výše popsané kroky. Zkopírujte kód do nového .NET konzolového projektu a spusťte jej po nahrazení zástupných hodnot.

```csharp
using System;
using System.Threading.Tasks;
using Aspose.Pdf;
using Aspose.Pdf.AI;

class Program
{
    // Replace with your actual OpenAI API key
    private const string ApiKey = "YOUR_API_KEY";

    // Adjust paths to match your environment
    private const string SourcePdfPath = "YOUR_DIRECTORY/SampleDocument.pdf";
    private const string OutputPdfPath = "YOUR_DIRECTORY/Summary_out.pdf";

    static async Task Main()
    {
        // Step 1: Create OpenAI client
        using var openAiClient = OpenAIClient
            .CreateWithApiKey(ApiKey)
            .Build();

        // Step 2: Set up summary copilot options
        var summaryOptions = OpenAISummaryCopilotOptions
            .Create()
            .WithTemperature(0.5)
            .WithDocument(SourcePdfPath);

        // Step 3: Build the summary copilot
        ISummaryCopilot summaryCopilot =
            AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);

        // Step 4: Generate plain‑text summary
        string summaryText = await summaryCopilot.GetSummaryAsync();
        Console.WriteLine("=== Text Summary ===");
        Console.WriteLine(summaryText);
        Console.WriteLine();

        // Step 5: Get PDF version of the summary
        Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();

        // Step 6: Save the PDF summary to a file
        await summaryCopilot.SaveSummaryAsync(OutputPdfPath);
        Console.WriteLine($"=== PDF Summary saved to {OutputPdfPath} ===");
    }
}
```

### Co kód dělá

| Krok | Akce | Důvod |
|------|------|-------|
| 1 | Vytvoří `OpenAIClient` s vaším API klíčem | Poskytuje autentizovaný přístup ke službám OpenAI |
| 2 | Nastaví teplotu a zdrojové PDF | Řídí variabilitu výstupu a určuje, který soubor má engine číst |
| 3 | Vytvoří `ISummaryCopilot` pomocí továrny | Zajišťuje správné propojení klienta a možností |
| 4 | Zavolá `GetSummaryAsync` | Získá stručný textový souhrn |
| 5 | Zavolá `GetSummaryDocumentAsync` | Vytvoří PDF, které obsahuje stejný souhrn |
| 6 | Zavolá `SaveSummaryAsync` | Uloží PDF na disk pro další použití |

## Běžné varianty a okrajové případy

* **Různé hodnoty teploty** – Nižší hodnoty (`0.0 – 0.3`) poskytují determinističtější souhrny; vyšší hodnoty (`0.7 – 1.0`) zavádějí kreativní formulace. Vyberte podle požadovaného tónu.  
* **Velká PDF** – Pro dokumenty větší než 10 MB zvažte jejich rozdělení na sekce a shrnutí každé části zvlášť. API přijímá jeden soubor na požadavek, takže rozdělení (chunking) obchází omezení velikosti.  
* **Vlastní prompt** – Pokud potřebujete souhrn podle konkrétní struktury (např. odrážky), použijte metodu `WithPrompt(string)` na `OpenAISummaryCopilotOptions` k přidání instrukcí.  
* **Zpracování chyb** – Zabalte asynchronní volání do bloků `try … catch` pro elegantní zvládnutí časových limitů sítě nebo selhání autentizace.

```csharp
try
{
    string summary = await summaryCopilot.GetSummaryAsync();
    // Process summary...
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Summarization failed: {ex.Message}");
}
```

## Profesionální tipy

* **Znovu použijte OpenAI klienta** napříč více shrnutími ve stejné aplikaci pro snížení režie spojení.  
* **Uložte v mezipaměti vygenerované PDF** pokud očekáváte opakované požadavky na stejný zdrojový dokument; tím se vyhnete zbytečným voláním API a ušetříte kredity.  
* **Prozkoumejte metadata vygenerovaného PDF** (`summaryDoc.Info`) pro vložení odkazů na zdrojové soubory, což pomáhá při auditních stopách.

## Závěr

Nyní víte, jak **vytvořit OpenAI klienta**, nakonfigurovat možnosti shrnutí a **vytvořit PDF souhrny** pomocí Aspose.Pdf.AI. Kompletní příklad ukazuje jak souhrn v prostém textu, tak verzi založenou na PDF, pokrývající celý workflow od zdrojového dokumentu po uložený výstup.

Odtud můžete zkoumat další funkce, jako jsou vlastní prompty, agregace více dokumentů nebo integrace s webovým API, které vrací souhrny na vyžádání. Experimentujte s nastavením teploty a návrhem promptů pro doladění stylu generovaného obsahu.

Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak inicializovat OpenAI API klienta v C# s Aspose.Pdf.AI a shrnout PDF pomocí AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Vytvořit PDF souhrn s Aspose.Pdf.AI a OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Jak převést PDF na souhrn s Aspose.Pdf.AI v C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}