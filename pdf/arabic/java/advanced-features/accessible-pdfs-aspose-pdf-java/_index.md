---
date: '2026-12-17'
description: تعلم كيفية إضافة وسوم إلى PDF في Java باستخدام Aspose.PDF، وإضافة alt
  text، headings، و paragraphs لتلبية معايير إمكانية الوصول إلى PDF وفقًا لـ WCAG.
keywords:
- how to tag pdf
- wcag pdf accessibility
- add alt text pdf
- pdf accessibility tutorial
- aspose pdf accessibility
- author: Aspose
  dateModified: '2026-12-17'
  description: Learn how to tag PDF in Java using Aspose.PDF, adding alt text, headings,
    and paragraphs to meet WCAG PDF accessibility standards.
  headline: How to tag PDF in Java with Aspose.PDF – full guide
  type: TechArticle
- questions:
  - answer: A regular PDF contains only visual information, while a tagged PDF includes
      hidden structure tags (headings, paragraphs, tables) that assistive technologies
      use to read the document logically.
    question: What is the difference between a regular PDF and a tagged PDF?
  - answer: Use `taggedContent.setLanguage("en-US")` (or another BCP‑47 language code)
      after obtaining the `ITaggedContent` instance.
    question: How do I set the PDF language for accessibility?
  - answer: You can evaluate the library with a temporary license, but a full license
      is required for production use to remove evaluation limits.
    question: Can I generate a tagged PDF without a license?
  - answer: Yes, you can **add alt text pdf** to images using the `Image` object's
      `alternativeText` property within the tagged content structure.
    question: Does Aspose.PDF support other accessibility features like alt text for
      images?
  - answer: Absolutely. The API is backward compatible with JDK 8 and works seamlessly
      on newer Java versions.
    question: Is this approach compatible with Java 11 and newer?
  type: FAQPage
lastmod: '2026-12-17'
og_description: تعلم كيفية إضافة وسوم إلى PDF في Java باستخدام Aspose.PDF، وإضافة
  alt text، headings، و paragraphs لتلبية معايير إمكانية الوصول إلى PDF وفقًا لـ WCAG.
og_image_alt: Guide showing how to tag PDF documents in Java with Aspose.PDF for accessibility
og_title: كيفية إضافة وسوم إلى PDF في Java باستخدام Aspose.PDF – دليل كامل
schemas:
- author: Aspose
  dateModified: '2026-12-17'
  description: Learn how to tag PDF in Java using Aspose.PDF, adding alt text, headings,
    and paragraphs to meet WCAG PDF accessibility standards.
  headline: How to tag PDF in Java with Aspose.PDF – full guide
  type: TechArticle
- questions:
  - answer: A regular PDF contains only visual information, while a tagged PDF includes
      hidden structure tags (headings, paragraphs, tables) that assistive technologies
      use to read the document logically.
    question: What is the difference between a regular PDF and a tagged PDF?
  - answer: Use `taggedContent.setLanguage("en-US")` (or another BCP‑47 language code)
      after obtaining the `ITaggedContent` instance.
    question: How do I set the PDF language for accessibility?
  - answer: You can evaluate the library with a temporary license, but a full license
      is required for production use to remove evaluation limits.
    question: Can I generate a tagged PDF without a license?
  - answer: Yes, you can **add alt text pdf** to images using the `Image` object's
      `alternativeText` property within the tagged content structure.
    question: Does Aspose.PDF support other accessibility features like alt text for
      images?
  - answer: Absolutely. The API is backward compatible with JDK 8 and works seamlessly
      on newer Java versions.
    question: Is this approach compatible with Java 11 and newer?
  type: FAQPage
tags:
- pdf accessibility
- aspose pdf
- java pdf generation
- wcag compliance
- tagged pdf
title: كيفية إضافة وسوم إلى PDF في Java باستخدام Aspose.PDF – دليل كامل
url: /ar/java/advanced-features/accessible-pdfs-aspose-pdf-java/
weight: 1
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية وضع علامات PDF في Java باستخدام Aspose.PDF – دليل كامل

في هذا الدرس الشامل ستتعلم **كيفية وضع علامات PDF** باستخدام Aspose.PDF للـ Java، لإنشاء ملفات قابلة للوصول بالكامل وتلبي متطلبات إمكانية الوصول إلى PDF وفقًا لمعايير WCAG. سنستعرض كيفية تعيين عنوان PDF، وتحديد لغة المستند، وبناء **PDF مع علامات** بهيكلية صحيحة للعناوين (H1‑H6) والفقرات بحيث يمكن لقارئات الشاشة التنقل في ملفاتك بسهولة. في النهاية ستعرف أيضًا كيفية **إضافة نص بديل pdf** للصور و**إضافة فقرة pdf java** لإنتاج محتوى غني وقابل للوصول.

