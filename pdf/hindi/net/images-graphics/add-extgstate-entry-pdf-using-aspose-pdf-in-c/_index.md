---
category: pdf-manipulation
date: 2027-01-01
description: Aspose.Pdf for .NET के साथ PDF में extgstate एंट्री जोड़ें – PDF ग्राफ़िक्स
  स्टेट को संशोधित करने और C# में ट्रांसपेरेंसी को नियंत्रित करने के लिए चरण‑दर‑चरण
  गाइड।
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
language: hi
lastmod: 2027-01-01
og_description: Aspose.Pdf for .NET के साथ जल्दी से PDF में extgstate एंट्री जोड़ें।
  जानें कि PDF संसाधनों को कैसे संशोधित करें, पारदर्शिता सेट करें, और C# में ग्राफ़िक्स
  स्टेट को कैसे नियंत्रित करें।
og_image_alt: Illustration of adding an ExtGState entry to a PDF using Aspose.Pdf
  in C#
og_title: Aspose.Pdf के साथ PDF में extgstate एंट्री जोड़ें – C# ट्यूटोरियल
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
title: Aspose.Pdf का उपयोग करके C# में PDF में extgstate प्रविष्टि जोड़ें
url: /hi/net/images-graphics/add-extgstate-entry-pdf-using-aspose-pdf-in-c/
---

# Aspose.Pdf का उपयोग करके C# में extgstate एंट्री PDF जोड़ें

**Add extgstate entry pdf** एक सामान्य आवश्यकता है जब आपको PDF फ़ाइल में ट्रांसपेरेंसी, ब्लेंड मोड्स, या अन्य ग्राफ़िक्स‑स्टेट पैरामीटर को नियंत्रित करने की जरूरत होती है। यह ट्यूटोरियल दिखाता है कि कैसे PDF लोड करें, पेज रिसोर्सेज़ को एडिट करें, नया ग्राफ़िक्स‑स्टेट डिक्शनरी बनाएं, उसे ExtGState डिक्शनरी में डालें, और संशोधित दस्तावेज़ को सहेजें— सभी Aspose.Pdf for .NET के साथ।

आप एक पूर्ण, चलाने योग्य उदाहरण देखेंगे जो .NET 6.0 या बाद के संस्करणों के साथ काम करता है, ताकि आप इस तकनीक को कंसोल ऐप्स, वेब API, या बैकग्राउंड सर्विसेज़ में बिना किसी अतिरिक्त टूलिंग के इंटीग्रेट कर सकें।

## आपको क्या चाहिए

- .NET 6.0 या बाद का संस्करण (कोड .NET Framework 4.6+ पर भी चलता है)
- **Aspose.Pdf for .NET** NuGet पैकेज (`Aspose.Pdf`)
- वह PDF फ़ाइल जिसे आप संशोधित करना चाहते हैं (उदाहरणों में `input.pdf` नामक)
- Visual Studio या VS Code जैसे IDE

## चरण 1: स्रोत PDF लोड करें (add extgstate entry pdf – load)

पहला चरण मौजूदा PDF फ़ाइल को खोलना है। Aspose.Pdf की `Document` क्लास पूरे PDF का प्रतिनिधित्व करती है और आपको पेजेज़, रिसोर्सेज़, और लो‑लेवल PDF ऑब्जेक्ट्स तक सीधा एक्सेस देती है।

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

> **Pro tip:** `Document` को `using` स्टेटमेंट में रैप करने से फ़ाइल हैंडल स्वचालित रूप से रिलीज़ हो जाता है, चाहे कोई एक्सेप्शन हो या न हो।

## चरण 2: पहले पेज के रिसोर्सेज़ एडिटर तक पहुँचें (modify PDF resources)

प्रत्येक PDF पेज में एक *Resources* डिक्शनरी होती है जो फ़ॉन्ट्स, इमेजेज़, और ग्राफ़िक्स‑स्टेट ऑब्जेक्ट्स को संग्रहीत करती है। उस डिक्शनरी को संशोधित करने के लिए आपको एक `DictionaryEditor` की आवश्यकता होती है।

