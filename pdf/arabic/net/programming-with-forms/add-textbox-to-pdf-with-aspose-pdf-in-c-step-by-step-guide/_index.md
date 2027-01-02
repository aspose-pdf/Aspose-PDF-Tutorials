---
category: document-processing
date: 2027-01-01
description: إضافة مربع نص إلى PDF باستخدام Aspose.PDF لـ .NET. تعلّم كيفية تحميل
  ملف PDF موجود، وإنشاء حقل نموذج PDF، وحفظ المستند المحدث.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add textbox to pdf
- create pdf form field
- load existing pdf
- save updated pdf
- how to add textbox
language: ar
lastmod: 2027-01-01
og_description: إضافة مربع نص إلى PDF باستخدام Aspose.PDF لـ .NET. يوضح هذا الدليل
  كيفية تحميل ملف PDF موجود، وإنشاء حقل نموذج، وحفظ الملف المحدث.
og_image_alt: Screenshot of a textbox added to a PDF form using Aspose.PDF
og_title: إضافة مربع نص إلى PDF باستخدام Aspose.PDF – دليل كامل بلغة C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add textbox to PDF using Aspose.PDF for .NET. Learn how to load an
    existing PDF, create a PDF form field, and save the updated document.
  headline: Add textbox to PDF with Aspose.PDF in C# – step‑by‑step guide
  type: TechArticle
tags:
- PDF
- Aspose.PDF
- C#
- FormField
title: إضافة مربع نص إلى PDF باستخدام Aspose.PDF في C# – دليل خطوة بخطوة
url: /ar/net/programming-with-forms/add-textbox-to-pdf-with-aspose-pdf-in-c-step-by-step-guide/
---

# إضافة مربع نص إلى PDF باستخدام Aspose.PDF في C#

إذا كنت بحاجة إلى **إضافة مربع نص إلى PDF** برمجياً، فإن هذا الدليل يشرح لك العملية بالكامل باستخدام Aspose.PDF لـ .NET. ستتعلم كيفية **تحميل PDF موجود**، إنشاء **حقل نموذج PDF**، و **حفظ PDF المحدث** ببضع استدعاءات API فقط.

سترى مثالًا قابلاً للتنفيذ بالكامل، وتفهم لماذا كل استدعاء مهم، وتحصل على نصائح للتعامل مع عدة عناصر واجهة (widgets)، صفحات مختلفة، ومشكلات شائعة. لا حاجة إلى وثائق خارجية—كل ما تحتاجه موجود هنا.

## ما ستتعلمه

- كيفية **تحميل ملفات PDF الموجودة** بأمان.  
- كيفية **إنشاء حقل نموذج PDF** (`TextBoxField`).  
- كيفية إضافة تعليقات توضيحية إضافية (widget) بحيث يظهر نفس مربع النص في عدة مواقع.  
- الطريقة الصحيحة **لحفظ ملفات PDF المحدثة** دون إتلاف المستند.  
- نصائح عملية للأداء، الأمان، وتنسيق الشكل.

**المتطلبات المسبقة**: Visual Studio 2022 (أو أحدث)، .NET 6 أو أحدث، ورخصة Aspose.PDF لـ .NET (الإصدار التجريبي المجاني يكفي للتعلم).

---

## إضافة مربع نص إلى PDF – الخطوة 1: تحميل المستند الموجود

العملية الأولى تفتح ملف المصدر. تقوم Aspose.PDF بقراءة PDF إلى الذاكرة حتى تتمكن من تعديل كائناته.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

 // Load an existing PDF (or create a new one if the file does not exist)
Document document = new Document(@"C:\PDFs\input.pdf");
```

**لماذا هذا مهم** – تحميل الملف ينشئ كائن `Document` يحتوي على الصفحات، الموارد، ومجموعة النماذج الداخلية. إذا كان الملف مفقودًا، ترمي Aspose.PDF استثناء `FileNotFoundException`، لذا تحقق من المسار.

### فحص بصري

في الأسفل لقطة شاشة للـ PDF بعد تحميله ولكن قبل أي تعديل.

![مثال إضافة مربع نص إلى PDF](add-textbox-to-pdf.png "مثال إضافة مربع نص إلى PDF")

*نص بديل: “Add textbox to PDF example” يعزز الكلمة المفتاحية الأساسية لتحسين الوصول وتحسين محركات البحث.*

---

## إنشاء حقل نموذج PDF – الخطوة 2: تعريف مربع النص

مربع النص في PDF يُمثَّل بـ `TextBoxField`. يجب تحديد موقعه، حجمه، واسم جزئي فريد.

```csharp
// Create a TextBoxField with its primary widget (first appearance)
TextBoxField textBox = new TextBoxField(
    document.Pages[1],                     // 1‑based page index
    new Rectangle(100, 700, 300, 720))    // lower‑left (x,y) – upper‑right (x,y)
{
    PartialName = "myTextBox"
};
```

**لماذا نضبط هذه الخصائص**

* `document.Pages[1]` – يضع الحقل في الصفحة الأولى.  
* `Rectangle` – يحدد إحداثيات الزاوية السفلية اليسرى والعلوية اليمنى؛ عدّل لتحديد موقع مربع النص.  
* `PartialName` – المعرف المستخدم عند إرسال بيانات النموذج؛ يجب أن يكون فريدًا داخل المستند.

إذا كنت بحاجة إلى مربع النص في صفحة مختلفة، استبدل `Pages[1]` بالفهرس المناسب.

---

## إضافة تعليقات توضيحية إضافية (اختياري) – الخطوة 3

يمكن لحقل نموذج واحد أن يمتلك تمثيلات بصرية متعددة، تُسمى **widgets**. إضافة widgets تسمح لنفس مربع النص بالظهور في عدة مواقع دون تكرار البيانات.

```csharp
// Widget 1 – second appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 650, 300, 670)));

