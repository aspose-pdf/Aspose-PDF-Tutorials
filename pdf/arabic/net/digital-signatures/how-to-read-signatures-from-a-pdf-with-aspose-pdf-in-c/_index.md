---
category: document-processing
date: 2027-01-01
description: كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF في C# – سرد وطباعة
  جميع أسماء التوقيعات بسرعة لأغراض التحقق.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to read signatures from a PDF with Aspose.PDF
- list PDF signatures
- print signature names
- read signed PDF
- Aspose.PDF signature extraction
- C# PDF signature verification
language: ar
lastmod: 2027-01-01
og_description: كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF في C#. تعلم كيفية
  سرد وطباعة والتحقق من توقيعات PDF مع مثال كامل قابل للتنفيذ.
og_image_alt: Console output showing signature names extracted from a PDF document
  in C#
og_title: كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF – دليل C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: How to read signatures from a PDF with Aspose.PDF in C# – list and
    print all signature names quickly for verification tasks.
  headline: How to read signatures from a PDF with Aspose.PDF in C#
  type: TechArticle
- description: How to read signatures from a PDF with Aspose.PDF in C# – list and
    print all signature names quickly for verification tasks.
  name: How to read signatures from a PDF with Aspose.PDF in C#
  steps:
  - name: Load the signed PDF document.
    text: Load the signed PDF document.
  - name: Retrieve the collection of signature names.
    text: Retrieve the collection of signature names.
  - name: Iterate through the collection and **print each signature name**.
    text: Iterate through the collection and **print each signature name**.
  type: HowTo
tags:
- Aspose.PDF
- C#
- PDF signatures
title: كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF في C#
url: /ar/net/digital-signatures/how-to-read-signatures-from-a-pdf-with-aspose-pdf-in-c/
---

# كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF في C#

قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF هي متطلب شائع عندما تحتاج إلى التحقق من أصالة المستند. في هذا البرنامج التعليمي ستحصل على حل كامل وجاهز للتنفيذ يقوم **بسرد جميع أسماء التوقيعات** ويطبعها على وحدة التحكم. سواءً كنت تبني أداة تدقيق أو خط أنابيب معالجة دفعات، فإن الخطوات أدناه تغطي كل ما تحتاجه.

سنستخدم مكتبة Aspose.PDF for .NET، التي توفر API نظيفة للعمل مع ملفات PDF الموقعة. بحلول نهاية الدليل ستتمكن من **قائمة توقيعات PDF**، **طباعة أسماء التوقيعات**، و**قراءة ملفات PDF الموقعة** برمجياً. لا تحتاج إلى أدوات إضافية أو فحص يدوي.

## المتطلبات المسبقة

* .NET 6.0 SDK أو أحدث مثبت  
* ترخيص صالح لـ **Aspose.PDF for .NET** (الإصدار التجريبي المجاني يعمل للاختبار)  
* ملف PDF موقع (مثال، `signed.pdf`) موجود في مجلد معروف  
* بيئة تطوير متكاملة مثل Visual Studio 2022 أو VS Code  

إذا لم تقم بتثبيت Aspose.PDF بعد، أضفه عبر NuGet:

```bash
dotnet add package Aspose.PDF
```

## كيفية قراءة التوقيعات من ملف PDF باستخدام Aspose.PDF

جوهر الحل يتكون من ثلاث خطوات بسيطة:

1. تحميل مستند PDF الموقع.  
2. استرجاع مجموعة أسماء التوقيعات.  
3. التجاوز عبر المجموعة و **طباعة كل اسم توقيع**.

فيما يلي الشيفرة المصدرية الكاملة، تليها شرح سطر بسطر.

