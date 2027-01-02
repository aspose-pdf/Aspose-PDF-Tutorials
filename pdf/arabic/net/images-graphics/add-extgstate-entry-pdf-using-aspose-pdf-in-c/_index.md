---
category: pdf-manipulation
date: 2027-01-01
description: إضافة إدخال extgstate إلى ملف PDF باستخدام Aspose.Pdf لـ .NET – دليل
  خطوة بخطوة لتعديل حالة الرسومات في PDF والتحكم في الشفافية باستخدام C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add extgstate entry pdf
- Aspose.Pdf for .NET
- C# PDF graphics state
- modify PDF resources
- ExtGState dictionary
- PDF transparency settings
language: ar
lastmod: 2027-01-01
og_description: أضف إدخال extgstate إلى PDF بسرعة باستخدام Aspose.Pdf لـ .NET. تعلم
  كيفية تعديل موارد PDF، وضبط الشفافية، والتحكم في حالة الرسومات في C#.
og_image_alt: Illustration of adding an ExtGState entry to a PDF using Aspose.Pdf
  in C#
og_title: إضافة إدخال extgstate إلى PDF باستخدام Aspose.Pdf – دليل C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add extgstate entry pdf with Aspose.Pdf for .NET – step‑by‑step guide
    to modify PDF graphics state and control transparency in C#.
  headline: Add extgstate entry pdf using Aspose.Pdf in C#
  type: TechArticle
tags:
- Aspose.Pdf
- C#
- PDF
title: إضافة مدخل extgstate إلى PDF باستخدام Aspose.Pdf في C#
url: /ar/net/images-graphics/add-extgstate-entry-pdf-using-aspose-pdf-in-c/
---

# إضافة إدخال extgstate إلى PDF باستخدام Aspose.Pdf في C#

**Add extgstate entry pdf** هو طلب شائع عندما تحتاج إلى التحكم في الشفافية، أو أوضاع المزج، أو غيرها من معلمات حالة الرسومات في ملف PDF. يوضح هذا الدرس كيفية تحميل ملف PDF، تعديل موارد الصفحة، إنشاء قاموس حالة رسومات جديد، إدراجه في قاموس ExtGState، وحفظ المستند المعدل — كل ذلك باستخدام Aspose.Pdf لـ .NET.

سترى مثالًا كاملاً قابلاً للتنفيذ يعمل مع .NET 6.0 أو أحدث، بحيث يمكنك دمج التقنية في تطبيقات الكونسول، أو واجهات برمجة التطبيقات الويب، أو الخدمات الخلفية دون أي أدوات إضافية.

## ما ستحتاجه

- .NET 6.0 أو أحدث (الكود يعمل أيضًا على .NET Framework 4.6+)
- حزمة NuGet **Aspose.Pdf for .NET** (`Aspose.Pdf`)
- ملف PDF ترغب في تعديله (المسمى `input.pdf` في الأمثلة)
- بيئة تطوير متكاملة مثل Visual Studio أو VS Code

## الخطوة 1: تحميل ملف PDF المصدر (add extgstate entry pdf – load)

الخطوة الأولى هي فتح ملف PDF الموجود. تمثل فئة `Document` في Aspose.Pdf كامل ملف PDF وتمنحك وصولًا مباشرًا إلى الصفحات والموارد وكائنات PDF منخفضة المستوى.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

