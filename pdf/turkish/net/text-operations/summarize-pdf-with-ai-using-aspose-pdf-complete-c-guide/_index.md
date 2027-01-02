---
category: document-processing
date: 2027-01-01
description: C#'ta AI ile PDF özetle. Bu adım adım kılavuz, bir PDF'den özet çıkarmayı
  ve yeni bir PDF dosyası olarak kaydetmeyi gösterir.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: tr
lastmod: 2027-01-01
og_description: C#'ta AI ile PDF özetleyin. Aspose.PDF AI ve OpenAI kullanarak bir
  PDF'den özet çıkarmayı öğrenin, ardından sonucu yeni bir PDF olarak kaydedin.
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: AI ile PDF Özetleme – tam C# rehberi
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  headline: Summarize PDF with AI using Aspose.PDF – complete C# guide
  type: TechArticle
- description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  name: Summarize PDF with AI using Aspose.PDF – complete C# guide
  steps:
  - name: Create a new .NET console project
    text: 'Open a terminal and run:'
  - name: Add the complete source code
    text: Replace the content of `Program.cs` with the following code. It follows
      the exact workflow needed to **extract summary from PDF** and optionally write
      the summary back to a PDF file.
  - name: Run the program
    text: '1. Create a folder named `Data` inside the project directory (the code
      will also create it automatically). 2. Copy the PDF you want to summarize into
      `Data/input.pdf`. 3. Execute the application:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- OpenAI
- AI
title: Aspose.PDF ile AI kullanarak PDF özetleme – tam C# rehberi
url: /tr/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# Aspose.PDF kullanarak AI ile PDF özetleme – tam C# rehberi

AI ile PDF **özetlemeniz** gerekiyorsa, bu öğretici size hazır‑çalıştır çözümü sunar. Aspose.PDF AI'yi OpenAI ile birlikte kullanarak, sadece birkaç C# kod satırıyla **PDF'den özet çıkarabilirsiniz**.

OpenAI istemcisini nasıl yapılandıracağınızı, düz metin özetini nasıl oluşturacağınızı, bu özetin bir PDF sürümünü nasıl yaratacağınızı ve sonucu diske nasıl yazacağınızı göreceksiniz—manuel kopyala‑yapıştırma gerekmez.

## Önkoşullar

* .NET 6.0 veya daha yeni bir sürüm yüklü (örnek .NET 6 hedefliyor)
* Bir Aspose.PDF AI lisansı (geliştirme için ücretsiz deneme çalışır)
* Bir OpenAI API anahtarı (OpenAI portalından alın)
* Visual Studio 2022 veya .NET 6'yı destekleyen herhangi bir IDE

## AI ile PDF Özetleme – adım‑adım uygulama

### Adım 1: Yeni bir .NET konsol projesi oluşturun

Bir terminal açın ve şu komutu çalıştırın:

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

Gerekli NuGet paketlerini ekleyin:

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

Bu paketler, `Aspose.Pdf.AI` ad alanına ve resmi OpenAI .NET istemcisine erişim sağlar.

### Adım 2: Tam kaynak kodunu ekleyin

`Program.cs` içeriğini aşağıdaki kodla değiştirin. Bu, **PDF'den özet çıkarma** için gereken tam iş akışını izler ve isteğe bağlı olarak özeti bir PDF dosyasına geri yazar.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.AI;
using OpenAI;
using OpenAI.Authentication;
using System;
using System.IO;
using System.Threading.Tasks;

namespace PdfSummarizer
{
    class Program
    {
        // Replace this with your actual OpenAI key.
        private const string ApiKey = "YOUR_OPENAI_API_KEY";