**ما ستتعلمه**
- كيفية إعداد Aspose.PDF للـ Java باستخدام Maven أو Gradle.
- كيفية **تعيين عنوان PDF** و**تعيين لغة PDF** لتحسين إمكانية الوصول.
- كيفية **إنشاء PDF مع علامات** بهيكلية عناوين وفقرات.
- كيفية **إضافة نص بديل pdf** للصور و**إضافة فقرة pdf java** لنص غني وقابل للوصول.
- كيفية حفظ المستند مع الحفاظ على جميع علامات إمكانية الوصول.

## إجابات سريعة
- **ما هي الفائدة الأساسية من PDF مع علامات؟** يوفر هيكلًا منطقيًا يمكن لتقنيات المساعدة قراءته.
- **أي مكتبة تساعدك على إنشاء PDFs قابلة للوصول في Java؟** Aspose.PDF للـ Java.
- **هل أحتاج إلى ترخيص للتطوير؟** الترخيص المؤقت يزيل حدود التقييم؛ الترخيص الكامل مطلوب للإنتاج.
- **هل يمكنني تعيين لغة PDF؟** نعم، باستخدام طريقة `setLanguage` على المحتوى المعلم.
- **هل هذا الدليل متوافق مع Java 8+؟** بالتأكيد – الكود يعمل مع JDK 8 والإصدارات الأحدث.

## ما هو PDF مع علامات ولماذا إنشاء PDF قابل للوصول؟
PDF مع علامات يحتوي على بنية منطقية مخفية تحدد ترتيب القراءة، العناوين، الفقرات، الجداول، وعناصر أخرى، مما يمكّن قارئات الشاشة من تقديم المحتوى بطريقة ذات معنى. هذه البنية ضرورية للامتثال للأنظمة المتعلقة بإمكانية الوصول وتحسين تجربة المستخدم للقراء ضعاف البصر.

## لماذا تستخدم Aspose.PDF للـ Java؟
Aspose.PDF يدعم **أكثر من 50 تنسيقًا للإدخال والإخراج** — بما في ذلك DOCX و XLSX و PPTX و HTML وأنواع الصور الشائعة — ويمكنه معالجة مستندات مئات الصفحات دون تحميل الملف بالكامل في الذاكرة. واجهة برمجة التطبيقات المدمجة لإمكانية الوصول تسمح لك بإضافة العلامات، تعيين اللغة، وإدراج نص بديل ببضع أسطر من كود Java فقط، مما يجعلها الخيار الأكثر كفاءة للمطورين الذين يحتاجون إلى إنشاء ملفات PDF قابلة للوصول على نطاق واسع.

## المتطلبات المسبقة
- **مجموعة تطوير جافا (JDK)** – الإصدار 8 أو أعلى.
- **Maven** أو **Gradle** – لإدارة التبعيات.
- بيئة تطوير متكاملة مثل IntelliJ IDEA أو Eclipse.
- ترخيص مؤقت أو كامل لـ Aspose.PDF (اختياري للتقييم).

### المكتبات المطلوبة
أضف تبعية Aspose.PDF إلى ملف البناء الخاص بك.

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-pdf</artifactId>
    <version>25.3</version>
</dependency>
```

```gradle
implementation 'com.aspose:aspose-pdf:25.3'
```

للاطلاع على تفاصيل استخدام API، راجع [توثيق Aspose PDF Java](https://reference.aspose.com/pdf/java/).

### الحصول على الترخيص
يمكنك الحصول على ترخيص مؤقت من Aspose لاستكشاف جميع الميزات دون قيود التقييم. زر [صفحة الترخيص المؤقت لـ Aspose](https://purchase.aspose.com/temporary-license/) للحصول على التفاصيل.

## إعداد Aspose.PDF للـ Java

### 1. تثبيت المكتبة
إذا كنت تستخدم Maven أو Gradle، فستقوم التبعية تلقائيًا بتنزيل ملفات JAR. وإلا، قم بتنزيل أحدث JAR من [صفحة تنزيل Aspose PDF Java](https://releases.aspose.com/pdf/java/) وأضفه إلى مسار الفئة (classpath) لمشروعك.

### 2. تطبيق الترخيص الخاص بك
تطبيق الترخيص يزيل علامة التقييم المائية ويفتح جميع الميزات.

```java
com.aspose.pdf.License license = new com.aspose.pdf.License();
license.setLicense("path/to/your/license/file");
```

### 3. تهيئة كائن Document
فئة `Document` تمثل ملف PDF في الذاكرة وتعمل كنقطة الدخول لجميع عمليات PDF.

```java
import com.aspose.pdf.Document;
import com.aspose.pdf.tagged.ITaggedContent;

