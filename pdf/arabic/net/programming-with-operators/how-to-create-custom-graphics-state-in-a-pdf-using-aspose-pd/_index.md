---
category: general
date: 2026-12-02
description: تعلم كيفية إنشاء حالة رسومات مخصصة في ملف PDF باستخدام Aspose.Pdf. يغطي
  الدليل تحرير ExtGState، وإعدادات الشفافية، وحفظ المستند المعدل.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: ar
lastmod: 2026-12-02
og_description: إنشاء حالة رسومية مخصصة في ملف PDF باستخدام Aspose.Pdf. يوضح هذا الدرس
  كيفية تعديل قاموس ExtGState، وضبط الشفافية، وحفظ النتيجة.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: إنشاء حالة رسومية مخصصة في PDF – دليل Aspose.Pdf خطوة بخطوة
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
title: كيفية إنشاء حالة رسومات مخصصة في ملف PDF باستخدام Aspose.Pdf
url: /ar/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء حالة رسومات مخصصة في ملف PDF باستخدام Aspose.Pdf

إذا كنت بحاجة إلى **إنشاء حالة رسومات مخصصة** في ملف PDF، يوضح هذا الدليل العملية الكاملة باستخدام Aspose.Pdf لـ .NET. ستتعرف على كيفية تعديل قاموس موارد الصفحة، وتعريف معلمات الشفافية ووضع المزج، وكتابة الملف المحدث مرة أخرى إلى القرص.

العمل مع حالة الرسومات يتيح لك التحكم في شفافية الخط، وشفافية التعبئة، وعمليات المزج على أساس كل كائن. المثال أدناه يغيّر الصفحة الأولى من ملف PDF موجود، يضيف إدخال ExtGState جديد باسم `GS0`، ويحفظ النتيجة كـ `output.pdf`. لا تحتاج إلى أدوات خارجية بخلاف مكتبة Aspose.Pdf.

ستتعلم أيضًا كيفية:

* الوصول إلى **قاموس ExtGState** الخاص بموارد الصفحة.
* بناء **قاموس حالة رسومات PDF** بالمفاتيح `CA`، `ca`، و `BM`.
* تطبيق الحالة المخصصة لاحقًا في تدفق المحتوى (خطوة اختيارية موضحة للاكتمال).

يفترض الدليل أن لديك بيئة تطوير .NET أساسية وإشارة إلى حزمة Aspose.Pdf عبر NuGet.

## المتطلبات المسبقة

* .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.6+).
* Aspose.Pdf لـ .NET (تثبيت عبر `dotnet add package Aspose.Pdf`).
* ملف PDF إدخال موجود في `YOUR_DIRECTORY/input.pdf`.

## الخطوة 1: تحميل مستند PDF

العملية الأولى تفتح ملف PDF المصدر داخل كتلة `using` بحيث يتم تحرير مقبض الملف تلقائيًا.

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

**لماذا هذا مهم:** تحميل المستند يُنشئ تمثيلًا في الذاكرة يُظهر الصفحات والموارد وكائنات COS منخفضة المستوى المطلوبة لتعديل حالة الرسومات.

## الخطوة 2: استرجاع الصفحة الأولى وقاموس مواردها

تخزن صفحة PDF مواردها (الخطوط، الصور، حالات الرسومات، إلخ) في قاموس مرتبط بكائن الصفحة.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**شرح:** `DictionaryEditor` يوفر وصولًا مريحًا قائمًا على الفهرس إلى قاموس COS الأساسي. خاصية `Resources` تحتوي على إدخالات مثل `Font`، `XObject`، و `ExtGState`.

## الخطوة 3: الوصول إلى إدخال ExtGState (أو إنشاؤه)

قد يكون مفتاح `ExtGState` موجودًا بالفعل. إذا لم يكن كذلك، يقوم Aspose.Pdf بإنشاء قاموس فارغ لك.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**لماذا هذه الخطوة ضرورية:** **قاموس ExtGState** هو المكان الذي تعيش فيه كائنات حالة الرسومات المخصصة. كل إدخال يُشار إليه لاحقًا بالاسم (مثال: `GS0`) داخل تدفقات المحتوى.

## الخطوة 4: بناء قاموس حالة رسومات جديد

يحتوي قاموس حالة الرسومات على معلمات تؤثر على عملية الرسم. في هذا المثال نحدد:

* `CA` – شفافية الخط (1 = غير شفاف تمامًا).
* `ca` – شفافية التعبئة (0.5 = 50 % شفافة).
* `BM` – وضع المزج (`Normal`).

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

**ملاحظة:** المفاتيح تتبع مواصفة PDF (§8.4.5). `CA` و `ca` يتحكمان في ثابت ألفا للخطوط والعمليات غير الخطية على التوالي. `BM` يحدد وضع المزج المستخدم أثناء الرسم.

## الخطوة 5: إدراج حالة الرسومات المخصصة تحت اسم فريد

