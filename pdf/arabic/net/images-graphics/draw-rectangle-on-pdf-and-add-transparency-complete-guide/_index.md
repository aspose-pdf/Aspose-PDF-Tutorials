---
category: general
date: 2026-12-20
description: ارسم مستطيلًا على ملف PDF وأضف الشفافية باستخدام Aspose.Pdf لـ .NET.
  تعلم الخطوات الدقيقة، الكود والنصائح لتصميم مستطيل أصفر شبه شفاف.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: ar
lastmod: 2026-12-20
og_description: ارسم مستطيلًا على ملف PDF بنسبة شفافية 50٪ باستخدام Aspose.Pdf لـ
  .NET. يوضح هذا الدرس الشيفرة الدقيقة ويشرح لماذا كل استدعاء مهم.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: ارسم مستطيلًا على ملف PDF وأضف الشفافية – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  headline: draw rectangle on pdf and add transparency – complete guide
  type: TechArticle
- description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
    Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
  name: draw rectangle on pdf and add transparency – complete guide
  steps:
  - name: Load the document.
    text: Load the document.
  - name: Add an `ExtGState` with the desired opacity.
    text: Add an `ExtGState` with the desired opacity.
  - name: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
    text: Create a `Rectangle` shape, assign the graphics state, and add it to the
      page.
  - name: Save the document.
    text: Save the document.
  type: HowTo
tags:
- PDF manipulation
- C#
- Aspose.Pdf
title: رسم مستطيل على ملف PDF وإضافة الشفافية – دليل كامل
url: /ar/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# رسم مستطيل على PDF وإضافة الشفافية – دليل كامل

إذا كنت بحاجة إلى **draw rectangle on pdf** أثناء **add transparency to pdf**، فإن هذا الدليل يوفر حلاً جاهزًا للتنفيذ. ستتعلم كيفية تحميل ملف PDF موجود، وإنشاء كائن `ExtGState` يحدد الشفافية، ورسم مستطيل أصفر بملء شفاف بنسبة 50 % باستخدام Aspose.Pdf for .NET.

يغطي الدرس كل ما تحتاجه: حزم NuGet المطلوبة، كل سطر من الشيفرة، لماذا حالة الرسومات مهمة، وكيفية تجنب المشكلات الشائعة مثل فقدان إدخالات الموارد أو قيم الشفافية غير الصالحة. في النهاية ستحصل على مثال مستقل يمكنك إدراجه في أي مشروع C#.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* .NET 6.0 SDK أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.7+).  
* Visual Studio 2022 أو أي بيئة تطوير تدعم C#.  
* ترخيص Aspose.Pdf for .NET (التقييم المجاني يعمل للاختبار).  
* ملف PDF باسم `input.pdf` موجود في مجلد يمكنك الإشارة إليه من الكود.

لا توجد مكتبات طرف ثالث إضافية مطلوبة.

## رسم مستطيل على PDF – تحميل المستند

الخطوة الأولى هي فتح ملف PDF المصدر. استخدام عبارة `using` يضمن تحرير المستند بشكل صحيح، مما يمنع حجز الملف.

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

string pdfPath = @"YOUR_DIRECTORY\input.pdf";

using (Document doc = new Document(pdfPath))
{
    // All processing happens inside this block
}
```

*لماذا هذا مهم*: `Document` يمثل ملف PDF بالكامل في الذاكرة. فتحه باستخدام كتلة `using` يضمن تحرير مقبض الملف بمجرد الانتهاء من حفظ التغييرات.

## إضافة شفافية إلى PDF – إنشاء إدخال ExtGState

تستخدم رسومات PDF قاموس **ExtGState** لتخزين معلمات حالة الرسومات مثل الشفافية. Aspose.Pdf يتيح ذلك عبر فئة `ExtGState`، التي تضيفها إلى موارد الصفحة.

```csharp
// Access the first page
Page page = doc.Pages[1];

// Ensure the ExtGState dictionary exists
if (!page.Resources.ExtGState.ContainsKey("GS0"))
{
    // Create a new graphics state with 50 % fill opacity
    ExtGState transparentState = new ExtGState
    {
        FillOpacity = 0.5,   // 0 = fully transparent, 1 = fully opaque
        StrokeOpacity = 1.0, // keep the border fully opaque
        BlendMode = BlendMode.Normal
    };

    // Add the state under the name GS0
    page.Resources.ExtGState["GS0"] = transparentState;
}
```

*لماذا هذا مهم*: خاصية `FillOpacity` تتحكم في مدى شفافية داخل الشكل. ضبطها على 0.5 يجعل ملء المستطيل شفافًا بنسبة 50 %، وهو جوهر **add transparency to pdf**.

### نصيحة عملية

إذا كنت بحاجة إلى نفس الشفافية على عدة كائنات، أعد استخدام إدخال `GS0` نفسه بدلاً من إنشاء `ExtGState` جديد. هذا يقلل من حجم الملف ويحافظ على ترتيب قاموس الموارد.

## إنشاء الرسم البياني للمستطيل

الآن يمكننا رسم الشكل. نربط المستطيل بحالة الرسومات التي عرفناها للتو عن طريق ضبط خاصية `GraphicsState`.

```csharp
// Define the rectangle dimensions (lower‑left x, lower‑left y, upper‑right x, upper‑right y)
Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
{
    FillColor = Color.Yellow,   // Visible color before transparency is applied
    Border = new BorderInfo(BorderSide.All, 1), // Optional thin border
    GraphicsState = "GS0"       // Use the opacity settings we added earlier
};

