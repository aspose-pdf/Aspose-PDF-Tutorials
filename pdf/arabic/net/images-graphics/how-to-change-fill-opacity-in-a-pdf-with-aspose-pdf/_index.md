---
category: document-processing
date: 2026-12-28
description: تعلم كيفية تغيير شفافية التعبئة في ملف PDF باستخدام Aspose.PDF، وحفظ
  ملفات PDF المعدلة، وتطبيق وضع الدمج للشفافية المخصصة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: ar
lastmod: 2026-12-28
og_description: غيّر شفافية التعبئة في ملف PDF، احفظ ملف PDF المعدل، وطبق وضع الدمج
  باستخدام Aspose.PDF. اتبع هذا المثال الكامل للتحكم في شفافية PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: تغيير شفافية التعبئة في ملف PDF باستخدام Aspose.PDF – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-28'
  description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  headline: How to change fill opacity in a PDF with Aspose.PDF
  type: TechArticle
- description: Learn how to change fill opacity in a PDF using Aspose.PDF, save modified
    PDF files, and apply blend mode for custom transparency.
  name: How to change fill opacity in a PDF with Aspose.PDF
  steps:
  - name: Pro tip
    text: If you need multiple opacity settings, create additional entries (`GS1`,
      `GS2`, …) and reference the appropriate key in the content stream.
  - name: Expected output
    text: 'Running the program prints a confirmation line:'
  - name: How does this differ from using `PdfCanvas`?
    text: '`PdfCanvas` offers high‑level drawing methods but abstracts away the low‑level
      graphics‑state dictionary. Editing `ExtGState` directly (as shown) gives you
      fine‑grained control over **change pdf transparency** for any existing content,
      not just newly drawn objects.'
  - name: What if the PDF already contains an `ExtGState` entry named `GS0`?
    text: Assigning a new entry with the same key overwrites the previous definition.
      If you want to preserve the original, choose a different key (e.g., `GS1`) and
      reference that key in your content stream.
  - name: Can I change opacity for only a subset of objects on the page?
    text: Yes. Insert `q` (save graphics state) before the objects you want to affect,
      apply `GS0 gs`, draw the objects, then `Q` (restore graphics state). This isolates
      the opacity change to the selected drawing commands.
  - name: Is the `GraphicsState` class available in all Aspose.PDF versions?
    text: '`GraphicsState` has been part of Aspose.PDF for .NET since version 21.12.
      If you are using an older version, upgrade to the latest package to access the
      properties shown above.'
  type: HowTo
tags:
- Aspose.PDF
- C#
- PDF manipulation
title: كيفية تغيير شفافية التعبئة في ملف PDF باستخدام Aspose.PDF
url: /ar/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تغيير شفافية التعبئة في ملف PDF باستخدام Aspose.PDF

إذا كنت بحاجة إلى **تغيير شفافية التعبئة** في ملف PDF موجود، فإن هذا الدليل يقدم حلاً كاملاً وقابلاً للتنفيذ. ستتعلم كيفية تعديل شفافية التعبئة، تطبيق وضع المزج، و**حفظ ملفات PDF المعدلة** باستخدام مكتبة Aspose.PDF لـ .NET.

تغيير شفافية التعبئة هو طلب شائع عندما تريد إنشاء علامات مائية، وضع رسومات فوق بعضها، أو إضافة تظليل خفيف. الخطوات أدناه تغطي كل شيء من إعداد المشروع إلى التحقق من ملف PDF الناتج.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

