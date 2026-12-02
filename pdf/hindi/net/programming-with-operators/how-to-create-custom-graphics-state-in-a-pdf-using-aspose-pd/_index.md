---
category: general
date: 2026-12-02
description: Aspose.Pdf के साथ PDF में कस्टम ग्राफ़िक्स स्टेट कैसे बनाएं, सीखें। यह
  गाइड ExtGState संपादन, ट्रांसपेरेंसी सेटिंग्स और संशोधित दस्तावेज़ को सहेजने को
  कवर करता है।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: hi
lastmod: 2026-12-02
og_description: Aspose.Pdf के साथ PDF में कस्टम ग्राफ़िक्स स्टेट बनाएं। यह ट्यूटोरियल
  दिखाता है कि ExtGState डिक्शनरी को कैसे संपादित करें, ट्रांसपेरेंसी सेट करें, और
  परिणाम को सहेजें।
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: PDF में कस्टम ग्राफ़िक्स स्टेट बनाएं – चरण‑दर‑चरण Aspose.Pdf गाइड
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
title: Aspose.Pdf का उपयोग करके PDF में कस्टम ग्राफ़िक्स स्टेट कैसे बनाएं
url: /hi/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Pdf का उपयोग करके PDF में कस्टम ग्राफ़िक्स स्टेट कैसे बनाएं

यदि आपको PDF में **कस्टम ग्राफ़िक्स स्टेट** बनाना है, तो यह ट्यूटोरियल Aspose.Pdf for .NET के साथ पूरी प्रक्रिया दिखाता है। आप देखेंगे कि पेज के रिसोर्स डिक्शनरी को कैसे एडिट करें, ट्रांसपेरेंसी और ब्लेंड मोड पैरामीटर को परिभाषित करें, और अपडेटेड फ़ाइल को डिस्क पर कैसे लिखें।

ग्राफ़िक्स स्टेट के साथ काम करने से आप स्ट्रोक अपारदर्शिता, फ़िल अपारदर्शिता, और ब्लेंड ऑपरेशन्स को प्रति‑ऑब्जेक्ट आधार पर नियंत्रित कर सकते हैं। नीचे दिया गया उदाहरण मौजूदा PDF के पहले पेज को संशोधित करता है, `GS0` नाम का नया ExtGState एंट्री जोड़ता है, और परिणाम को `output.pdf` के रूप में सहेजता है। Aspose.Pdf लाइब्रेरी के अलावा कोई बाहरी टूल आवश्यक नहीं है।

आप यह भी सीखेंगे कि कैसे:

* पेज के रिसोर्सेज की **ExtGState डिक्शनरी** तक पहुंचें।
* `CA`, `ca`, और `BM` कुंजियों के साथ **PDF ग्राफ़िक्स स्टेट डिक्शनरी** बनाएं।
* बाद में कंटेंट स्ट्रीम में कस्टम स्टेट लागू करें (पूरकता के लिए वैकल्पिक चरण दिखाया गया है)।

यह ट्यूटोरियल मानता है कि आपके पास एक बेसिक .NET डेवलपमेंट एनवायरनमेंट और Aspose.Pdf NuGet पैकेज का रेफ़रेंस है।

## प्रीरेक्विज़िट्स

* .NET 6.0 या बाद का (कोड .NET Framework 4.6+ पर भी काम करता है)।
* Aspose.Pdf for .NET (`dotnet add package Aspose.Pdf` के ज़रिए इंस्टॉल करें)।
* `YOUR_DIRECTORY/input.pdf` पथ पर स्थित एक इनपुट PDF फ़ाइल।

## चरण 1: PDF दस्तावेज़ लोड करें

पहला ऑपरेशन `using` ब्लॉक के अंदर स्रोत PDF को खोलता है ताकि फ़ाइल हैंडल स्वचालित रूप से रिलीज़ हो जाए।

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

**क्यों महत्वपूर्ण है:** दस्तावेज़ को लोड करने से एक इन‑मेमोरी प्रतिनिधित्व बनता है जो पेज, रिसोर्सेज, और ग्राफ़िक्स स्टेट एडिटिंग के लिए आवश्यक लो‑लेवल COS ऑब्जेक्ट्स को एक्सपोज़ करता है।

## चरण 2: पहला पेज और उसकी रिसोर्स डिक्शनरी प्राप्त करें