// Add the rectangle to the page's paragraphs collection
page.Paragraphs.Add(rect);
```

*لماذا هذا مهم*: بضبط `GraphicsState = "GS0"` نخبر مُعالج PDF باستخدام قيم الشفافية المحددة مسبقًا. يظهر المستطيل أصفر، لكن الملء يحترم الشفافية بنسبة 50 %.

### حالة خاصة

إذا ظهر المستطيل غير شفاف تمامًا، تحقق من أن إدخال `ExtGState` قد أُضيف بشكل صحيح إلى `page.Resources.ExtGState`. بعض ملفات PDF تحتوي على قواميس موارد متعددة (مثلًا لـ XObjects)؛ تأكد من تعديل القاموس الخاص بالصفحة المستهدفة.

## حفظ ملف PDF المعدل

أخيرًا، اكتب المستند المحدث إلى القرص.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

بعد تشغيل البرنامج، افتح `output.pdf`. يجب أن ترى مستطيلًا أصفرًا يكون داخله شبه شفاف، مما يسمح للمحتوى الموجود تحته بالظهور.

## مثال كامل وقابل للتنفيذ

بجمع كل شيء معًا، إليك ملفًا واحدًا يمكنك تجميعه وتشغيله.

```csharp
using System;
using System.Drawing;
using Aspose.Pdf;
using Aspose.Pdf.Drawing;

class Program
{
    static void Main()
    {
        // Adjust these paths to your environment
        string pdfPath = @"YOUR_DIRECTORY\input.pdf";
        string outputPath = @"YOUR_DIRECTORY\output.pdf";

        using (Document doc = new Document(pdfPath))
        {
            // -------------------------------------------------
            // Step 1: Load the first page
            // -------------------------------------------------
            Page page = doc.Pages[1];

            // -------------------------------------------------
            // Step 2: Ensure an ExtGState entry exists
            // -------------------------------------------------
            if (!page.Resources.ExtGState.ContainsKey("GS0"))
            {
                ExtGState transparentState = new ExtGState
                {
                    FillOpacity = 0.5,
                    StrokeOpacity = 1.0,
                    BlendMode = BlendMode.Normal
                };
                page.Resources.ExtGState["GS0"] = transparentState;
            }

            // -------------------------------------------------
            // Step 3: Define and draw the rectangle
            // -------------------------------------------------
            Aspose.Pdf.Drawing.Rectangle rect = new Aspose.Pdf.Drawing.Rectangle(100, 500, 200, 600)
            {
                FillColor = Color.Yellow,
                Border = new BorderInfo(BorderSide.All, 1),
                GraphicsState = "GS0"
            };
            page.Paragraphs.Add(rect);

            // -------------------------------------------------
            // Step 4: Save the modified PDF
            // -------------------------------------------------
            doc.Save(outputPath);
        }

        Console.WriteLine($"PDF saved to {outputPath}");
    }
}
```

**الناتج المتوقع**

تشغيل البرنامج ينشئ `output.pdf`. افتحه في أي عارض PDF وسترى مستطيلًا أصفرًا يكون داخله شفافًا بنسبة 50 %، كاشفًا أي نص أو صور تحته.

## الخلاصة

أنت الآن تعرف كيف **draw rectangle on pdf** و **add transparency to pdf** باستخدام Aspose.Pdf for .NET. الخطوات الأساسية هي:

1. تحميل المستند.  
2. إضافة `ExtGState` بالشفافية المطلوبة.  
3. إنشاء شكل `Rectangle`، تعيين حالة الرسومات، وإضافته إلى الصفحة.  
4. حفظ المستند.

من هنا يمكنك تجربة ألوان مختلفة، مستويات شفافية مختلفة، أو أشكال أخرى (إهليلجات، مضلعات). يمكنك أيضًا استكشاف دمج حالات رسومات متعددة لتأثيرات طبقية معقدة. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [رسم مستطيل على PDF باستخدام Aspose.Pdf API في C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [إنشاء مستند PDF في C# – إضافة صفحة إلى PDF ورسم مستطيل](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [رسم خطوط مائلة في PDF باستخدام Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}