* .NET 6.0 SDK أو أحدث مثبت  
* Visual Studio 2022 (أو أي بيئة تطوير C# أخرى)  
* ترخيص Aspose.PDF for .NET أو مفتاح تقييم مجاني  
* ملف PDF باسم `input.pdf` موجود في مجلد يمكنك الإشارة إليه من الكود  

هذه المتطلبات هي الحد الأدنى؛ الكود يعمل على Windows و macOS و Linux لأن Aspose.PDF مستقل عن النظام الأساسي.

## الخطوة 1: إنشاء مشروع وحدة تحكم C# جديد

افتح الطرفية أو موجه أوامر Visual Studio وشغّل:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

أمر `dotnet add package` يجلب أحدث نسخة مستقرة من Aspose.PDF، والتي تدعم قاموس graphics‑state المطلوب لـ **تغيير شفافية PDF**.

## الخطوة 2: تحميل مستند PDF

استبدل `YOUR_DIRECTORY/` بالمسار المطلق أو النسبي الذي يحتوي على `input.pdf`.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Subsequent steps are placed inside this using block
        }
    }
}
```

تحميل المستند داخل كتلة `using` يضمن تحرير جميع مقابض الملفات تلقائيًا بعد انتهاء العملية.

## الخطوة 3: إنشاء كائن graphics‑state بالشفافية المطلوبة

تُظهر Aspose.PDF الفئة `GraphicsState`، التي تتطابق مباشرةً مع قاموس PDF **ExtGState**. يمكنك ضبط شفافية التعبئة (`FillOpacity`)، شفافية الحد (`StrokeOpacity`)، ووضع المزج (`BlendMode`) على هذا الكائن.

```csharp
// Inside the using block
Page firstPage = pdfDocument.Pages[1];

// Define a new graphics state
var gs = new GraphicsState
{
    FillOpacity = 0.5,          // 50 % transparent fill
    StrokeOpacity = 1.0,        // Fully opaque stroke
    BlendMode = BlendMode.Normal // Standard blend mode; change to Multiply, Screen, etc.
};

// Add the graphics state to the page's resources dictionary
firstPage.Resources.ExtGState["GS0"] = gs;
```

* `FillOpacity` يتحكم في شفافية المسارات المملوءة – هذا هو **تغيير شفافية التعبئة** الذي طلبته.  
* `StrokeOpacity` يتحكم في شفافية المسارات ذات الحد.  
* `BlendMode` يتيح لك تطبيق وضع مزج مخصص؛ `Normal` هو الوضع الافتراضي، لكن يمكنك استبداله بأي اسم معيار PDF مثل `Multiply` أو `Overlay`.

### نصيحة احترافية
إذا كنت بحاجة إلى إعدادات شفافية متعددة، أنشئ مدخلات إضافية (`GS1`, `GS2`, …) وأشر إلى المفتاح المناسب في تدفق المحتوى.

## الخطوة 4: استخدام حالة الرسومات في تدفق المحتوى (اختياري)

لرؤية التأثير فورًا، يمكنك رسم مستطيل شبه شفاف يستخدم حالة الرسومات الجديدة. تسمح لك الفئة `ContentStream` بإنشاء عمليات PDF منخفضة المستوى.

```csharp
// Build a content stream that uses the new graphics state
var cs = new ContentStream(pdfDocument);

// Save the current graphics state
cs.Operators.Add(new Operator("q"));

// Set the custom graphics state (GS0)
cs.Operators.Add(new Operator("GS0 gs"));

// Set fill color (RGB) – a soft blue
cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));

// Define a rectangle (x y width height)
cs.Operators.Add(new Operator("100 500 200 100 re"));

// Fill the rectangle using the current graphics state
cs.Operators.Add(new Operator("f"));

// Restore the previous graphics state
cs.Operators.Add(new Operator("Q"));