// Widget 2 – third appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 600, 300, 620)));
```

**متى تستخدم widgets**

* **حقول مكررة** – عقود حيث تظهر نفس المعلومات في صفحات متعددة.  
* **أنماط بصرية مختلفة** – يمكنك تغيير لون الحدود أو الخلفية لكل widget دون التأثير على البيانات الأساسية.

إذا كنت تحتاج فقط إلى مربع نص واحد، يمكنك تخطي هذه الخطوة.

---

## حفظ PDF المحدث – الخطوة 4: كتابة التغييرات إلى القرص

بعد تكوين الحقل (وأي widgets)، أضف الحقل إلى مجموعة نماذج المستند واحفظ الملف.

```csharp
// Register the textbox with the document’s AcroForm
document.Form.Add(textBox);

// Save the updated PDF
document.Save(@"C:\PDFs\output.pdf");
```

**لماذا نستدعي `Form.Add` قبل `Save`** – مجموعة `Form` تحتفظ بجميع العناصر التفاعلية. إضافة الحقل تسجّله في قاموس AcroForm للمستند. إذا استدعيت `Save` دون إضافة الحقل، سيُكتب PDF دون تغيير.

---

## مثال كامل قابل للتنفيذ

انسخ، الصق، وشغّل الكود أدناه لرؤية سير العمل الكامل في التنفيذ.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

class Program
{
    static void Main()
    {
        // 1. Load the source PDF
        Document document = new Document(@"C:\PDFs\input.pdf");

        // 2. Create a textbox field with its primary widget
        TextBoxField textBox = new TextBoxField(
            document.Pages[1],
            new Rectangle(100, 700, 300, 720))
        {
            PartialName = "myTextBox"
        };

        // 3. (Optional) Add extra widget annotations for additional appearances
        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 650, 300, 670)));

        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 600, 300, 620)));

        // 4. Register the textbox with the form collection
        document.Form.Add(textBox);

        // 5. Save the updated PDF
        document.Save(@"C:\PDFs\output.pdf");

        Console.WriteLine("Textbox added and PDF saved successfully.");
    }
}
```

**النتيجة المتوقعة** – بعد تشغيل البرنامج، يحتوي `output.pdf` على ثلاثة مربعات نص متطابقة باسم `myTextBox`. فتح الملف في Adobe Acrobat Reader يظهر أن إدخال نص في أي نسخة يحدّث جميع النسخ الأخرى، مما يؤكد أن الـ widgets تشترك في نفس القيمة الأساسية.

---

## الأسئلة الشائعة والحالات الخاصة

| السؤال | الإجابة |
|----------|--------|
| *هل يمكنني إضافة مربع نص إلى PDF لا يحتوي على نموذج موجود؟* | نعم. إضافة الحقل الأول ينشئ تلقائيًا قاموس AcroForm. |
| *ماذا لو كان PDF يحتوي على عدة صفحات؟* | استخدم `document.Pages[n]` حيث `n` هو رقم الصفحة المستهدفة. يمكن إعادة استخدام نفس `TextBoxField` عبر الصفحات بإضافة widgets إلى كل صفحة. |
| *كيف أضبط قيمة افتراضية؟* | عيّن `textBox.Value = "Default text";` قبل استدعاء `document.Form.Add`. |
| *هل أحتاج إلى رخصة لتشغيل هذا الكود؟* | رخصة تجريبية تكفي للتطوير والاختبار. الاستخدام في الإنتاج يتطلب رخصة مدفوعة لإزالة علامة التقييم. |
| *ماذا عن التوافق مع PDF/A؟* | بعد إضافة الحقول، استدعِ `document.Convert(new PdfAConversionOptions(PdfAStandard.PdfA1b));` قبل الحفظ. |

---

## نصائح احترافية

- **الأداء** – When processing many PDFs, reuse a single `

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Add Textbox Field Aspose Pdf Net](/pdf/spanish/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/german/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/french/net/forms-annotations/add-textbox-field-aspose-pdf-net/)