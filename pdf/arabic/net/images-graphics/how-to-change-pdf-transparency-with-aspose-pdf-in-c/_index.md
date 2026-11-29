---
category: general
date: 2026-11-28
description: غيّر شفافية ملفات PDF باستخدام Aspose.PDF في C# وتعلم كيفية حفظ ملفات
  PDF المعدلة بكفاءة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: ar
lastmod: 2026-11-28
og_description: غيّر شفافية ملفات PDF باستخدام Aspose.PDF في C#. اتبع هذا الدليل الكامل
  لتعديل حالات الرسومات وحفظ ملفات PDF المعدلة.
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: تغيير شفافية PDF باستخدام Aspose.PDF – دليل C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  headline: How to change PDF transparency with Aspose.PDF in C#
  type: TechArticle
- description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  name: How to change PDF transparency with Aspose.PDF in C#
  steps:
  - name: Load the PDF document
    text: '```csharp using Aspose.Pdf; using Aspose.Pdf.Operators; using Aspose.Pdf.XObjects;'
  - name: Access the first page’s resources
    text: '```csharp // Get the first page (pages are 1‑based) Page firstPage = pdfDocument.Pages[1];'
  - name: Retrieve or create the ExtGState dictionary
    text: '```csharp // Try to get the existing ExtGState dictionary; create it if
      missing CosPdfDictionary extGStateDict; if (resourcesEditor.ContainsKey("ExtGState"))
      { extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary(); } else
      { extGStateDict = new CosPdfDictionary(pdfDocument); resourcesEdit'
  - name: Build a new graphics state with opacity values
    text: '```csharp // Create an empty dictionary for the new graphics state CosPdfDictionary
      newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);'
  - name: Insert the graphics state into ExtGState
    text: '```csharp // Use a unique key (e.g., GS0) to store the new state extGStateDict.Add("GS0",
      newGraphicsState); ```'
  - name: Apply the graphics state to page content (optional)
    text: If you want to apply the new state to existing page elements, you must modify
      the page’s content stream. Below is a minimal example that draws a semi‑transparent
      rectangle using the newly created graphics state.
  - name: Save the modified PDF
    text: '```csharp // Persist the changes to a new file pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
      ```'
  - name: Next steps
    text: '- Experiment with different opacity values (`ca` and `CA`) to achieve the
      desired visual effect. - Apply the graphics state to multiple pages by iterating
      over `pdfDocument.Pages`. - Combine transparency changes with other graphic
      operations such as image overlay or text watermarking.'
  type: HowTo
tags:
- PDF
- C#
- Aspose.PDF
- graphics state
title: كيفية تغيير شفافية PDF باستخدام Aspose.PDF في C#
url: /ar/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تغيير شفافية PDF باستخدام Aspose.PDF في C#

إذا كنت بحاجة إلى **تغيير شفافية PDF** في مستند، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك باستخدام Aspose.PDF لـ .NET. ستتعلم أيضًا الطريقة الصحيحة **لحفظ PDF المعدل** بحيث تبقى التغييرات محفوظة.

تغيير شفافية PDF هو طلب شائع عندما تريد وضع علامات مائية فوق المستند، إنشاء تعليقات نصف شفافة، أو دمج الصور مع المحتوى الأساسي. يشرح هذا البرنامج التعليمي العملية بالكامل — من تحميل ملف PDF المصدر إلى تحديث حالة الرسومات وأخيرًا حفظ الملف المعدل.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود:

- .NET 6.0 أو أحدث مثبت  
- رخصة Aspose.PDF لـ .NET (أو مفتاح تقييم مجاني)  
- ملف PDF اسمه `input.pdf` موجود في مجلد يمكنك الإشارة إليه (استبدل `YOUR_DIRECTORY` بالمسار الفعلي)  

لا تحتاج إلى أي حزم NuGet إضافية بخلاف `Aspose.Pdf`.

## تغيير شفافية PDF – دليل خطوة بخطوة

الجوهر الأساسي لتغيير شفافية PDF يكمن في تعديل قاموس *ExtGState* في قاموس موارد الصفحة. كل إدخال في هذا القاموس يحدد حالة رسومات، والتي تشمل إعدادات الشفافية ووضع الدمج.

### الخطوة 1: تحميل مستند PDF

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**لماذا هذه الخطوة مهمة:**  
فتح المستند ينشئ تمثيلًا في الذاكرة يمكن لـ Aspose.PDF التلاعب به. تُطبق جميع التغييرات اللاحقة على هذا الكائن قبل حفظه.

### الخطوة 2: الوصول إلى موارد الصفحة الأولى

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**التفسير:**  
قاموس الموارد يحتوي على كائنات مثل الخطوط، الصور، وإدخالات *ExtGState*. تعديل هذا القاموس يتيح لك حقن حالة رسومات جديدة تتحكم في الشفافية.

### الخطوة 3: استرجاع أو إنشاء قاموس ExtGState

```csharp
// Try to get the existing ExtGState dictionary; create it if missing
CosPdfDictionary extGStateDict;
if (resourcesEditor.ContainsKey("ExtGState"))
{
    extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
}
else
{
    extGStateDict = new CosPdfDictionary(pdfDocument);
    resourcesEditor.Add("ExtGState", extGStateDict);
}
```

**لماذا هذا مهم:**  
إذا كان ملف PDF يحتوي بالفعل على قاموس *ExtGState*، يجب إعادة استخدامه؛ وإلا تقوم بإنشاء واحد جديد. هذا يضمن بقاء ملف PDF صالحًا.

### الخطوة 4: بناء حالة رسومات جديدة بقيم الشفافية

```csharp
// Create an empty dictionary for the new graphics state
CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);