// Attach the content stream to the first page
firstPage.Contents.Add(cs);
```

إذا كنت بحاجة فقط لتعديل الكائنات الموجودة، يمكنك تحرير تدفق المحتوى الأصلي بدلاً من إضافة واحد جديد. هذا النهج أكثر تقدماً ومغطى في قسم **مثال Aspose PDF** أدناه.

## الخطوة 5: حفظ ملف PDF المعدل

أخيرًا، احفظ المستند المحدث إلى ملف جديد:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

طريقة `Save` تستبدل أي ملف موجود بنفس الاسم، لذا يمكنك أيضًا استخدام اسم الملف الأصلي إذا رغبت في استبدال المصدر.

### النتيجة المتوقعة

تشغيل البرنامج يطبع سطر تأكيد:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

فتح `output.pdf` يظهر الصفحة الأصلية بالإضافة إلى مستطيل أزرق شبه شفاف (إذا أضفت تدفق المحتوى الاختياري). شفافية تعبئة المستطيل هي 50 %، مما يثبت نجاح عملية **تغيير شفافية التعبئة**.

## الكود الكامل – مثال **Aspose PDF** كامل

انسخ الكود التالي إلى ملف `Program.cs` الخاص بك، عدل مسار `pdfDir`، وشغّله دون أي تغييرات أخرى.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;

class Program
{
    static void Main()
    {
        // Step 1: Define the directory that holds the PDF files
        string pdfDir = "YOUR_DIRECTORY/";

        // Step 2: Load the existing PDF document
        using (var pdfDocument = new Document(pdfDir + "input.pdf"))
        {
            // Step 3: Get the first page and create a graphics‑state object
            Page firstPage = pdfDocument.Pages[1];
            var gs = new GraphicsState
            {
                FillOpacity = 0.5,          // 50 % fill opacity
                StrokeOpacity = 1.0,        // Fully opaque stroke
                BlendMode = BlendMode.Normal
            };
            firstPage.Resources.ExtGState["GS0"] = gs;

            // Step 4: (Optional) draw a rectangle that uses the new graphics state
            var cs = new ContentStream(pdfDocument);
            cs.Operators.Add(new Operator("q"));
            cs.Operators.Add(new Operator("GS0 gs"));
            cs.Operators.Add(new Operator("0.1 0.1 0.5 rg"));
            cs.Operators.Add(new Operator("100 500 200 100 re"));
            cs.Operators.Add(new Operator("f"));
            cs.Operators.Add(new Operator("Q"));
            firstPage.Contents.Add(cs);

            // Step 5: Save the updated PDF
            pdfDocument.Save(pdfDir + "output.pdf");
            Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
        }
    }
}
```

تشغيل هذا البرنامج ينتج ملف `output.pdf` يحتوي على نفس صفحات `input.pdf` بالإضافة إلى تغييرات الشفافية التي حددتها.

## أسئلة شائعة وتعامل مع الحالات الطرفية

### كيف يختلف هذا عن استخدام `PdfCanvas`؟

`PdfCanvas` يوفر طرق رسم عالية المستوى لكنه يخفِّي القاموس منخفض المستوى للرسومات. تعديل `ExtGState` مباشرة (كما هو موضح) يمنحك تحكمًا دقيقًا في **تغيير شفافية PDF** لأي محتوى موجود، وليس فقط الكائنات المرسومة حديثًا.

### ماذا لو كان ملف PDF يحتوي بالفعل على مدخل `ExtGState` باسم `GS0`؟

إضافة مدخل جديد بنفس المفتاح سيستبدل التعريف السابق. إذا أردت الحفاظ على الأصلي، اختر مفتاحًا مختلفًا (مثلاً `GS1`) وأشر إلى ذلك المفتاح في تدفق المحتوى.

### هل يمكنني تغيير الشفافية لمجموعة فرعية فقط من الكائنات في الصفحة؟

نعم. أدخل `q` (حفظ حالة الرسومات) قبل الكائنات التي تريد التأثير عليها، طبق `GS0 gs`، ارسم الكائنات، ثم `Q` (استعادة حالة الرسومات). هذا يعزل تغيير الشفافية للأوامر الرسومية المختارة.

### هل الفئة `GraphicsState` متاحة في جميع إصدارات Aspose.PDF؟

`GraphicsState` جزء من Aspose.PDF for .NET منذ الإصدار 21.12. إذا كنت تستخدم نسخة أقدم، قم بالترقية إلى أحدث حزمة للوصول إلى الخصائص المذكورة أعلاه.

## الخلاصة

أنت الآن تعرف كيف **تغيير شفافية التعبئة** في ملف PDF باستخدام Aspose.PDF، وكيف **تطبيق وضع المزج**، وكيف **حفظ ملفات PDF المعدلة** بأمان. يوضح المثال كلًا من التلاعب منخفض المستوى بقاموس graphics‑state وإضافة تدفق محتوى اختياري لتصوير التأثير.

بعد ذلك، استكشف المواضيع ذات الصلة مثل **تغيير شفافية الحد**، **إضافة علامات مائية صورية مع الشفافية**، أو **معالجة دفعات متعددة من ملفات PDF**. كل منها يبني على أساسيات `GraphicsState` نفسها التي تعلمتها للتو. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Change PDF Opacity with Aspose.PDF – Complete C# Guide](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [How to change PDF transparency in C# using Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [How to Change Stamp Positions in PDFs Using Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}