```csharp
using System;
using Aspose.Pdf;

namespace PdfSignatureReader
{
    class Program
    {
        static void Main(string[] args)
        {
            // -------------------------------------------------
            // Step 1: Load the signed PDF document
            // -------------------------------------------------
            // Adjust the path to point to your signed PDF file.
            string pdfPath = @"YOUR_DIRECTORY\signed.pdf";

            // The Document class represents the entire PDF file.
            using (Document doc = new Document(pdfPath))
            {
                // -------------------------------------------------
                // Step 2: Retrieve the collection of signature names
                // -------------------------------------------------
                // The Signatures property gives access to all digital
                // signatures embedded in the PDF. The Names property
                // returns a StringCollection containing each signature's
                // logical name.
                var signatureNames = doc.Signatures.Names;

                // -------------------------------------------------
                // Step 3: Print each signature name to the console
                // -------------------------------------------------
                if (signatureNames.Count == 0)
                {
                    Console.WriteLine("No signatures were found in the PDF.");
                    return;
                }

                Console.WriteLine("Signature names found in the PDF:");
                foreach (var name in signatureNames)
                {
                    // Output format: Signature name: <name>
                    Console.WriteLine($"Signature name: {name}");
                }

                // Optional: demonstrate how to access a specific signature
                // for further analysis (e.g., validation status).
                // var firstSignature = doc.Signatures[signatureNames[0]];
                // var validationResult = firstSignature.Validate();
                // Console.WriteLine($"First signature is valid: {validationResult.IsValid}");
            }
        }
    }
}
```

### شرح خطوة بخطوة

| الخطوة | ما يفعله الكود | لماذا يهم |
|------|-------------------|----------------|
| **تحميل PDF** | `new Document(pdfPath)` يقرأ الملف إلى الذاكرة. | لا يمكنك فحص التوقيعات دون تحميل المستند أولاً. |
| **استرجاع الأسماء** | `doc.Signatures.Names` تُعيد `StringCollection`. | المجموعة تُجرد كائنات PDF منخفضة المستوى، وتوفر لك قائمة نظيفة بالأسماء المنطقية. |
| **طباعة الأسماء** | حلقة `foreach` تكتب كل اسم إلى `Console`. | طباعة الأسماء تتيح لك التحقق بسرعة من التوقيعات الموجودة، وهو أمر أساسي لسجلات التدقيق أو عرض واجهة المستخدم. |
| **معالجة الحالة الفارغة** | `if (signatureNames.Count == 0)` يطبع رسالة ودية. | ملفات PDF بدون توقيعات صالحة؛ معالجة هذه الحالة تمنع مخرجات فارغة مربكة. |
| **إضافة اختيارية** | الكود المعلق يوضح كيفية جلب توقيع واحد واستدعاء `Validate()`. | سيناريوهات العالم الحقيقي غالباً ما تتطلب فحص التكامل التشفيري، الطوابع الزمنية، أو تفاصيل الشهادة. |

#### حالة حافة: ملفات PDF المشفرة

إذا كان ملف PDF محمياً بكلمة مرور، قدم كلمة المرور قبل الوصول إلى التوقيعات:

```csharp
var loadOptions = new LoadOptions { Password = "yourPassword" };
using (Document doc = new Document(pdfPath, loadOptions))
{
    // work with signatures
}
```

عدم القيام بذلك سيؤدي إلى رمي `PdfException`. قم بلف عملية التحميل داخل كتلة `try‑catch` للشفرة الإنتاجية.

#### حالة حافة: توقيعات متعددة بنفس الاسم المنطقي

Aspose.PDF يضمن أسماء منطقية فريدة، لكن إذا قمت بإنشاء توقيعات يدوياً قد تواجه تكرارات. `doc.Signatures.Names` لا يزال يُعيد كل إدخال، ويمكنك تمييزها بواسطة الفهرس في المجموعة.

## عينة المخرجات

بافتراض أن `signed.pdf` يحتوي على توقيعين باسم `AuthorSignature` و `ApproverSignature`، ستظهر وحدة التحكم:

```
Signature names found in the PDF:
Signature name: AuthorSignature
Signature name: ApproverSignature
```

إذا كان الملف لا يحتوي على توقيعات، ستظهر:

```
No signatures were found in the PDF.
```