        static async Task Main(string[] args)
        {
            try
            {
                await SummarizeDocumentAsync();
                Console.WriteLine("\nSummarization completed successfully.");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Demonstrates how to summarize a PDF with AI and optionally save the summary as a PDF.
        /// </summary>
        private static async Task SummarizeDocumentAsync()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Prepare input and output folders
            // -----------------------------------------------------------------
            string dataDir = Path.Combine(Directory.GetCurrentDirectory(), "Data");
            Directory.CreateDirectory(dataDir); // Ensure the folder exists.

            // The PDF you want to summarize.
            string inputPdfPath = Path.Combine(dataDir, "input.pdf");

            if (!File.Exists(inputPdfPath))
                throw new FileNotFoundException($"Input file not found: {inputPdfPath}");

            // -----------------------------------------------------------------
            // 2️⃣ Initialise the OpenAI client (real API call)
            // -----------------------------------------------------------------
            using var openAiClient = new OpenAIClient(new OpenAIAuthentication(ApiKey));

            // -----------------------------------------------------------------
            // 3️⃣ Configure the summary copilot options
            // -----------------------------------------------------------------
            var options = OpenAISummaryCopilotOptions.Create()
                .WithTemperature(0.5)          // 0 = deterministic, 1 = very creative
                .WithDocument(inputPdfPath);   // Pass the PDF file path

            // -----------------------------------------------------------------
            // 4️⃣ Create the summary copilot instance
            // -----------------------------------------------------------------
            ISummaryCopilot summaryCopilot = AICopilotFactory.CreateSummaryCopilot(openAiClient, options);

            // -----------------------------------------------------------------
            // 5️⃣ Retrieve the plain‑text summary
            // -----------------------------------------------------------------
            string summaryText = await summaryCopilot.GetSummaryAsync();
            Console.WriteLine("=== Text Summary ===");
            Console.WriteLine(summaryText);

            // -----------------------------------------------------------------
            // 6️⃣ (Optional) Get the summary as a PDF document
            // -----------------------------------------------------------------
            Document summaryPdf = await summaryCopilot.GetSummaryDocumentAsync();

            // -----------------------------------------------------------------
            // 7️⃣ Save the PDF summary
            // -----------------------------------------------------------------
            string outputPdfPath = Path.Combine(dataDir, "Summary_out.pdf");
            await summaryCopilot.SaveSummaryAsync(outputPdfPath);
            Console.WriteLine($"\nPDF summary saved to: {outputPdfPath}");
        }
    }
}
```

#### Her parçanın önemi

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` tam kimlik doğrulamalı bir istemci oluşturur. Bir `using` bloğu içinde sarmak, temel HTTP kaynaklarını serbest bırakır.
* **Temperature** – `0.5`, gerçek doğruluk ile hafif bir yaratıcılık karışımını dengeler; bu, belge özetleme için iyi çalışır.
* **`WithDocument`** – Bir dosya yolu, bir `Stream` veya ham metin kabul eder. Yolu sağlamak, **PDF'den özet çıkarma** için en basit yoldur.
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – İlki düz metin döndürür, ikincisi kaydedilmeye hazır bir `Aspose.Pdf.Document` döndürür. İş akışınıza uyanı kullanın.
* **`SaveSummaryAsync`** – PDF özetini diske asenkron olarak yazar, büyük uygulamalarda UI'nın yanıt vermesini sağlar.

### Adım 3: Programı çalıştırın

1. `Data` adlı bir klasör oluşturun proje dizini içinde (kod aynı zamanda otomatik olarak oluşturur).  
2. Özetlemek istediğiniz PDF'yi `Data/input.pdf` içine kopyalayın.  
3. Uygulamayı çalıştırın:

```bash
dotnet run
```

Konsolda düz metin özetini ve aynı klasörde yeni bir `Summary_out.pdf` dosyasını görmelisiniz.

#### Beklenen konsol çıktısı

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

`Summary_out.pdf` dosyasını açmak, aynı özeti PDF belgesi olarak gösterir.

## Yaygın varyasyonlar ve uç durumlar

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Büyük PDF'ler (>10 MB)** | `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) açın ve akışı `WithDocument(stream)`'e geçirin, böylece tüm dosyanın belleğe yüklenmesinden kaçınırsınız. |
| **Özel istem** | Seçeneklere `.WithPrompt("Summarize the executive highlights only:")` ekleyin, AI'yi belirli bir stile yönlendirmek için. |
| **Farklı model** | Daha ucuz veya daha hızlı bir modele ihtiyacınız varsa `.WithModel("gpt-4o-mini")` ekleyin. |
| **PDF çıktısı gerekmez** | `GetSummaryDocumentAsync` ve `SaveSummaryAsync`'i atlayın; düz metin sonuç genellikle günlükleme veya sonraki işleme için yeterlidir. |

## Profesyonel ipuçları

* **OpenAI client'ı yeniden kullanın** – Tek bir çalıştırmada birçok PDF özetlemeniz gerekiyorsa, istemciyi dışarıda bir kez oluşturun, ...

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri içerir.

- [C#'ta Aspose.Pdf.AI ile OpenAI API istemcisini nasıl başlatılır ve AI ile PDF özetlenir](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Aspose.PDF for .NET kullanarak Belirli PDF Sayfalarını Nasıl Çıkarıp Kaydedilir – Kapsamlı Rehber](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [Aspose.PDF for .NET ile PDF Alan Değerlerini Çıkarma: Adım Adım Kılavuz](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)