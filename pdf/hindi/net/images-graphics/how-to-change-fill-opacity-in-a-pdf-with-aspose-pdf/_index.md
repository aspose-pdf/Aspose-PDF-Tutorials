---
category: document-processing
date: 2026-12-28
description: Aspose.PDF का उपयोग करके PDF में फ़िल ओपेसिटी बदलना, संशोधित PDF फ़ाइलें
  सहेजना, और कस्टम ट्रांसपेरेंसी के लिए ब्लेंड मोड लागू करना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: hi
lastmod: 2026-12-28
og_description: PDF में भराव अपारदर्शिता बदलें, संशोधित PDF को सहेजें, और Aspose.PDF
  का उपयोग करके ब्लेंड मोड लागू करें। PDF पारदर्शिता को नियंत्रित करने के लिए इस पूर्ण
  उदाहरण का पालन करें।
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Aspose.PDF के साथ PDF में भराव अपारदर्शिता बदलें – चरण‑दर‑चरण गाइड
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
title: Aspose.PDF के साथ PDF में भराव अपारदर्शिता कैसे बदलें
url: /hi/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PDF के साथ PDF में फ़िल ओपेसिटी कैसे बदलें

यदि आपको मौजूदा PDF में **फ़िल ओपेसिटी बदलनी** है, तो यह गाइड एक पूर्ण, चलाने योग्य समाधान प्रदान करता है। आप सीखेंगे कि फ़िल ओपेसिटी कैसे समायोजित करें, ब्लेंड मोड कैसे लागू करें, और **संशोधित PDF** फ़ाइलों को Aspose.PDF लाइब्रेरी for .NET का उपयोग करके **सेव** करें।

