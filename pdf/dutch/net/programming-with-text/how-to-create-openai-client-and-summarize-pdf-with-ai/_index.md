---
category: general
date: 2026-12-02
description: Maak een OpenAI‑client in C# en vat een PDF samen met AI met behulp van
  Aspose.Pdf.AI. Leer hoe je een PDF‑samenvatting genereert en een PDF in enkele minuten
  naar een samenvatting converteert.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: nl
lastmod: 2026-12-02
og_description: Maak een OpenAI-client in C# en vat PDF's samen met AI. Deze tutorial
  laat zien hoe je een PDF‑samenvatting genereert en een PDF converteert naar een
  samenvatting met behulp van Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Maak een OpenAI-client en vat PDF samen met AI – volledige C#-gids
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
title: Hoe maak je een OpenAI-client en vat PDF samen met AI
url: /nl/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe maak je een OpenAI-client en vat PDF samen met AI

Als je een **OpenAI-client** moet maken in een .NET-project, laat deze gids je precies zien hoe je dat doet en vervolgens de client gebruikt om **PDF samen te vatten met AI**. Je krijgt een beknopt samenvattingsdocument en een platte‑tekstversie die je overal kunt insluiten.

De tutorial behandelt elke vereiste stap, van het installeren van het Aspose.Pdf.AI‑pakket tot het opslaan van de gegenereerde samenvattings‑PDF. Er zijn geen externe referenties nodig; de codevoorbeelden zijn volledig en klaar om uit te voeren.

## Vereisten