एक PDF पेज अपने रिसोर्सेज (फ़ॉन्ट, इमेज, ग्राफ़िक्स स्टेट आदि) को पेज ऑब्जेक्ट से जुड़ी डिक्शनरी में स्टोर करता है।

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**व्याख्या:** `DictionaryEditor` अंतर्निहित COS डिक्शनरी तक सुविधाजनक इंडेक्स‑आधारित एक्सेस प्रदान करता है। `Resources` प्रॉपर्टी में `Font`, `XObject`, और `ExtGState` जैसी एंट्रीज़ होती हैं।

## चरण 3: ExtGState एंट्री तक पहुंचें (या बनाएं)

`ExtGState` कुंजी पहले से मौजूद हो सकती है। यदि नहीं है, तो Aspose.Pdf आपके लिए एक खाली डिक्शनरी बनाता है।

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**क्यों आवश्यक है:** **ExtGState डिक्शनरी** वह जगह है जहाँ कस्टम ग्राफ़िक्स स्टेट ऑब्जेक्ट्स रहते हैं। प्रत्येक एंट्री बाद में कंटेंट स्ट्रीम के भीतर नाम (जैसे `GS0`) से रेफ़र की जाती है।

## चरण 4: नया ग्राफ़िक्स स्टेट डिक्शनरी बनाएं

ग्राफ़िक्स स्टेट डिक्शनरी में ऐसे पैरामीटर होते हैं जो रेंडरिंग को प्रभावित करते हैं। इस उदाहरण में हम सेट करते हैं:

* `CA` – स्ट्रोक अपारदर्शिता (1 = पूरी तरह अपारदर्शी)।
* `ca` – फ़िल अपारदर्शिता (0.5 = 50 % ट्रांसपेरेंट)।
* `BM` – ब्लेंड मोड (`Normal`)।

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

**अंतर्दृष्टि:** ये कुंजियाँ PDF स्पेसिफिकेशन (§8.4.5) के अनुसार हैं। `CA` और `ca` क्रमशः स्ट्रोकिंग और नॉन‑स्ट्रोकिंग ऑपरेशन्स के लिए अल्फा कॉन्स्टेंट को नियंत्रित करती हैं। `BM` ड्रॉइंग के समय उपयोग किए जाने वाले ब्लेंड मोड को चुनता है।

## चरण 5: कस्टम ग्राफ़िक्स स्टेट को एक यूनिक नाम के तहत डालें

आप कोई भी ऐसा नाम चुन सकते हैं जो मौजूदा एंट्रीज़ से टकराए नहीं। यहाँ हम `GS0` उपयोग करते हैं।

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**परिणाम:** पेज की रिसोर्स डिक्शनरी अब `/GS0` एंट्री रखती है जिसे किसी भी कंटेंट स्ट्रीम में `gs` ऑपरेटर के साथ रेफ़र किया जा सकता है।

## वैकल्पिक चरण 6: कस्टम ग्राफ़िक्स स्टेट को ड्रॉइंग ऑपरेशन पर लागू करें

यदि आप तुरंत प्रभाव देखना चाहते हैं, तो एक साधा रेक्टैंगल जोड़ें जो नए स्टेट का उपयोग करता हो।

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

**व्याख्या:** `SetExtGraphicsState` `gs` ऑपरेटर को नाम `GS0` के साथ इन्सर्ट करता है। उसके बाद का रेक्टैंगल 50 % अपारदर्शिता के साथ फ़िल होता है क्योंकि हमने `ca` वैल्यू सेट की थी।

## चरण 7: संशोधित PDF को सहेजें

अंत में, अपडेटेड दस्तावेज़ को नई फ़ाइल में लिखें।

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

जब आप `output.pdf` को PDF व्यूअर में खोलेंगे, तो `GS0` के साथ ड्रॉ किया गया कोई भी कंटेंट निर्दिष्ट ट्रांसपेरेंसी और ब्लेंड मोड के साथ दिखाई देगा।

### अपेक्षित आउटपुट

* `output.pdf` फ़ाइल में मूल पेज़ के साथ, यदि आपने वैकल्पिक चरण चलाया है, तो 50 % अपारदर्शिता वाला एक लाल रेक्टैंगल भी होगा।
* पेज की रिसोर्स डिक्शनरी अब इस प्रकार की एंट्री शामिल करती है:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