يمكنك اختيار أي اسم لا يتعارض مع الإدخالات الموجودة. هنا نستخدم `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**النتيجة:** قاموس موارد الصفحة يحتوي الآن على إدخال `/GS0` يمكن الإشارة إليه باستخدام معامل `gs` داخل أي تدفق محتوى.

## الخطوة الاختيارية 6: تطبيق حالة الرسومات المخصصة على عملية رسم

إذا أردت رؤية التأثير فورًا، أضف مستطيلًا بسيطًا يستخدم الحالة الجديدة.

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

**شرح:** `SetExtGraphicsState` يدرج معامل `gs` بالاسم `GS0`. المستطيل التالي يُملأ بشفافية 50 % بسبب قيمة `ca` التي عرّفناها.

## الخطوة 7: حفظ ملف PDF المعدل

أخيرًا، اكتب المستند المحدث إلى ملف جديد.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

عند فتح `output.pdf` في عارض PDF، أي محتوى يُرسم باستخدام `GS0` سيظهر بالشفافية ووضع المزج المحددين.

### النتيجة المتوقعة

* يحتوي الملف `output.pdf` على الصفحات الأصلية بالإضافة إلى، إذا نفذت الخطوة الاختيارية، مستطيل أحمر يُعرض بشفافية 50 %.
* قاموس موارد الصفحة الآن يتضمن إدخالًا مشابهًا لـ:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

هذا يؤكد أن **حالة الرسومات المخصصة** قد أضيفت بنجاح.

## أسئلة شائعة وحالات خاصة

| السؤال | الجواب |
|----------|--------|
| **ماذا لو لم تكن للصفحة إدخال ExtGState؟** | `DictionaryEditor["ExtGState"]` ينشئ تلقائيًا قاموسًا فارغًا، لذا يمكنك إضافة الإدخالات بأمان دون فحص مسبق. |
| **هل يمكن إعادة استخدام نفس حالة الرسومات على صفحات متعددة؟** | نعم. أنشئ القاموس مرة واحدة وأضف إشارة إلى كل صفحة في قاموس `/ExtGState` الخاص بها، أو أضف نفس الإدخال إلى موارد كل صفحة. |
| **هل أحتاج إلى إغلاق المستند يدويًا؟** | جملة `using` تُصرف كائن `Document`، مما يفرغ جميع التغييرات ويحرر مقبض الملف. |
| **ما هي أوضاع المزج المدعومة؟** | PDF 1.4+ يعرّف `Normal`، `Multiply`، `Screen`، `Overlay`، `Darken`، `Lighten`، `ColorDodge`، `ColorBurn`، `HardLight`، `SoftLight`، `Difference`، `Exclusion`، `Hue`، `Saturation`، `Color`، و `Luminosity`. استخدم أيًا من هذه الأسماء كقيمة لمفتاح `BM`. |
| **كيف يختلف هذا عن استخدام API عالي المستوى؟** | API عالي المستوى (مثل `PdfPage.AddImage`) يُجرد حالة الرسومات. تعديل قاموس COS يمنحك تحكمًا دقيقًا في معلمات العرض التي لا يُظهرها API عالي المستوى. |

## ملخص

أنت الآن تعرف كيفية **إنشاء حالة رسومات مخصصة** في ملف PDF باستخدام Aspose.Pdf، تعديل قاموس ExtGState، تعريف معلمات الشفافية ووضع المزج، وحفظ التغييرات. تُتيح لك هذه التقنية تنفيذ تأثيرات عرض متقدمة مثل الطبقات الشفافة، عمليات المزج المخصصة، والتحكم في الرسومات على مستوى كل كائن.

## الخطوات التالية

* استكشف مفاتيح حالة الرسومات الأخرى مثل `LW` (عرض الخط) أو `LC` (نهاية الخط) لتخصيص الخطوط أكثر. *(الكلمة الثانوية: Aspose.Pdf ExtGState editing)*
* اجمع حالات مخصصة متعددة لبناء مكتبة من ملفات تعريف العرض القابلة لإعادة الاستخدام. *(الكلمة الثانوية: PDF graphics state dictionary)*
* استخدم معامل `SetExtGraphicsState` مع رسم النص لتحقيق تأثيرات العلامة المائية مع شفافية مُتحكم بها. *(الكلمة الثانوية: PDF transparency settings)*
* راجع توثيق Aspose.Pdf حول **التلاعب منخفض المستوى بـ COS** للحصول على رؤى أعمق حول بنية PDF الداخلية. *(الكلمة الثانوية: modify PDF resources dictionary)*

لا تتردد في تعديل الكود للوثائق متعددة الصفحات، قيم شفافية مختلفة، أو أوضاع مزج بديلة. سيوضح التجريب الإمكانات الكاملة لحالات الرسومات المخصصة في سير عمل PDF الخاص بك.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تُبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}