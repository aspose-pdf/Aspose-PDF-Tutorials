---
category: general
date: 2026-12-02
description: إنشاء عميل OpenAI بلغة C# وتلخيص ملف PDF باستخدام الذكاء الاصطناعي عبر
  Aspose.Pdf.AI. تعلم كيفية إنشاء ملخص PDF وتحويل PDF إلى ملخص في دقائق.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: ar
lastmod: 2026-12-02
og_description: إنشاء عميل OpenAI بلغة C# وتلخيص ملف PDF باستخدام الذكاء الاصطناعي.
  يوضح هذا الدرس كيفية توليد ملخص لملف PDF وتحويل PDF إلى ملخص باستخدام Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: إنشاء عميل OpenAI وتلخيص ملف PDF باستخدام الذكاء الاصطناعي – دليل كامل بلغة
  C#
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
title: كيفية إنشاء عميل OpenAI وتلخيص ملف PDF باستخدام الذكاء الاصطناعي
url: /ar/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء عميل OpenAI وتلخيص PDF باستخدام الذكاء الاصطناعي

إذا كنت بحاجة إلى **إنشاء عميل OpenAI** في مشروع .NET، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك ثم استخدام العميل **لتلخيص PDF باستخدام الذكاء الاصطناعي**. ستحصل في النهاية على مستند ملخص مختصر وإصدار نص عادي يمكنك تضمينه في أي مكان.

يغطي البرنامج التعليمي كل خطوة مطلوبة، بدءًا من تثبيت حزمة Aspose.Pdf.AI وحتى حفظ ملف PDF الملخص المُولد. لا توجد مراجع خارجية مطلوبة؛ عينات الشيفرة كاملة وجاهزة للتنفيذ.

## المتطلبات المسبقة

قبل البدء، تأكد من وجود ما يلي:

