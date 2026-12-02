---
category: general
date: 2026-12-02
description: Skapa en OpenAI‑klient i C# och sammanfatta PDF med AI med hjälp av Aspose.Pdf.AI.
  Lär dig att generera PDF‑sammanfattning och konvertera PDF till en sammanfattning
  på några minuter.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: sv
lastmod: 2026-12-02
og_description: Skapa OpenAI-klient i C# och sammanfatta PDF med AI. Denna handledning
  visar hur du genererar en PDF‑sammanfattning och konverterar PDF till en sammanfattning
  med hjälp av Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Skapa OpenAI‑klient och sammanfatta PDF med AI – fullständig C#‑guide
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
title: Hur man skapar en OpenAI‑klient och sammanfattar PDF med AI
url: /sv/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar OpenAI‑klient och sammanfattar PDF med AI

Om du behöver **create OpenAI client** i ett .NET‑projekt visar den här guiden exakt hur du gör det och sedan använder klienten för att **summarize PDF with AI**. Du får ett koncist sammanfattningsdokument och en ren‑textversion som du kan bädda in var som helst.

Handledningen täcker varje nödvändigt steg, från att installera Aspose.Pdf.AI‑paketet till att spara den genererade sammanfattnings‑PDF‑filen. Inga externa referenser behövs; kodexemplen är kompletta och redo att köras.

## Förutsättningar