यह पुष्टि करता है कि **कस्टम ग्राफ़िक्स स्टेट** सफलतापूर्वक जोड़ी गई है।

## सामान्य प्रश्न और किनारे के मामलों

| प्रश्न | उत्तर |
|----------|--------|
| **यदि पेज में ExtGState एंट्री नहीं है तो क्या होगा?** | `DictionaryEditor["ExtGState"]` स्वतः एक खाली डिक्शनरी बनाता है, इसलिए आप बिना किसी पूर्व जाँच के एंट्री जोड़ सकते हैं। |
| **क्या मैं एक ही ग्राफ़िक्स स्टेट को कई पेजों पर पुन: उपयोग कर सकता हूँ?** | हाँ। डिक्शनरी को एक बार बनाएं और प्रत्येक पेज की `/ExtGState` डिक्शनरी में रेफ़रेंस जोड़ें, या वही एंट्री प्रत्येक पेज के रिसोर्सेज में डालें। |
| **क्या मुझे दस्तावेज़ को मैन्युअली बंद करना पड़ेगा?** | `using` स्टेटमेंट `Document` ऑब्जेक्ट को डिस्पोज़ कर देता है, जो सभी बदलावों को फ्लश करता है और फ़ाइल हैंडल रिलीज़ करता है। |
| **कौन से ब्लेंड मोड सपोर्टेड हैं?** | PDF 1.4+ में `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, और `Luminosity` परिभाषित हैं। इन नामों को `BM` कुंजी के वैल्यू के रूप में उपयोग करें। |
| **यह हाई‑लेवल API से कैसे अलग है?** | हाई‑लेवल API (जैसे `PdfPage.AddImage`) ग्राफ़िक्स स्टेट को एब्स्ट्रैक्ट कर देती है। COS डिक्शनरी को एडिट करने से आपको रेंडरिंग पैरामीटर्स पर सूक्ष्म नियंत्रण मिलता है, जो हाई‑लेवल API नहीं देती। |

## पुनरावलोकन

अब आप जानते हैं कि **कस्टम ग्राफ़िक्स स्टेट** को Aspose.Pdf के साथ कैसे बनाएं, ExtGState डिक्शनरी को एडिट करें, अपारदर्शिता और ब्लेंड मोड पैरामीटर सेट करें, और बदलावों को सहेजें। यह तकनीक ट्रांसपेरेंट ओवरले, कस्टम ब्लेंड ऑपरेशन्स, और प्रति‑ऑब्जेक्ट ग्राफ़िक्स कंट्रोल जैसे उन्नत रेंडरिंग इफ़ेक्ट्स को सक्षम बनाती है।

## अगले कदम

* `LW` (लाइन विड्थ) या `LC` (लाइन कैप) जैसी अन्य ग्राफ़िक्स स्टेट कुंजियों का अन्वेषण करें ताकि स्ट्रोक को और कस्टमाइज़ किया जा सके। *(secondary keyword: Aspose.Pdf ExtGState editing)*
* कई कस्टम स्टेट्स को मिलाकर पुन: उपयोग योग्य रेंडरिंग प्रोफ़ाइल लाइब्रेरी बनाएं। *(secondary keyword: PDF graphics state dictionary)*
* `SetExtGraphicsState` ऑपरेटर को टेक्स्ट रेंडरिंग के साथ मिलाकर नियंत्रित अपारदर्शिता वाले वॉटरमार्क इफ़ेक्ट हासिल करें। *(secondary keyword: PDF transparency settings)*
* गहरी समझ के लिए Aspose.Pdf दस्तावेज़ में **low‑level COS manipulation** पर नज़र डालें। *(secondary keyword: modify PDF resources dictionary)*

कोड को मल्टी‑पेज दस्तावेज़ों, विभिन्न अपारदर्शिता मानों, या वैकल्पिक ब्लेंड मोड्स के लिए अनुकूलित करने में संकोच न करें। प्रयोग करने से आपके PDF वर्कफ़्लो में कस्टम ग्राफ़िक्स स्टेट्स की पूरी क्षमता उजागर होगी।

## आप आगे क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोचेज़ को एक्सप्लोर करने में मदद करेंगे।

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}