* .NET 6.0 أو أحدث مثبت  
* ترخيص Aspose.Pdf.AI (أو نسخة تجريبية مجانية)  
* مفتاح API الخاص بـ OpenAI مع إمكانية الوصول إلى نقطة النهاية chat/completion  
* Visual Studio 2022 (أو أي بيئة تطوير تدعم C#)  

هذه العناصر هي الاعتماديات الوحيدة للحل المقدم أدناه.

## الخطوة 1: تثبيت حزمة NuGet الخاصة بـ Aspose.Pdf.AI

افتح طرفية في مجلد الحل الخاص بك وشغّل الأمر:

```bash
dotnet add package Aspose.Pdf.AI
```

تحتوي الحزمة على `OpenAIClient`، ومصانع الـ copilot، وفئات معالجة PDF التي ستستخدمها لاحقًا.

## الخطوة 2: إنشاء عميل OpenAI

السطر القابل للتنفيذ الأول يُنشئ العميل الذي يتواصل مع خدمة OpenAI. استبدل `YOUR_API_KEY` بالمفتاح الذي حصلت عليه من بوابة OpenAI.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*لماذا هذا مهم*: كائن `OpenAIClient` يحافظ على اتصال HTTP، ورؤوس المصادقة، ومنطق إعادة المحاولة. إن إنشاءه مرة واحدة وإعادة استخدامه عبر الاستدعاءات يقلل من زمن الاستجابة ويتجنب تبادل الرموز المميزة غير الضروري.

## الخطوة 3: تكوين خيارات copilot للملخص

يجب أن تخبر الـ copilot أي ملف PDF يقرأه ومدى حتمية الناتج الذي تريده. تتحكم درجة الحرارة في العشوائية؛ قيمة `0.5` توازن بين الإبداع وإمكانية التكرار.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*لماذا هذا مهم*: طريقة `WithDocument` ترفع ملف PDF المصدر إلى محرك الذكاء الاصطناعي، مما يسمح للنموذج باستخلاص السياق. تعديل درجة الحرارة يؤثر على صياغة الملخص المُولد.

## الخطوة 4: بناء copilot للملخص

كائن الـ copilot ينسق التفاعل بين عميل OpenAI ومحرك التلخيص.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*لماذا هذا مهم*: نمط المصنع (factory pattern) ي encapsulates خطوات التهيئة المعقدة، مما يضمن توصيل الـ copilot بشكل صحيح بالعميل ومصدر PDF.

## الخطوة 5: توليد ملخص نصي (كيفية تلخيص PDF)

الاستدعاء غير المتزامن يُعيد سلسلة نصية تحتوي على المحتوى المختصر لملف PDF المصدر.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**الناتج المتوقع** – فقرة (أو عدة فقرات) تُلخّص الأفكار الرئيسية لـ `SampleDocument.pdf`. يعتمد الطول على حجم المستند الأصلي وإعداد درجة الحرارة.

## الخطوة 6: الحصول على مستند PDF يحتوي على الملخص (توليد ملخص PDF)

إذا كنت تفضّل تمثيلًا بصريًا، اطلب نسخة PDF من الملخص. تُعيد الطريقة كائن `Aspose.Pdf.Document`.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

يمكنك فحص `summaryDoc` في الذاكرة، إضافة صفحات إضافية، أو دمجه مع ملفات PDF أخرى قبل حفظه.

## الخطوة 7: حفظ ملف PDF الملخص على القرص (تحويل PDF إلى ملخص)

أخيرًا، اكتب ملف PDF الملخص إلى الموقع الذي تختاره.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

طريقة `SaveSummaryAsync` تتعامل مع إنشاء الملف، الضغط، وإدخال البيانات الوصفية تلقائيًا.

## مثال كامل قابل للتنفيذ

فيما يلي تطبيق console مستقل يُنفّذ جميع الخطوات الموضحة أعلاه. انسخ الشيفرة إلى مشروع console جديد في .NET وشغّله بعد استبدال القيم النائبة.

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

### ما يفعله الكود

| الخطوة | الإجراء | السبب |
|------|--------|--------|
| 1 | ينشئ `OpenAIClient` باستخدام مفتاح API الخاص بك | يوفّر وصولًا موثّقًا إلى خدمات OpenAI |
| 2 | يكوّن درجة الحرارة وملف PDF المصدر | يتحكم في تباين المخرجات ويخبر المحرك بالملف الذي يجب قراءته |
| 3 | ينشئ `ISummaryCopilot` عبر المصنع | يضمن توصيلًا صحيحًا بين العميل والخيارات |
| 4 | يستدعي `GetSummaryAsync` | يسترجع ملخصًا نصيًا مختصرًا |
| 5 | يستدعي `GetSummaryDocumentAsync` | ينتج ملف PDF يحتوي على نفس الملخص |
| 6 | يستدعي `SaveSummaryAsync` | يحفظ PDF على القرص للاستخدام اللاحق |

## الاختلافات الشائعة والحالات الطرفية

* **قيم درجة حرارة مختلفة** – القيم المنخفضة (`0.0 – 0.3`) تُنتج ملخصات أكثر حتمية؛ القيم العالية (`0.7 – 1.0`) تُدخل عبارات إبداعية. اختر بناءً على النبرة المطلوبة.  
* **ملفات PDF الكبيرة** – بالنسبة للمستندات التي يزيد حجمها عن 10 ميغابايت، يُفضّل تقسيمها إلى أقسام وتلخيص كل جزء على حدة. تقبل الـ API ملفًا واحدًا لكل طلب، لذا فإن التجزئة تتجاوز حدود الحجم.  
* **موجه مخصص** – إذا كنت تحتاج إلى ملخص يتبع بنية معينة (مثل النقاط)، استخدم طريقة `WithPrompt(string)` على `OpenAISummaryCopilotOptions` لإضافة تعليمات مسبقة.  
* **معالجة الأخطاء** – غلف الاستدعاءات غير المتزامنة بكتل `try … catch` للتعامل مع مهلات الشبكة أو فشل المصادقة بشكلٍ سلس.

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

## نصائح احترافية

* **أعد استخدام عميل OpenAI** عبر تلخيصات متعددة داخل نفس التطبيق لتقليل عبء الاتصال.  
* **خزن نسخة PDF المُولدة مؤقتًا** إذا كنت تتوقع طلبات متكررة لنفس المستند المصدر؛ هذا يُجنب استدعاءات API غير ضرورية ويوفر الاعتمادات.  
* **تحقق من بيانات التعريف في PDF المُولد** (`summaryDoc.Info`) لإضافة مراجع للملف المصدر، ما يُسهم في تتبع السجلات.

## الخلاصة

أنت الآن تعرف **كيفية إنشاء عميل OpenAI**، تكوين خيارات التلخيص، و**توليد ملفات ملخص PDF** باستخدام Aspose.Pdf.AI. يُظهر المثال الكامل كلًا من الملخص النصي ونسخة PDF، مُغطيًا سير العمل الكامل من المستند المصدر إلى المخرجات المحفوظة.

من هنا يمكنك استكشاف ميزات إضافية مثل الموجهات المخصصة، تجميع مستندات متعددة، أو دمجها مع واجهة ويب تُعيد الملخصات عند الطلب. جرّب ضبط إعدادات درجة الحرارة وهندسة الموجهات لتخصيص أسلوب المحتوى المُولد.

برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تُبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذية بديلة في مشاريعك.

- [كيفية تهيئة عميل OpenAI API في C# باستخدام Aspose.Pdf.AI وتلخيص PDF باستخدام الذكاء الاصطناعي](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [توليد ملخص PDF باستخدام Aspose.Pdf.AI وOpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [كيفية تحويل PDF إلى ملخص باستخدام Aspose.Pdf.AI في C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}