// Create a new PDF document instance
Document document = new Document();
```

## تكوين ميزات إمكانية الوصول

### تعيين عنوان PDF واللغة
واجهة `ITaggedContent` توفر طرقًا لتعيين خصائص إمكانية الوصول على مستوى المستند مثل العنوان واللغة.

```java
ITaggedContent taggedContent = document.getTaggedContent();
taggedContent.setTitle("Tagged Pdf Document");
taggedContent.setLanguage("en-US");
```

## بناء هيكل المستند

### الوصول إلى العنصر الجذر
`RootElement` هو الحاوية لجميع عناصر الهيكل المنطقي (العناوين، الفقرات، إلخ) في PDF مع علامات.

```java
import com.aspose.pdf.tagged.logicalstructure.elements.StructureElement;
import com.aspose.pdf.tagged.logicalstructure.elements.bls.HeaderElement;

StructureElement rootElement = taggedContent.getRootElement();
```

### إضافة عناصر العنوان (H1‑H6)
العناوين توفر هيكلًا واضحًا يستخدمه قارئات الشاشة للتنقل بين الأقسام. أدناه نقوم بإنشاء عنوان H1؛ كرر النمط لـ H2‑H6 حسب الحاجة.

فئة `HeaderElement` تمثل علامة عنوان (H1‑H6) داخل الهيكل المنطقي للـ PDF.

```java
HeaderElement h1 = taggedContent.createHeaderElement(1);
headerElements(rootElement, h1, "Level 1 Header");

// Repeat for other levels H2-H6...
```

#### طريقة مساعدة لإضافة العناوين
فئة `HeaderElement` تعرف علامة عنوان واحدة (H1‑H6) والنص المرتبط بها.

```java
public void headerElements(StructureElement parent, HeaderElement header, String text) {
    SpanElement spanPrefix = taggedContent.createSpanElement();
    spanPrefix.setText(text.startsWith("H1.") ? "H" + header.getLevel() + ". " : "");
    parent.appendChild(spanPrefix);
    
    SpanElement spanText = taggedContent.createSpanElement();
    spanText.setText(text);
    header.appendChild(spanText);
    parent.appendChild(header);
}
```

### إضافة عناصر الفقرة مع عناصر span
الفقرات تجمع الجمل ذات الصلة. استخدام `SpanElement` يتيح لك تطبيق تنسيق نص غني مع الحفاظ على إمكانية الوصول.

فئة `ParagraphElement` تحتوي على قائمة من كائنات `SpanElement` التي تشكل فقرة منسقة.

```java
import com.aspose.pdf.tagged.logicalstructure.elements.ParagraphElement;
import com.aspose.pdf.tagged.logicalstructure.elements.ils.SpanElement;

ParagraphElement p = taggedContent.createParagraphElement();
rootElement.appendChild(p);
```

#### طريقة مساعدة للفقرات ذات النص الغني
فئة `ParagraphElement` تحتفظ بمجموعة من كائنات `SpanElement`، مما يتيح لك بناء كتل نصية منسقة وقابلة للوصول.

```java
public void taggedTextElements(ParagraphElement paragraph, String prefix, String[] texts) {
    SpanElement spanPrefix = taggedContent.createSpanElement();
    spanPrefix.setText(prefix);
    paragraph.appendChild(spanPrefix);

    for (String text : texts) {
        SpanElement spanText = taggedContent.createSpanElement();
        spanText.setText(text);
        paragraph.appendChild(spanText);
    }
}

// Example usage:
taggedTextElements(p, "P. ", new String[] {
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    // Add additional sentences as needed
});
```

## حفظ مستند PDF مع المحتوى المعلم
استدعاء `document.save` يكتب ملف PDF إلى القرص مع الحفاظ على كل علامة إمكانية وصول قمت بإضافتها.

```java
import com.aspose.pdf.Document;

