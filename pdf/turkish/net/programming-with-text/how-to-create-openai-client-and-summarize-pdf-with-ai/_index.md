---
category: general
date: 2026-12-02
description: C#'ta OpenAI istemcisi oluşturun ve Aspose.Pdf.AI kullanarak PDF'yi AI
  ile özetleyin. PDF özetini nasıl oluşturacağınızı ve PDF'yi dakikalar içinde özet
  haline nasıl dönüştüreceğinizi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: tr
lastmod: 2026-12-02
og_description: C#'ta OpenAI istemcisi oluşturun ve PDF'yi AI ile özetleyin. Bu öğreticide,
  Aspose.Pdf.AI kullanarak PDF özetinin nasıl oluşturulacağını ve PDF'nin özetine
  nasıl dönüştürüleceğini gösterir.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: OpenAI istemcisi oluşturun ve AI ile PDF özetleyin – tam C# rehberi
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
title: OpenAI istemcisi nasıl oluşturulur ve PDF AI ile özetlenir
url: /tr/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# OpenAI istemcisi oluşturma ve PDF'yi AI ile özetleme

Bir .NET projesinde **OpenAI istemcisi oluşturmanız** gerekiyorsa, bu kılavuz tam olarak nasıl yapılacağını gösterir ve ardından istemciyi **PDF'yi AI ile özetlemek** için nasıl kullanacağınızı anlatır. Sonuçta, her yere gömebileceğiniz özlü bir özet belge ve düz metin sürümü elde edeceksiniz.