* .NET 6.0 of later geïnstalleerd  
* Een Aspose.Pdf.AI‑licentie (of een gratis proefversie)  
* Een OpenAI API‑sleutel met toegang tot het chat/completion‑endpoint  
* Visual Studio 2022 (of elke IDE die C# ondersteunt)  

Deze items zijn de enige afhankelijkheden voor de hieronder gepresenteerde oplossing.

## Stap 1: Installeer het Aspose.Pdf.AI NuGet‑pakket

Open een terminal in je oplossingsmap en voer uit:

```bash
dotnet add package Aspose.Pdf.AI
```

Het pakket bevat de `OpenAIClient`, de copilot‑factories en de PDF‑verwerkingsklassen die je later zult gebruiken.

## Stap 2: Maak OpenAI-client

De eerste bruikbare code‑regel maakt de client die met de OpenAI‑service communiceert. Vervang `YOUR_API_KEY` door de sleutel die je van het OpenAI‑portaal hebt verkregen.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Waarom dit belangrijk is*: Het `OpenAIClient`‑object onderhoudt de HTTP‑verbinding, authenticatie‑headers en retry‑logica. Het één keer instantiëren en hergebruiken voor meerdere oproepen vermindert latentie en voorkomt overbodige token‑uitwisselingen.

## Stap 3: Configureer samenvatting‑copilot‑opties

Je moet de copilot vertellen welke PDF gelezen moet worden en hoe deterministisch je de output wilt hebben. De temperatuur regelt de willekeur; een waarde van `0.5` balanceert creativiteit en reproduceerbaarheid.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Waarom dit belangrijk is*: De `WithDocument`‑methode uploadt de bron‑PDF naar de AI‑engine, waardoor het model context kan extraheren. Het aanpassen van de temperatuur beïnvloedt de formulering van de gegenereerde samenvatting.

## Stap 4: Bouw de samenvatting‑copilot

Het copilot‑object orkestreert de interactie tussen de OpenAI‑client en de samenvattings‑engine.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Waarom dit belangrijk is*: Het factory‑patroon kapselt complexe initialisatiestappen in, waardoor de copilot correct wordt gekoppeld aan zowel de client als de PDF‑bron.

## Stap 5: Genereer een platte‑tekst samenvatting (hoe PDF samen te vatten)

De asynchrone oproep retourneert een string die de ingekorte inhoud van de bron‑PDF bevat.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Verwachte output** – een alinea (of meerdere) die de hoofdideeën van `SampleDocument.pdf` weergeeft. De lengte hangt af van het originele document en de ingestelde temperatuur.

## Stap 6: Verkrijg een PDF‑document dat de samenvatting bevat (genereer PDF‑samenvatting)

Als je de voorkeur geeft aan een visuele weergave, vraag dan een PDF‑versie van de samenvatting aan. De methode retourneert een `Aspose.Pdf.Document`‑object.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Je kunt `summaryDoc` in het geheugen inspecteren, extra pagina's toevoegen, of het combineren met andere PDF’s voordat je het opslaat.

## Stap 7: Sla de samenvattings‑PDF op schijf op (converteer PDF naar samenvatting)

Schrijf tenslotte de samenvattings‑PDF naar een locatie naar keuze.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

De `SaveSummaryAsync`‑methode behandelt automatisch het aanmaken van bestanden, compressie en het injecteren van metadata.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat een zelfstandige console‑applicatie die alle hierboven beschreven stappen uitvoert. Kopieer de code naar een nieuw .NET‑console‑project en voer het uit nadat je de tijdelijke waarden hebt vervangen.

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

### Wat de code doet

| Stap | Actie | Reden |
|------|--------|--------|
| 1 | Instantieert `OpenAIClient` met je API‑sleutel | Biedt geauthenticeerde toegang tot OpenAI‑services |
| 2 | Configureert temperatuur en bron‑PDF | Regelt de variabiliteit van de output en vertelt de engine welk bestand gelezen moet worden |
| 3 | Maakt `ISummaryCopilot` via factory | Garandeert correcte koppeling van client en opties |
| 4 | Roept `GetSummaryAsync` aan | Haalt een beknopte tekstuele samenvatting op |
| 5 | Roept `GetSummaryDocumentAsync` aan | Produceert een PDF die dezelfde samenvatting bevat |
| 6 | Roept `SaveSummaryAsync` aan | Slaat de PDF op schijf op voor later gebruik |

## Veelvoorkomende variaties en randgevallen

* **Verschillende temperatuurwaarden** – Lagere waarden (`0.0 – 0.3`) geven meer deterministische samenvattingen; hogere waarden (`0.7 – 1.0`) introduceren creatieve formuleringen. Kies op basis van de gewenste toon.  
* **Grote PDF’s** – Voor documenten groter dan 10 MB, overweeg ze op te splitsen in secties en elke sectie afzonderlijk samen te vatten. De API accepteert één bestand per aanvraag, dus chunking vermijdt grootte‑limieten.  
* **Aangepaste prompt** – Als je een samenvatting nodig hebt die een specifieke structuur volgt (bijv. opsommingstekens), gebruik dan de `WithPrompt(string)`‑methode op `OpenAISummaryCopilotOptions` om instructies voor te voegen.  
* **Foutafhandeling** – Plaats asynchrone oproepen in `try … catch`‑blokken om netwerk‑timeouts of authenticatiefouten op een nette manier af te handelen.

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

## Pro‑tips

* **Herbruik de OpenAI‑client** voor meerdere samenvattingen binnen dezelfde applicatie om de verbindings‑overhead te verminderen.  
* **Cache de gegenereerde PDF** als je verwacht dat er herhaalde verzoeken voor hetzelfde bron‑document komen; dit voorkomt onnodige API‑aanroepen en bespaart credits.  
* **Inspecteer de metadata van de gegenereerde PDF** (`summaryDoc.Info`) om referenties naar het bronbestand in te sluiten, wat helpt bij audit‑trails.

## Conclusie

Je weet nu hoe je een **OpenAI-client** maakt, samenvattingsopties configureert, en **PDF‑samenvattingsbestanden** genereert met Aspose.Pdf.AI. Het volledige voorbeeld toont zowel een platte‑tekst samenvatting als een PDF‑gebaseerde versie, en behandelt de volledige workflow van bron‑document tot opgeslagen output.

Vanaf hier kun je extra functies verkennen, zoals aangepaste prompts, multi‑document aggregatie, of integratie met een web‑API die op aanvraag samenvattingen retourneert. Experimenteer met temperatuurinstellingen en prompt‑engineering om de stijl van de gegenereerde inhoud fijn af te stemmen.

Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe OpenAI API-client te initialiseren in C# met Aspose.Pdf.AI en PDF samen te vatten met AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [PDF‑samenvatting genereren met Aspose.Pdf.AI en OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Hoe PDF te converteren naar samenvatting met Aspose.Pdf.AI in C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}