// Define the desired parameters
var graphicsStateEntries = new[]
{
    // CA – stroke opacity (1 = fully opaque)
    new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
    // ca – fill opacity (0.5 = 50 % transparent)
    new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
    // BM – blend mode (Normal is the default)
    new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
};

foreach (var entry in graphicsStateEntries)
{
    newGraphicsState.Add(entry);
}
```

**التفسير:**  
- `CA` يتحكم في شفافية عمليات الخط (الحدود).  
- `ca` يتحكم في شفافية عمليات التعبئة (الأشكال الصلبة).  
- `BM` يحدد كيفية دمج المحتوى الجديد مع المحتوى الموجود. ضبطه على **Normal** يحافظ على سلوك التركيب المعتاد.

### الخطوة 5: إدراج حالة الرسومات في ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**لماذا هذا مهم:**  
المفتاح (`GS0`) يصبح مرجعًا يمكنك استخدامه لاحقًا في تدفقات المحتوى لتطبيق إعدادات الشفافية.

### الخطوة 6: تطبيق حالة الرسومات على محتوى الصفحة (اختياري)

إذا رغبت في تطبيق الحالة الجديدة على عناصر الصفحة الحالية، يجب تعديل تدفق محتوى الصفحة. المثال أدناه يرسم مستطيلًا نصف شفاف باستخدام حالة الرسومات التي تم إنشاؤها حديثًا.

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**ملاحظة:**  
إذا كنت تحتاج فقط إلى تغيير شفافية الكائنات الموجودة (مثل العلامات المائية التي أضيفت في مكان آخر)، قد تحتاج إلى تحديد واستبدال مراجع حالة الرسومات الخاصة بها. هذا السيناريو أكثر تعقيدًا وخارج نطاق هذا الدرس الأساسي.

### الخطوة 7: حفظ PDF المعدل

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**لماذا هذا مهم:**  
استدعاء `Save` يكتب المستند المحدث إلى القرص. الآن يحتوي الملف على حالة الرسومات الجديدة (`GS0`) وأي محتوى إضافي قمت بإضافته.

## حفظ PDF المعدل – أفضل الممارسات

- **الكتابة فوق الملف الأصلي مقابل ملف جديد:** الكتابة فوق الأصل قد تكون محفوفة بالمخاطر؛ حفظ الملف في موقع جديد (`output.pdf`) يحافظ على المصدر.  
- **نصيحة الأداء:** إذا كنت تعالج صفحات متعددة، قم بتجميع التعديلات قبل استدعاء `Save` لتجنب عمليات الإدخال/الإخراج المتكررة.  
- **التحقق من الترخيص:** تأكد من تطبيق ترخيص Aspose.PDF الخاص بك (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`) قبل الحفظ، وإلا سيُضاف علامة مائية تجريبية.