// Load the PDF from disk
string pdfPath = @"YOUR_DIRECTORY\input.pdf";
using (var pdfDocument = new Document(pdfPath))
{
    // All subsequent operations are performed inside this using block
```

> **نصيحة احترافية:** وضع `Document` داخل جملة `using` يحرر مقبض الملف تلقائيًا، حتى إذا حدث استثناء.

## الخطوة 2: الوصول إلى محرر موارد الصفحة الأولى (modify PDF resources)

كل صفحة PDF لديها قاموس *Resources* الذي يخزن الخطوط، الصور، وكائنات حالة الرسومات. لتعديل هذا القاموس تحتاج إلى `DictionaryEditor`.

```csharp
    // Get the first page (pages are 1‑based)
    var firstPage = pdfDocument.Pages[1];

    // Create an editor for the page’s Resources dictionary
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

يتيح لك `DictionaryEditor` قراءة، إضافة، أو استبدال الإدخالات دون التعامل مباشرة مع كائنات COS منخفضة المستوى.

## الخطوة 3: استرجاع (أو إنشاء) قاموس ExtGState (ExtGState dictionary)

قاموس **ExtGState** يحتوي على كائنات حالة رسومات مسماة مثل إعدادات الشفافية. إذا لم يكن القاموس موجودًا، يقوم Aspose.Pdf بإنشاء واحد فارغ تلقائيًا.

```csharp
    // Obtain the ExtGState dictionary; create it if missing
    var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                        ?? new CosPdfDictionary(pdfDocument);
```

الآن `extGStateDict` جاهز لاستقبال إدخال جديد.

## الخطوة 4: بناء قاموس حالة رسومات جديد (C# PDF graphics state)

قاموس حالة الرسومات يحتوي على مفاتيح مثل `CA` (شفافية الخط)، `ca` (شفافية التعبئة)، و `BM` (وضع المزج). يمكنك ضبط أي تركيبة مدعومة من قبل مواصفة PDF.

```csharp
    // Create an empty dictionary for the new graphics state
    var newGraphicsState = new CosPdfDictionary(pdfDocument);

    // Define the entries you need
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),          // Stroke opacity = 100 %
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),        // Fill opacity = 50 %
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))     // Blend mode = Normal
    };

    // Add each entry to the dictionary
    foreach (var entry in graphicsStateEntries)
        newGraphicsState.Add(entry);
```

> **لماذا هذه المفاتيح مهمة:**  
> • `CA` و `ca` يتحكمان في كيفية ظهور الخطوط والتعبئات الشفافة.  
> • `BM` يحدد وضع المزج؛ `Normal` هو الوضع الافتراضي، لكن يمكنك استخدام `Multiply`، `Screen`، إلخ، للحصول على تأثيرات إبداعية.

## الخطوة 5: إدراج حالة الرسومات الجديدة في ExtGState (PDF transparency settings)

امنح الحالة الجديدة اسمًا فريدًا (مثلاً `GS0`). إضافة هذه الحالة إلى قاموس ExtGState يجعلها قابلة للعنوان من أي تدفق محتوى في الصفحة.

```csharp
    // Add the new graphics state under a custom name
    extGStateDict.Add("GS0", newGraphicsState);

    // Store the updated ExtGState dictionary back into the page resources
    resourcesEditor["ExtGState"] = extGStateDict;
```

يمكن لأي تدفق محتوى الآن الإشارة إلى `/GS0` باستخدام المشغل `gs` لتطبيق الشفافية ووضع المزج المحددين.

## الخطوة 6: حفظ ملف PDF المعدل (add extgstate entry pdf – save)

أخيرًا، اكتب التغييرات إلى ملف جديد. يمكنك استبدال الملف الأصلي أو الاحتفاظ بالإصدارين للمقارنة.

```csharp
    // Save the updated PDF
    pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
}
```

### النتيجة المتوقعة

عند فتح `output.pdf` في عارض PDF، أي عملية رسم تستخدم حالة الرسومات `/GS0` ستظهر بشفافية تعبئة 50 % مع الحفاظ على شفافية الخط 100 %. إذا أضفت مستطيلًا باستخدام المشغل `gs` في تدفق محتوى، سترى تأثير الشفافية فورًا.

## مثال كامل يعمل

انسخ‑الصق الشيفرة أدناه في مشروع كونسول لتشاهد التدفق الكامل.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Cos;

class AddExtGStateExample
{
    static void Main()
    {
        // Step 1: Load the source PDF
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        using (var pdfDocument = new Document(pdfPath))
        {
            // Step 2: Get the first page and its resources dictionary editor
            var firstPage = pdfDocument.Pages[1];
            var resourcesEditor = new DictionaryEditor(firstPage.Resources);

            // Step 3: Access (or create) the ExtGState dictionary
            var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                                ?? new CosPdfDictionary(pdfDocument);

            // Step 4: Create a new graphics state dictionary
            var newGraphicsState = new CosPdfDictionary(pdfDocument);
            var graphicsStateEntries = new[]
            {
                new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
                new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
                new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
            };
            foreach (var entry in graphicsStateEntries)
                newGraphicsState.Add(entry);

            // Step 5: Add the new graphics state to ExtGState
            extGStateDict.Add("GS0", newGraphicsState);
            resourcesEditor["ExtGState"] = extGStateDict;

            // Step 6: Save the modified PDF
            pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
        }

        Console.WriteLine("ExtGState entry added successfully.");
    }
}
```

شغّل البرنامج، ثم افتح `output.pdf` للتحقق من إضافة حالة الرسومات.

## تنوعات شائعة وحالات حافة

| الحالة | كيفية تعديل الشيفرة |
|-----------|-----------------------|
| **صفحات متعددة** | كرّر الحلقة عبر `pdfDocument.Pages` وكرر الخطوات 2‑5 لكل صفحة تحتاج الحالة الجديدة. |
| **قيم شفافية مختلفة** | غيّر الأرقام الممررة إلى `CosPdfNumber` (مثلاً `0.2` لشفافية 20 %). |
| **وضع مزج مخصص** | استبدل `"Normal"` بـ `"Multiply"` أو `"Screen"` أو أي وضع مزج محدد في PDF. |
| **تعارض الأسماء** | تحقق من `extGStateDict.ContainsKey("GS0")` قبل الإضافة، أو استخدم مفتاحًا مختلفًا مثل `"GS1"`. |
| **الحفظ إلى تدفق** | استدعِ `pdfDocument.Save(outputStream)` بدلاً من مسار ملف عند العمل في واجهة برمجة تطبيقات ويب. |

## اعتبارات الأداء

- **استخدام الذاكرة:** تحميل ملف PDF كبير بالكامل إلى الذاكرة قد يكون مكلفًا. إذا كنت تحتاج فقط لتعديل صفحة واحدة، فكر في استخدام `PdfProcessor` (متوفر في إصدارات Aspose.Pdf الأحدث) الذي يعمل بطريقة التدفق.
- **سلامة الخيوط:** كائنات `Document` غير آمنة للاستخدام عبر الخيوط. أنشئ نسخة منفصلة من `Document` لكل خيط إذا كنت تعالج العديد من ملفات PDF بالتوازي.

## الخطوات التالية

الآن بعد أن عرفت **كيفية إضافة إدخال extgstate إلى PDF**، يمكنك:

- تطبيق حالة الرسومات الجديدة على تدفقات المحتوى الموجودة (المشغل `gs /GS0`).  
- دمج حالات رسومات متعددة للحصول على تأثيرات مثل الظلال أو الأقنعة الناعمة.  
- استكشاف ميزات أخرى في Aspose.Pdf لـ .NET مثل ضغط الصور، معالجة حقول النماذج، وتحويل PDF/A.

لمزيد من التفاصيل، راجع الوثائق الرسمية لـ Aspose.Pdf حول [كائنات حالة الرسومات](https://docs.aspose.com/pdf/net/graphics-state/) وقسم 8.4.4 من مواصفة PDF للحصول على قائمة كاملة بالمفاتيح المدعومة.

---

*برمجة سعيدة! إذا واجهت أي مشاكل، لا تتردد في ترك تعليق أو استكشاف منتديات مجتمع Aspose للحصول على نصائح إضافية.*

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة تعمل مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Add custom ExtGState PDF with Aspose.PDF – step‑by‑step guide](/pdf/english/net/images-graphics/add-custom-extgstate-pdf-with-aspose-pdf-step-by-step-guide/)
- [Add graphics state to PDF using Aspose.PDF for .NET (C#)](/pdf/english/net/programming-with-operators/how-to-add-graphics-state-pdf-using-aspose-pdf-in-c/)
- [Add Transparency to PDF with Aspose PDF in C# – Step‑by‑Step Guide](/pdf/english/net/images-graphics/add-transparency-to-pdf-with-aspose-pdf-in-c-step-by-step-gu/)