```csharp
    // Get the first page (pages are 1‑based)
    var firstPage = pdfDocument.Pages[1];

    // Create an editor for the page’s Resources dictionary
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

`DictionaryEditor` आपको एंट्रीज़ को पढ़ने, जोड़ने या बदलने की अनुमति देता है बिना सीधे लो‑लेवल COS ऑब्जेक्ट्स से निपटे।

## चरण 3: ExtGState डिक्शनरी प्राप्त करें (या बनाएं) (ExtGState dictionary)

**ExtGState dictionary** में ट्रांसपेरेंसी सेटिंग्स जैसे नामित ग्राफ़िक्स‑स्टेट ऑब्जेक्ट्स रखे जाते हैं। यदि डिक्शनरी मौजूद नहीं है, तो Aspose.Pdf स्वचालित रूप से एक खाली डिक्शनरी बना देता है।

```csharp
    // Obtain the ExtGState dictionary; create it if missing
    var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                        ?? new CosPdfDictionary(pdfDocument);
```

अब `extGStateDict` नई एंट्री प्राप्त करने के लिए तैयार है।

## चरण 4: नया ग्राफ़िक्स‑स्टेट डिक्शनरी बनाएं (C# PDF graphics state)

एक ग्राफ़िक्स‑स्टेट डिक्शनरी में `CA` (stroke opacity), `ca` (fill opacity), और `BM` (blend mode) जैसे कुंजियाँ होती हैं। आप PDF स्पेसिफिकेशन द्वारा समर्थित कोई भी संयोजन सेट कर सकते हैं।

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

> **इन कुंजियों का महत्व क्यों है:**  
> • `CA` और `ca` नियंत्रित करते हैं कि ट्रांसपेरेंट स्ट्रोक्स और फ़िल्स कैसे दिखते हैं।  
> • `BM` ब्लेंड मोड को परिभाषित करता है; `Normal` डिफ़ॉल्ट है, लेकिन आप रचनात्मक प्रभावों के लिए `Multiply`, `Screen`, आदि का उपयोग कर सकते हैं।

## चरण 5: नया ग्राफ़िक्स स्टेट ExtGState में डालें (PDF ट्रांसपेरेंसी सेटिंग्स)

नए स्टेट को एक अनूठा नाम दें (जैसे, `GS0`)। इसे ExtGState डिक्शनरी में जोड़ने से यह पेज के किसी भी कंटेंट स्ट्रीम से एड्रेस किया जा सकता है।

```csharp
    // Add the new graphics state under a custom name
    extGStateDict.Add("GS0", newGraphicsState);

    // Store the updated ExtGState dictionary back into the page resources
    resourcesEditor["ExtGState"] = extGStateDict;