## المشكلات الشائعة وكيفية تجنبها

| العَرَض | السبب | الحل |
|---------|-------|-----|
| `KeyNotFoundException` عند الوصول إلى `"ExtGState"` | الصفحة لا تحتوي على قاموس ExtGState. | استخدم منطق الإنشاء من **الخطوة 3** لإضافة واحد إذا كان مفقودًا. |
| الشفافية غير مرئية في عارض PDF | العارض يخزن محتوى قديم في الذاكرة أو لم يتم تطبيق حالة الرسومات على أي كائنات. | تأكد من الإشارة إلى الحالة الجديدة (`GS0`) في تدفق المحتوى، كما هو موضح في **الخطوة 6**. |
| ملف الإخراج معطوب | إصدار PDF غير متطابق أو كائنات مطلوبة مفقودة. | دع Aspose.PDF يتولى إدارة مراجع الكائنات؛ تجنب التلاعب اليدوي بكائنات COS منخفضة المستوى خارج الخطوات المعروضة. |

## مثال عملي كامل

فيما يلي برنامج كونسول كامل جاهز للتنفيذ يدمج جميع الخطوات:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Optional: apply your license here
        // var license = new License();
        // license.SetLicense("Aspose.Pdf.lic");

        // 1. Load the PDF
        var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");

        // 2. Get first page and its resources
        Page firstPage = pdfDocument.Pages[1];
        var resourcesEditor = new DictionaryEditor(firstPage.Resources);

        // 3. Retrieve or create ExtGState dictionary
        CosPdfDictionary extGStateDict;
        if (resourcesEditor.ContainsKey("ExtGState"))
            extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
        else
        {
            extGStateDict = new CosPdfDictionary(pdfDocument);
            resourcesEditor.Add("ExtGState", extGStateDict);
        }

        // 4. Create new graphics state (50 % fill opacity)
        CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
        var entries = new[]
        {
            new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
            new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
            new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
        };
        foreach (var e in entries) newGraphicsState.Add(e);

        // 5. Add graphics state to ExtGState dictionary
        extGStateDict.Add("GS0", newGraphicsState);

        // 6. (Optional) Apply the state to draw a semi‑transparent rectangle
        var content = firstPage.Contents[1];
        content.Operators.Insert(0, new SetGraphicsState("GS0"));
        content.Operators.Add(new Rectangle(100, 500, 200, 600));
        content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
        content.Operators.Add(new FillPath());

        // 7. Save the modified PDF
        pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");

        Console.WriteLine("PDF transparency changed and saved as output.pdf");
    }
}
```

**النتيجة المتوقعة:**  
تشغيل البرنامج ينشئ `output.pdf` في نفس الدليل. عند فتح الملف في أي عارض PDF، سيظهر مستطيل أحمر نصف شفاف (شفافية تعبئة 50 %) في الصفحة الأولى. يبقى محتوى الصفحة الأساسي مرئيًا بالكامل لأن شفافية التعبئة تم تقليلها.

## الخلاصة

أصبحت الآن تعرف كيفية **تغيير شفافية PDF** باستخدام Aspose.PDF لـ .NET وكيفية **حفظ PDF المعدل** بشكل صحيح. غطى الدرس تحميل المستند، تعديل قاموس *ExtGState*، إنشاء حالة رسومات مخصصة، تطبيقها اختياريًا على محتوى الصفحة، وحفظ التغييرات.

### الخطوات التالية

- جرب قيم شفافية مختلفة (`ca` و `CA`) لتحقيق التأثير البصري المطلوب.  
- طبق حالة الرسومات على صفحات متعددة عبر التكرار على `pdfDocument.Pages`.  
- دمج تغييرات الشفافية مع عمليات رسومية أخرى مثل وضع الصور أو إضافة علامات مائية نصية.  

بإتقان هذه التقنيات، يمكنك بناء خطوط معالجة PDF متقدمة تتعامل مع الشفافية والدمج وتنسيق المظهر برمجيًا. Happy coding!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم استعراضها في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [حفظ PDF المعدل باستخدام Aspose.PDF – دليل C# كامل](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [إضافة شفافية إلى PDF باستخدام Aspose.PDF – دليل C# كامل](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [تغيير شفافية PDF باستخدام Aspose.PDF – دليل C# كامل](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}