* .NET 6.0 eller senare installerat  
* En Aspose.Pdf.AI‑licens (eller en gratis provversion)  
* En OpenAI‑API‑nyckel med åtkomst till chat/completion‑endpointen  
* Visual Studio 2022 (eller någon IDE som stödjer C#)  

Dessa objekt är de enda beroenden för lösningen som presenteras nedan.

## Steg 1: Installera Aspose.Pdf.AI‑NuGet‑paketet

Öppna en terminal i din lösningsmapp och kör:

```bash
dotnet add package Aspose.Pdf.AI
```

Paketet innehåller `OpenAIClient`, copilot‑fabrikerna och PDF‑hanteringsklasserna som du kommer att använda senare.

## Steg 2: Skapa OpenAI‑klient

Den första körbara kodraden skapar klienten som kommunicerar med OpenAI‑tjänsten. Ersätt `YOUR_API_KEY` med nyckeln du fick från OpenAI‑portalen.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Varför detta är viktigt*: `OpenAIClient`‑objektet upprätthåller HTTP‑anslutningen, autentiserings‑headers och återförsökslogik. Att instansiera det en gång och återanvända det över anrop minskar latens och undviker onödiga token‑utbyten.

## Steg 3: Konfigurera alternativ för sammanfattnings‑copilot

Du måste tala om för copilot vilken PDF som ska läsas och hur deterministisk du vill ha resultatet. Temperatur‑parametern styr slumpmässigheten; ett värde på `0.5` balanserar kreativitet och reproducerbarhet.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Varför detta är viktigt*: Metoden `WithDocument` laddar upp käll‑PDF‑filen till AI‑motorn, vilket låter modellen extrahera kontext. Att justera temperatur påverkar formuleringen av den genererade sammanfattningen.

## Steg 4: Bygg sammanfattnings‑copilot

Copilot‑objektet orkestrerar interaktionen mellan OpenAI‑klienten och sammanfattnings‑motorn.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Varför detta är viktigt*: Fabrik‑mönstret kapslar in komplexa initieringssteg, vilket säkerställer att copilot är korrekt kopplad till både klienten och PDF‑källan.

## Steg 5: Generera en ren‑text‑sammanfattning (hur man sammanfattar PDF)

Det asynkrona anropet returnerar en sträng som innehåller det kondenserade innehållet i käll‑PDF‑filen.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Förväntad output** – ett stycke (eller flera) som fångar huvudidéerna i `SampleDocument.pdf`. Längden beror på originaldokumentet och temperatur‑inställningen.

## Steg 6: Skaffa ett PDF‑dokument som innehåller sammanfattningen (generera PDF‑sammanfattning)

Om du föredrar en visuell representation, begär en PDF‑version av sammanfattningen. Metoden returnerar ett `Aspose.Pdf.Document`‑objekt.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Du kan inspektera `summaryDoc` i minnet, lägga till ytterligare sidor eller slå ihop den med andra PDF‑filer innan du sparar.

## Steg 7: Spara sammanfattnings‑PDF‑filen till disk (konvertera PDF till sammanfattning)

Till sist, skriv sammanfattnings‑PDF‑filen till en plats du väljer.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

`SaveSummaryAsync`‑metoden hanterar filskapande, komprimering och metadata‑injektion automatiskt.

## Fullt, körbart exempel

Nedan är en fristående konsolapplikation som utför alla stegen som beskrivits ovan. Kopiera koden till ett nytt .NET‑konsolprojekt och kör det efter att du ersatt platshållarvärdena.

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

### Vad koden gör

| Steg | Åtgärd | Orsak |
|------|--------|--------|
| 1 | Instansierar `OpenAIClient` med din API‑nyckel | Ger autentiserad åtkomst till OpenAI‑tjänster |
| 2 | Konfigurerar temperatur och käll‑PDF | Styr variabiliteten i output och talar om för motorn vilken fil som ska läsas |
| 3 | Skapar `ISummaryCopilot` via fabrik | Säkerställer korrekt koppling av klient och alternativ |
| 4 | Anropar `GetSummaryAsync` | Hämtar en koncis textuell sammanfattning |
| 5 | Anropar `GetSummaryDocumentAsync` | Producerar en PDF som innehåller samma sammanfattning |
| 6 | Anropar `SaveSummaryAsync` | Sparar PDF‑filen till disk för vidare användning |

## Vanliga variationer och kantfall

* **Olika temperaturvärden** – Lägre värden (`0.0 – 0.3`) ger mer deterministiska sammanfattningar; högre värden (`0.7 – 1.0`) introducerar kreativ formulering. Välj baserat på den ton du behöver.  
* **Stora PDF‑filer** – För dokument större än 10 MB, överväg att dela upp dem i sektioner och sammanfatta varje del separat. API‑tjänsten accepterar en enda fil per förfrågan, så chunkning undviker storleksgränser.  
* **Anpassad prompt** – Om du behöver en sammanfattning som följer en specifik struktur (t.ex. punktlista), använd metoden `WithPrompt(string)` på `OpenAISummaryCopilotOptions` för att lägga till instruktioner i början.  
* **Felhantering** – Omslut asynkrona anrop i `try … catch`‑block för att hantera nätverkstidsgränser eller autentiseringsfel på ett smidigt sätt.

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

* **Återanvänd OpenAI‑klienten** över flera sammanfattningar inom samma applikation för att minska anslutningskostnaden.  
* **Cacha den genererade PDF‑filen** om du förväntar dig återkommande förfrågningar för samma källdokument; detta undviker onödiga API‑anrop och sparar krediter.  
* **Inspektera den genererade PDF‑metadata** (`summaryDoc.Info`) för att bädda in referenser till källfilen, vilket underlättar revisionsspår.

## Slutsats

Du vet nu hur du **create OpenAI client**, konfigurerar sammanfattningsalternativ och **generate PDF summary**‑filer med hjälp av Aspose.Pdf.AI. Det kompletta exemplet visar både en ren‑text‑sammanfattning och en PDF‑baserad version, och täcker hela arbetsflödet från källdokument till sparad output.

Härifrån kan du utforska ytterligare funktioner såsom anpassade prompts, multi‑dokument‑aggregering eller integration med ett webb‑API som returnerar sammanfattningar på begäran. Experimentera med temperaturinställningar och prompt‑design för att finjustera stilen på det genererade innehållet.

Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man initierar OpenAI API‑klient i C# med Aspose.Pdf.AI och sammanfattar PDF med AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Generera PDF‑sammanfattning med Aspose.Pdf.AI och OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Hur man konverterar PDF till sammanfattning med Aspose.Pdf.AI i C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}