```

अब कोई भी कंटेंट स्ट्रीम `/GS0` को `gs` ऑपरेटर के साथ रेफ़र कर सकता है ताकि परिभाषित ट्रांसपेरेंसी और ब्लेंड मोड लागू हो सके।

## चरण 6: संशोधित PDF सहेजें (add extgstate entry pdf – save)

अंत में, बदलावों को एक नई फ़ाइल में लिखें। आप मूल फ़ाइल को ओवरराइट कर सकते हैं या तुलना के लिए दोनों संस्करण रख सकते हैं।

```csharp
    // Save the updated PDF
    pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
}
```

### अपेक्षित परिणाम

जब आप PDF व्यूअर में `output.pdf` खोलते हैं, तो कोई भी ड्रॉइंग ऑपरेशन जो ग्राफ़िक्स स्टेट `/GS0` का उपयोग करता है, 50 % फ़िल अपारदर्शिता के साथ रेंडर होगा जबकि स्ट्रोक अपारदर्शिता 100 % रहेगी। यदि आप कंटेंट स्ट्रीम में `gs` ऑपरेटर के साथ एक रेक्टैंगल जोड़ते हैं, तो आपको तुरंत ट्रांसपेरेंसी प्रभाव दिखाई देगा।

## पूर्ण कार्यशील उदाहरण

नीचे दिया गया कोड कॉपी‑पेस्ट करके एक कंसोल प्रोजेक्ट में रखें ताकि पूर्ण प्रवाह देख सकें।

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

प्रोग्राम चलाएँ, फिर `output.pdf` खोलें यह सत्यापित करने के लिए कि ग्राफ़िक्स स्टेट जोड़ी गई है।

## सामान्य विविधताएँ और किनारे के मामलों

| स्थिति | कोड को कैसे अनुकूलित करें |
|-----------|-----------------------|
| **एकाधिक पृष्ठ** | `pdfDocument.Pages` पर लूप करें और प्रत्येक पेज जिसके लिए नया स्टेट चाहिए, चरण 2‑5 दोहराएँ। |
| **विभिन्न अपारदर्शिता मान** | `CosPdfNumber` को पास किए गए संख्याओं को बदलें (उदाहरण के लिए, 20 % अपारदर्शिता के लिए `0.2`)। |
| **कस्टम ब्लेंड मोड** | `"Normal"` को `"Multiply"`, `"Screen"` या किसी भी PDF‑निर्दिष्ट ब्लेंड मोड से बदलें। |
| **नाम टकराव** | जोड़ने से पहले `extGStateDict.ContainsKey("GS0")` जांचें, या `"GS1"` जैसे अलग कुंजी का उपयोग करें। |
| **स्ट्रीम में सहेजना** | वेब API में काम करते समय फ़ाइल पाथ के बजाय `pdfDocument.Save(outputStream)` कॉल करें। |

## प्रदर्शन संबंधी विचार

- **Memory usage:** बड़े PDF को पूरी तरह मेमोरी में लोड करना महंगा हो सकता है। यदि आपको केवल एक पेज संशोधित करना है, तो `PdfProcessor` (नए Aspose.Pdf संस्करणों में उपलब्ध) का उपयोग करने पर विचार करें, जो स्ट्रीमिंग तरीके से काम करता है।
- **Thread safety:** `Document` इंस्टेंस थ्रेड‑सेफ़ नहीं हैं। यदि आप कई PDF को समानांतर में प्रोसेस कर रहे हैं, तो प्रत्येक थ्रेड के लिए एक अलग `Document` बनाएं।

## अगले कदम

अब जब आप जानते हैं **how to add extgstate entry pdf**, आप कर सकते हैं:

- नए ग्राफ़िक्स स्टेट को मौजूदा कंटेंट स्ट्रीम्स (`gs /GS0` ऑपरेटर) पर लागू करें।
- ड्रॉप शैडो या सॉफ्ट मास्क जैसे प्रभावों के लिए कई ग्राफ़िक्स स्टेट्स को संयोजित करें।
- इमेज कॉम्प्रेशन, फॉर्म‑फ़ील्ड हैंडलिंग, और PDF/A कन्वर्ज़न जैसे Aspose.Pdf for .NET के अन्य फीचर्स का अन्वेषण करें।

और गहराई से सीखने के लिए, आधिकारिक Aspose.Pdf दस्तावेज़ देखें [graphics state objects](https://docs.aspose.com/pdf/net/graphics-state/) और PDF स्पेसिफिकेशन के सेक्शन 8.4.4 में समर्थित कुंजियों की पूरी सूची देखें।

---

*कोडिंग का आनंद लें! यदि आपको कोई समस्या आती है, तो टिप्पणी छोड़ने या अतिरिक्त टिप्स के लिए Aspose कम्युनिटी फोरम्स का अन्वेषण करने में संकोच न करें।*

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन निकट संबंधित विषयों को कवर करते हैं जो इस गाइड में दर्शाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का अन्वेषण करने में मदद करती हैं।

- [Aspose.PDF के साथ कस्टम ExtGState PDF जोड़ें – चरण‑दर‑चरण गाइड](/pdf/english/net/images-graphics/add-custom-extgstate-pdf-with-aspose-pdf-step-by-step-guide/)
- [Aspose.PDF for .NET (C#) का उपयोग करके PDF में ग्राफ़िक्स स्टेट जोड़ें](/pdf/english/net/programming-with-operators/how-to-add-graphics-state-pdf-using-aspose-pdf-in-c/)
- [C# में Aspose PDF के साथ PDF में ट्रांसपेरेंसी जोड़ें – चरण‑दर‑चरण गाइड](/pdf/english/net/images-graphics/add-transparency-to-pdf-with-aspose-pdf-in-c-step-by-step-gu/)