// Save the document in the specified directory
document.save(outputDir + "/InlineStructureElements.pdf");
```

## كيفية وضع علامات PDF باستخدام Aspose.PDF في Java؟
حمّل `Document` جديدًا، احصل على `ITaggedContent` عبر `document.getTaggedContent()`، عيّن اللغة، أضف عنوانًا، ثم أنشئ هيكلًا هرميًا من كائنات `HeaderElement` و `ParagraphElement` قبل الحفظ. هذه العملية المختصرة تنشئ PDF مع علامات بالكامل في أقل من عشر أسطر من كود Java، مما يضمن توافق PDF مع معايير WCAG دون معالجة يدوية لاحقة.

## كيفية إضافة نص بديل PDF إلى الصور؟
حمّل صورتك إلى المحتوى المعلم، عيّن خاصية `alternativeText`، ثم اربط عنصر الصورة بالعنصر الجذر – هذا يدمج نصًا بديلًا وصفيًا سيعلن عنه قارئ الشاشة. العملية تتطلب ثلاث استدعاءات API فقط وتضمن الامتثال لمعايير PDF/UA.

## كيفية إضافة فقرة PDF في Java؟
استخدم طريقة المساعدة `addRichParagraph` المقدمة لإنشاء `ParagraphElement` وتعبئتها بكائنات `SpanElement`. هذه الطريقة تُجرد استدعاءات API منخفضة المستوى، مما يتيح لك إدخال نص منسق وقابل للوصول بسطر واحد من الكود. إنها تضمن أن كل فقرة مُعلمة بشكل صحيح ومربوطة بالعنصر الجذر للمستند.

## التطبيقات العملية
إنشاء **PDFs قابلة للوصول** مع علامات صحيحة ذو قيمة عبر العديد من الصناعات:
- **التعليم** – توفير مواد قراءة قابلة للوصول للطلاب باستخدام قارئات الشاشة.
- **الحكومة** – تلبية المتطلبات القانونية لإمكانية الوصول للوثائق العامة.
- **التقارير المؤسسية** – تحسين التنقل في التقارير المالية الطويلة.

يمكنك دمج هذه العملية في تطبيقات الويب، أو سكريبتات المعالجة الدفعية، أو أدوات التقارير الآلية لضمان أن كل PDF تنشئه شامل.

## اعتبارات الأداء
على الرغم من كفاءة Aspose.PDF، احرص على مراعاة هذه النصائح للوثائق الكبيرة:
- أعد استخدام كائن `Document` عند إنشاء عدة PDFs في تشغيل واحد.
- استدعِ `document.optimizeResources()` قبل الحفظ لتقليل حجم الملف.
- راقب استهلاك الذاكرة (heap) في Java وفعل الحفظ التدريجي للملفات الضخمة.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **العناوين لا تظهر في مخطط PDF** | تحقق من أنك استدعيت `headerElements` لكل مستوى عنوان وأن العنصر الجذر مُشار إليه بشكل صحيح. |
| **قارئات الشاشة تتجاهل نص الفقرة** | تأكد من أن كل فقرة و`SpanElement` الخاصة بها مضافة إلى العنصر الجذر كما هو موضح في طرق المساعدة. |
| **الترخيص غير مُطبق** | تحقق مرة أخرى من مسار الملف في `license.setLicense()` وتأكد من أن ملف الترخيص صالح للإصدار الذي تستخدمه. |

## الأسئلة المتكررة

**س: ما الفرق بين PDF عادي وPDF مع علامات؟**  
ج: PDF العادي يحتوي فقط على معلومات بصرية، بينما PDF مع علامات يتضمن علامات هيكلية مخفية (عناوين، فقرات، جداول) تستخدمها تقنيات المساعدة لقراءة المستند بشكل منطقي.

**س: كيف أعيّن لغة PDF لإمكانية الوصول؟**  
ج: استخدم `taggedContent.setLanguage("en-US")` (أو أي رمز لغة BCP‑47 آخر) بعد الحصول على نسخة `ITaggedContent`.

**س: هل يمكنني إنشاء PDF مع علامات بدون ترخيص؟**  
ج: يمكنك تقييم المكتبة باستخدام ترخيص مؤقت، لكن الترخيص الكامل مطلوب للاستخدام في الإنتاج لإزالة حدود التقييم.

**س: هل يدعم Aspose.PDF ميزات إمكانية وصول أخرى مثل النص البديل للصور؟**  
ج: نعم، يمكنك **إضافة نص بديل pdf** للصور باستخدام خاصية `alternativeText` لكائن `Image` داخل هيكل المحتوى المعلم.

**س: هل هذا النهج متوافق مع Java 11 وما بعدها؟**  
ج: بالتأكيد. الـ API متوافق مع الإصدارات السابقة من JDK 8 ويعمل بسلاسة على إصدارات Java الأحدث.

---

**آخر تحديث:** 2026-12-17  
**تم الاختبار مع:** Aspose.PDF for Java 25.3  
**المؤلف:** Aspose  

## دروس ذات صلة

- [إنشاء PDFs مع علامات قابلة للوصول باستخدام Aspose.PDF للـ Java: دليل خطوة بخطوة](/pdf/java/document-creation/create-tagged-pdf-aspose-pdf-java/)
- [إنشاء PDFs قابلة للوصول مع الصور باستخدام Aspose.PDF للـ Java: دليل كامل لإنشاء PDF مع علامات](/pdf/java/images-graphics/create-accessible-pdf-images-aspose-pdf-java/)
- [إنشاء وإدارة PDFs مع علامات باستخدام Aspose.PDF للـ Java: تحسين إمكانية الوصول في مستنداتك](/pdf/java/document-manipulation/create-manage-tagged-pdfs-aspose-pdf-java/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}