Kılavuz, Aspose.Pdf.AI paketinin kurulmasından oluşturulan özet PDF'nin kaydedilmesine kadar gerekli tüm adımları kapsar. Harici referanslara gerek yoktur; kod örnekleri eksiksiz ve çalıştırılmaya hazırdır.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 veya daha yeni bir sürüm  
* Bir Aspose.Pdf.AI lisansı (veya ücretsiz deneme)  
* Chat/completion uç noktasına erişimi olan bir OpenAI API anahtarı  
* Visual Studio 2022 (veya C# destekleyen herhangi bir IDE)  

Bu öğeler, aşağıda sunulan çözüm için tek bağımlılıklardır.

## Adım 1: Aspose.Pdf.AI NuGet paketini yükleyin

Çözüm klasörünüzde bir terminal açın ve şu komutu çalıştırın:

```bash
dotnet add package Aspose.Pdf.AI
```

Paket, daha sonra kullanacağınız `OpenAIClient`, copilot fabrikaları ve PDF işleme sınıflarını içerir.

## Adım 2: OpenAI istemcisi oluşturun

İlk uygulanabilir kod satırı, OpenAI hizmetiyle iletişim kuran istemciyi oluşturur. `YOUR_API_KEY` değerini OpenAI portalından aldığınız anahtar ile değiştirin.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Bu neden önemlidir*: `OpenAIClient` nesnesi HTTP bağlantısını, kimlik doğrulama başlıklarını ve yeniden deneme mantığını yönetir. Bunu bir kez örnekleyip çağrılar arasında yeniden kullanmak gecikmeyi azaltır ve gereksiz token değişimlerini önler.

## Adım 3: Özet copilot seçeneklerini yapılandırın

Copilot’a hangi PDF'yi okuyacağını ve çıktının ne kadar deterministik olmasını istediğinizi söylemeniz gerekir. Sıcaklık (temperature) rastgeleliği kontrol eder; `0.5` değeri yaratıcılık ile tekrarlanabilirliği dengeler.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Bu neden önemlidir*: `WithDocument` yöntemi kaynak PDF'yi AI motoruna yükler, modelin bağlamı çıkarmasını sağlar. Sıcaklık ayarı, oluşturulan özetin ifadesini etkiler.

## Adım 4: Özet copilotunu oluşturun

Copilot nesnesi, OpenAI istemcisi ile özetleme motoru arasındaki etkileşimi yönetir.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Bu neden önemlidir*: Fabrika deseni, karmaşık başlatma adımlarını kapsüller ve copilotun hem istemciye hem de PDF kaynağına doğru şekilde bağlanmasını garantiler.

## Adım 5: Düz metin özeti oluşturun (PDF nasıl özetlenir)

Asenkron çağrı, kaynak PDF'nin sıkıştırılmış içeriğini içeren bir dize döndürür.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Beklenen çıktı** – `SampleDocument.pdf` dosyasının ana fikirlerini yakalayan bir paragraf (veya birkaç paragraf). Uzunluk, orijinal belge ve sıcaklık ayarına bağlıdır.

## Adım 6: Özeti içeren bir PDF belgesi elde edin (PDF özeti oluşturma)

Görsel bir temsil tercih ediyorsanız, özetin PDF sürümünü isteyin. Metot bir `Aspose.Pdf.Document` nesnesi döndürür.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

`summaryDoc` nesnesini bellekte inceleyebilir, ek sayfalar ekleyebilir veya kalıcı hale getirmeden önce diğer PDF'lerle birleştirebilirsiniz.

## Adım 7: Özeti PDF olarak diske kaydedin (PDF'i özet olarak dönüştürme)

Son olarak, özet PDF'yi istediğiniz bir konuma yazın.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

`SaveSummaryAsync` yöntemi dosya oluşturma, sıkıştırma ve meta veri eklemeyi otomatik olarak yönetir.

## Tam, çalıştırılabilir örnek

Aşağıda, yukarıda açıklanan tüm adımları gerçekleştiren bağımsız bir konsol uygulaması yer almaktadır. Kodu yeni bir .NET konsol projesine kopyalayın ve yer tutucu değerleri değiştirdikten sonra çalıştırın.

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

### Kodun yaptığı şey

| Adım | Eylem | Sebep |
|------|--------|--------|
| 1 | API anahtarınızla `OpenAIClient` örneği oluşturur | OpenAI hizmetlerine kimlik doğrulamalı erişim sağlar |
| 2 | Sıcaklık ve kaynak PDF'yi yapılandırır | Çıktı değişkenliğini kontrol eder ve motorun hangi dosyayı okuyacağını belirtir |
| 3 | Fabrika aracılığıyla `ISummaryCopilot` oluşturur | İstemci ve seçeneklerin doğru bağlanmasını garanti eder |
| 4 | `GetSummaryAsync` metodunu çağırır | Özlü bir metin özeti alır |
| 5 | `GetSummaryDocumentAsync` metodunu çağırır | Aynı özeti içeren bir PDF üretir |
| 6 | `SaveSummaryAsync` metodunu çağırır | PDF'i sonraki kullanım için diske kaydeder |

## Yaygın varyasyonlar ve uç durumlar

* **Farklı sıcaklık değerleri** – Düşük değerler (`0.0 – 0.3`) daha deterministik özetler üretirken; yüksek değerler (`0.7 – 1.0`) yaratıcı ifadeler ekler. İhtiyacınız olan tona göre seçim yapın.  
* **Büyük PDF'ler** – 10 MB'den büyük belgeler için dosyayı bölümlere ayırıp her bölümü ayrı ayrı özetlemeyi düşünün. API, istek başına tek bir dosya kabul eder; bu nedenle parçalama, boyut sınırlamalarını aşmanıza yardımcı olur.  
* **Özel istem** – Belirli bir yapı (ör. madde işaretleri) izleyen bir özet gerekiyorsa, `OpenAISummaryCopilotOptions` üzerindeki `WithPrompt(string)` yöntemini kullanarak talimatları ön ekleyin.  
* **Hata yönetimi** – Asenkron çağrıları `try … catch` bloklarıyla sararak ağ zaman aşımı veya kimlik doğrulama hatalarını nazikçe ele alın.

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

## Profesyonel ipuçları

* **OpenAI istemcisini** aynı uygulama içinde birden fazla özetleme için yeniden kullanın; bu bağlantı yükünü azaltır.  
* **Oluşturulan PDF'yi önbelleğe alın**; aynı kaynak belge için tekrar tekrar istek yapmayı bekliyorsanız, gereksiz API çağrılarını önler ve kredileri tasarruf ettirir.  
* **Oluşturulan PDF meta verilerini** (`summaryDoc.Info`) inceleyerek kaynak dosya referanslarını ekleyin; bu, denetim izleri için faydalıdır.

## Sonuç

Artık **OpenAI istemcisi oluşturmayı**, özetleme seçeneklerini yapılandırmayı ve Aspose.Pdf.AI kullanarak **PDF özeti dosyaları üretmeyi** biliyorsunuz. Tam örnek, hem düz metin özeti hem de PDF tabanlı versiyonu göstererek kaynak belgeden kaydedilen çıktıya kadar tam iş akışını kapsar.

Buradan, özel istemler, çoklu belge toplama veya isteğe bağlı özet döndüren bir web API entegrasyonu gibi ek özellikleri keşfedebilirsiniz. Sıcaklık ayarları ve istem mühendisliğiyle deney yaparak üretilen içeriğin stilini ince ayarlayın.

Kodlamaktan keyif alın!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanıza ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım adım açıklamalar içerir.

- [C# ile Aspose.Pdf.AI kullanarak OpenAI API istemcisini başlatma ve PDF'yi AI ile özetleme](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Aspose.Pdf.AI ve OpenAI ile PDF özeti oluşturma](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [C# ile Aspose.Pdf.AI kullanarak PDF'yi özetle dönüştürme](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}