## أسئلة شائعة ونصائح عملية

* **هل يجب إغلاق كائن `Document`؟**  
  `Document` يطبق `IDisposable`، لذا قم بلفه داخل جملة `using` (كما هو موضح) لتنظيف حتمي، خاصةً في الخدمات طويلة التشغيل.

* **هل يمكنني تصفية التوقيعات حسب النوع (مثلاً مرئية مقابل غير مرئية)؟**  
  نعم. بعد استرجاع كائن التوقيع (`doc.Signatures[name]`)، افحص خاصية `SignatureType`.

* **ماذا لو احتجت لتصدير القائمة إلى ملف؟**  
  استبدل استدعاءات `Console.WriteLine` بـ `File.AppendAllText` أو استخدم كاتب CSV للمعالجة اللاحقة.

* **نصيحة أداء:**  
  تحميل ملف PDF هو العملية الأكثر تكلفة. إذا كنت تحتاج فقط إلى بيانات تعريف التوقيع، استخدم `LoadOptions { LoadSignatureData = true }` لتجنب تحليل تدفق المحتوى بالكامل.

## هيكل مشروع كامل قابل للتنفيذ

```
PdfSignatureReader/
│
├─ Program.cs          // contains the code shown above
├─ signed.pdf          // your test PDF (not committed to source control)
└─ PdfSignatureReader.csproj
```

`PdfSignatureReader.csproj` (مستهدف .NET 6.0):

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Aspose.PDF" Version="23.9.0" />
  </ItemGroup>
</Project>
```

شغّل البرنامج باستخدام:

```bash
dotnet run --project PdfSignatureReader.csproj
```

يجب أن ترى أسماء التوقيعات مطبوعة كما هو موضح سابقاً.

## الخطوات التالية – توسيع الحل

الآن بعد أن يمكنك **قائمة توقيعات PDF**، قد ترغب في:

* **تحقق من صحة كل توقيع** – استدعِ `signature.Validate()` وتفقد `validationResult.IsValid`.  
* **استخراج طوابع توقيع الوقت** – اقرأ `signature.SignTime` لسجلات التدقيق.  
* **دمج مع واجهة مستخدم** – اعرض القائمة في صفحة ويب باستخدام ASP.NET Core.  
* **أتمتة معالجة الدُفعات** – تجول عبر مجلد من ملفات PDF، جمع كل التوقيعات، واكتب ملف CSV ملخص.  

جميع هذه الإضافات تبنى على نفس مجموعة `doc.Signatures` التي استخدمتها بالفعل لـ **قائمة توقيعات PDF** و **قراءة ملفات PDF الموقعة**.

### الخلاصة

في هذا الدليل أظهرنا **كيفية قراءة التوقيعات** من ملف PDF باستخدام Aspose.PDF for .NET، مع تغطية سير العمل الكامل لـ **قائمة توقيعات PDF**، **طباعة أسماء التوقيعات**، ومعالجة الحالات الخاصة بأمان مثل الملفات المشفرة. باستخدام الشيفرة المقدمة يمكنك دمج تعداد التوقيعات فوراً في أي تطبيق C#، وتوفر الخطوات التالية المقترحة خريطة طريق لإدارة توقيعات PDF بعمق أكبر. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [دليل استخراج توقيع PDF – كيفية سرد توقيعات PDF في C#](/pdf/english/net/programming-with-security-and-signatures/pdf-signature-extraction-tutorial-how-to-list-pdf-signatures/)
- [تحقق من PDF للتوقيعات – كيفية سرد التوقيعات في C# باستخدام Aspose.PDF](/pdf/english/net/programming-with-security-and-signatures/check-pdf-for-signatures-how-to-list-signatures-in-c-with-as/)
- [كيفية التحقق من صحة التوقيعات في PDF باستخدام Aspose – دليل C#](/pdf/english/net/programming-with-security-and-signatures/how-to-validate-signatures-in-pdf-using-aspose-c-tutorial/)