फ़िल ओपेसिटी बदलना एक सामान्य आवश्यकता है जब आप वॉटरमार्क बनाना चाहते हैं, ग्राफ़िक्स ओवरले करना चाहते हैं, या सूक्ष्म शेडिंग जोड़ना चाहते हैं। नीचे दिए गए चरण प्रोजेक्ट सेटअप से लेकर परिणामी PDF की पुष्टि तक सब कुछ कवर करते हैं।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* .NET 6.0 SDK या बाद का संस्करण स्थापित हो  
* Visual Studio 2022 (या कोई भी C# IDE)  
* Aspose.PDF for .NET लाइसेंस या एक मुफ्त इवैल्यूएशन कुंजी  
* `input.pdf` नाम की एक PDF फ़ाइल जो आप कोड से रेफ़र कर सकें ऐसी फ़ोल्डर में रखी हो  

ये आवश्यकताएँ न्यूनतम हैं; कोड Windows, macOS, और Linux पर काम करता है क्योंकि Aspose.PDF प्लेटफ़ॉर्म‑स्वतंत्र है।

## चरण 1: एक नया C# कंसोल प्रोजेक्ट बनाएं

एक टर्मिनल या Visual Studio कमांड प्रॉम्प्ट खोलें और चलाएँ:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` कमांड नवीनतम स्थिर Aspose.PDF संस्करण को लाता है, जो **PDF ट्रांसपेरेंसी बदलने** के लिए आवश्यक graphics‑state डिक्शनरी को सपोर्ट करता है।

## चरण 2: PDF दस्तावेज़ लोड करें

`YOUR_DIRECTORY/` को उस पूर्ण या सापेक्ष पथ से बदलें जिसमें `input.pdf` मौजूद है।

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

`using` ब्लॉक के भीतर दस्तावेज़ लोड करने से यह सुनिश्चित होता है कि सभी फ़ाइल हैंडल ऑपरेशन समाप्त होने के बाद स्वचालित रूप से रिलीज़ हो जाएँ।

## चरण 3: इच्छित ओपेसिटी के साथ एक graphics‑state ऑब्जेक्ट बनाएं

Aspose.PDF `GraphicsState` क्लास को उजागर करता है, जो सीधे PDF **ExtGState** डिक्शनरी से मैप होती है। आप इस ऑब्जेक्ट पर फ़िल ओपेसिटी (`FillOpacity`), स्ट्रोक ओपेसिटी (`StrokeOpacity`), और ब्लेंड मोड (`BlendMode`) सेट कर सकते हैं।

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

* `FillOpacity` भरें गए पाथ की ओपेसिटी नियंत्रित करता है – यह वही **फ़िल ओपेसिटी बदलना** है जिसकी आप तलाश कर रहे थे।  
* `StrokeOpacity` स्ट्रोक किए गए पाथ की ओपेसिटी नियंत्रित करता है।  
* `BlendMode` आपको एक कस्टम ब्लेंड मोड लागू करने देता है; `Normal` डिफ़ॉल्ट है, लेकिन आप इसे `Multiply` या `Overlay` जैसे किसी भी PDF‑स्टैंडर्ड नाम से बदल सकते हैं।

### प्रो टिप
यदि आपको कई ओपेसिटी सेटिंग्स चाहिए, तो अतिरिक्त एंट्रीज़ (`GS1`, `GS2`, …) बनाएँ और कंटेंट स्ट्रीम में उपयुक्त कुंजी का संदर्भ दें।

## चरण 4: कंटेंट स्ट्रीम में graphics state का उपयोग करें (वैकल्पिक)

इफ़ेक्ट तुरंत देखने के लिए, आप एक अर्ध‑पारदर्शी आयत बना सकते हैं जो नए graphics state का उपयोग करती है। `ContentStream` क्लास आपको लो‑लेवल PDF ऑपरेटर बनाने देती है।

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

यदि आपको केवल मौजूदा ऑब्जेक्ट्स को संशोधित करना है, तो आप नई स्ट्रीम जोड़ने के बजाय मूल कंटेंट स्ट्रीम को एडिट कर सकते हैं। यह दृष्टिकोण अधिक उन्नत है और नीचे **Aspose PDF उदाहरण** सेक्शन में कवर किया गया है।

## चरण 5: संशोधित PDF को सेव करें

अंत में, अपडेटेड दस्तावेज़ को नई फ़ाइल में लिखें:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

`Save` मेथड समान नाम वाली किसी भी मौजूदा फ़ाइल को ओवरराइट कर देता है, इसलिए आप स्रोत को बदलना चाहते हों तो मूल फ़ाइलनाम भी उपयोग कर सकते हैं।

### अपेक्षित आउटपुट

प्रोग्राम चलाने पर एक पुष्टि पंक्ति प्रिंट होती है:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

`output.pdf` खोलने पर मूल पेज के साथ एक अर्ध‑पारदर्शी नीली आयत दिखेगी (यदि आपने वैकल्पिक कंटेंट स्ट्रीम जोड़ी है)। आयत की फ़िल ओपेसिटी 50 % है, जो दर्शाता है कि **फ़िल ओपेसिटी बदलना** सफल रहा।

## पूर्ण स्रोत कोड – एक संपूर्ण **Aspose PDF उदाहरण**

निम्न कोड को अपने `Program.cs` फ़ाइल में कॉपी करें, `pdfDir` पथ को समायोजित करें, और बिना किसी अतिरिक्त बदलाव के चलाएँ।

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

इस प्रोग्राम को चलाने से एक `output.pdf` बनता है जिसमें `input.pdf` के समान पेज होते हैं, साथ ही आपने परिभाषित किए हुए ट्रांसपेरेंसी परिवर्तन भी शामिल होते हैं।

## सामान्य प्रश्न और किनारे‑केस हैंडलिंग

### `PdfCanvas` का उपयोग करने से यह कैसे अलग है?

`PdfCanvas` हाई‑लेवल ड्रॉइंग मेथड्स प्रदान करता है लेकिन लो‑लेवल graphics‑state डिक्शनरी को एब्स्ट्रैक्ट कर देता है। `ExtGState` को सीधे एडिट करना (जैसा दिखाया गया) आपको किसी भी मौजूदा कंटेंट के लिए **PDF ट्रांसपेरेंसी बदलने** पर सूक्ष्म नियंत्रण देता है, न कि केवल नए बनाए गए ऑब्जेक्ट्स पर।

### यदि PDF में पहले से ही `ExtGState` एंट्री `GS0` नाम की मौजूद है तो क्या होगा?

एक ही कुंजी के साथ नई एंट्री असाइन करने से पहले की परिभाषा ओवरराइट हो जाएगी। यदि आप मूल को संरक्षित रखना चाहते हैं, तो कोई अलग कुंजी चुनें (जैसे `GS1`) और अपनी कंटेंट स्ट्रीम में उस कुंजी का संदर्भ दें।

### क्या मैं पेज पर केवल कुछ ऑब्जेक्ट्स के लिए ओपेसिटी बदल सकता हूँ?

हां। उन ऑब्जेक्ट्स से पहले `q` (सेव graphics state) डालें, `GS0 gs` लागू करें, ऑब्जेक्ट्स ड्रॉ करें, फिर `Q` (रीस्टोर graphics state) डालें। यह ओपेसिटी परिवर्तन को चयनित ड्रॉइंग कमांड्स तक सीमित कर देता है।

### क्या `GraphicsState` क्लास सभी Aspose.PDF संस्करणों में उपलब्ध है?

`GraphicsState` Aspose.PDF for .NET में संस्करण 21.12 से शामिल है। यदि आप पुराना संस्करण उपयोग कर रहे हैं, तो ऊपर दिखाए गए प्रॉपर्टीज़ तक पहुँचने के लिए नवीनतम पैकेज में अपग्रेड करें।

## निष्कर्ष

आप अब जानते हैं कि Aspose.PDF के साथ PDF में **फ़िल ओपेसिटी कैसे बदलें**, **ब्लेंड मोड कैसे लागू करें**, और **संशोधित PDF फ़ाइलों को सुरक्षित रूप से कैसे सेव करें**। यह उदाहरण graphics‑state डिक्शनरी की लो‑लेवल मैनिपुलेशन और प्रभाव को विज़ुअलाइज़ करने के लिए वैकल्पिक कंटेंट‑स्ट्रीम जोड़ने दोनों को दर्शाता है।

अब, **स्ट्रोक ओपेसिटी बदलना**, **पारदर्शिता के साथ इमेज वॉटरमार्क जोड़ना**, या **कई PDFs को बैच‑प्रोसेस करना** जैसे संबंधित विषयों का अन्वेषण करें। ये सभी वही `GraphicsState` मूलभूत सिद्धांतों पर आधारित हैं जिन्हें आपने अभी महारत हासिल की है। कोडिंग का आनंद लें!

## अब आपको क्या सीखना चाहिए?

निम्न ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दर्शाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का पता लगाने में मदद करेंगे।

- [Aspose.PDF के साथ PDF ओपेसिटी बदलें – पूर्ण C# गाइड](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [C# में Aspose.Pdf का उपयोग करके PDF ट्रांसपेरेंसी कैसे बदलें](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Aspose.PDF .NET का उपयोग करके PDFs में स्टैम्प पोजिशन कैसे बदलें | फ़ॉर्म्स & एनोटेशन](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}