---
category: general
date: 2026-11-28
description: C# में Aspose.PDF का उपयोग करके PDF की पारदर्शिता बदलें और संशोधित PDF
  फ़ाइलों को कुशलतापूर्वक सहेजना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: hi
lastmod: 2026-11-28
og_description: C# में Aspose.PDF का उपयोग करके PDF की पारदर्शिता बदलें। ग्राफ़िक्स
  स्टेट्स को संपादित करने और संशोधित PDF फ़ाइलें सहेजने के लिए इस पूर्ण गाइड का पालन
  करें।
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: Aspose.PDF के साथ PDF की पारदर्शिता बदलें – C# ट्यूटोरियल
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
title: Aspose.PDF के साथ C# में PDF की पारदर्शिता कैसे बदलें
url: /hi/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PDF के साथ C# में PDF की पारदर्शिता कैसे बदलें

यदि आपको किसी दस्तावेज़ में **PDF की पारदर्शिता बदलनी** है, तो यह गाइड आपको Aspose.PDF for .NET के साथ इसे कैसे करें, बिल्कुल दिखाएगा। आप यह भी सीखेंगे कि **संशोधित PDF** फ़ाइलों को सही तरीके से **सेव** कैसे किया जाए ताकि परिवर्तन बना रहे।

PDF की पारदर्शिता बदलना आम आवश्यकता है जब आप वॉटरमार्क ओवरले करना चाहते हैं, अर्द्ध‑पारदर्शी एनोटेशन बनाना चाहते हैं, या छवियों को पृष्ठभूमि सामग्री के साथ मिश्रित करना चाहते हैं। यह ट्यूटोरियल पूरी प्रक्रिया को कवर करता है—स्रोत PDF को लोड करने से लेकर उसके ग्राफ़िक्स स्टेट को अपडेट करने और अंत में बदली हुई फ़ाइल को सेव करने तक।

## पूर्वापेक्षाएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

- .NET 6.0 या बाद का संस्करण स्थापित  
- Aspose.PDF for .NET लाइसेंस (या एक मुफ्त इवैल्यूएशन की)  
- `input.pdf` नामक PDF फ़ाइल जो किसी ऐसे फ़ोल्डर में स्थित हो जिसे आप संदर्भित कर सकें (वास्तविक पथ के लिए `YOUR_DIRECTORY` को बदलें)  

`Aspose.Pdf` के अलावा कोई अतिरिक्त NuGet पैकेज आवश्यक नहीं है।

## PDF पारदर्शिता बदलें – चरण‑दर‑चरण गाइड

PDF पारदर्शिता बदलने का मूल बिंदु पृष्ठ के रिसोर्स डिक्शनरी में *ExtGState* डिक्शनरी को संपादित करना है। इस डिक्शनरी में प्रत्येक एंट्री एक ग्राफ़िक्स स्टेट को परिभाषित करती है, जिसमें अपारदर्शिता (opacity) और ब्लेंड मोड सेटिंग्स शामिल होते हैं।

### चरण 1: PDF दस्तावेज़ लोड करें

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**इस चरण का महत्व:**  
दस्तावेज़ को खोलने से एक इन‑मेमोरी प्रतिनिधित्व बनता है जिसे Aspose.PDF हेरफेर कर सकता है। सभी बाद के परिवर्तन इस ऑब्जेक्ट पर लागू होते हैं, फिर आप इसे सेव करते हैं।

### चरण 2: पहले पृष्ठ के रिसोर्सेज़ तक पहुँचें

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**व्याख्या:**  
रिसोर्स डिक्शनरी में फ़ॉन्ट, इमेज और *ExtGState* एंट्री जैसी वस्तुएँ रखी होती हैं। इसे संपादित करके आप एक नया ग्राफ़िक्स स्टेट जोड़ सकते हैं जो पारदर्शिता को नियंत्रित करता है।

### चरण 3: ExtGState डिक्शनरी प्राप्त करें या बनाएं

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

**इसका महत्व:**  
यदि PDF पहले से ही *ExtGState* डिक्शनरी परिभाषित करता है, तो आपको उसे पुनः उपयोग करना चाहिए; अन्यथा आपको नई बनानी होगी। इससे PDF वैध बना रहता है।

### चरण 4: अपारदर्शिता मानों के साथ नया ग्राफ़िक्स स्टेट बनाएं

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

**व्याख्या:**  
- `CA` स्ट्रोक ऑपरेशन्स (आउटलाइन) की अपारदर्शिता नियंत्रित करता है।  
- `ca` फ़िल ऑपरेशन्स (सॉलिड शेप) की अपारदर्शिता नियंत्रित करता है।  
- `BM` निर्धारित करता है कि नया कंटेंट मौजूदा कंटेंट के साथ कैसे ब्लेंड होता है। इसे **Normal** रखने से सामान्य कंपोज़िटिंग व्यवहार बना रहता है।

### चरण 5: ExtGState में ग्राफ़िक्स स्टेट डालें

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**इसका महत्व:**  
की (`GS0`) एक रेफ़रेंस बन जाता है जिसे आप बाद में कंटेंट स्ट्रीम में उपयोग करके पारदर्शिता सेटिंग लागू कर सकते हैं।

### चरण 6: ग्राफ़िक्स स्टेट को पृष्ठ कंटेंट पर लागू करें (वैकल्पिक)

यदि आप नया स्टेट मौजूदा पृष्ठ तत्वों पर लागू करना चाहते हैं, तो आपको पृष्ठ की कंटेंट स्ट्रीम को संशोधित करना होगा। नीचे एक न्यूनतम उदाहरण है जो नए बनाए गए ग्राफ़िक्स स्टेट का उपयोग करके अर्द्ध‑पारदर्शी आयत बनाता है।

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**ध्यान दें:**  
यदि आपको केवल मौजूदा ऑब्जेक्ट्स (जैसे कहीं और जोड़े गए वॉटरमार्क) की पारदर्शिता बदलनी है, तो आपको उनके ग्राफ़िक्स स्टेट रेफ़रेंसेज़ को खोजकर बदलना पड़ेगा। यह अधिक उन्नत परिदृश्य है और इस बुनियादी ट्यूटोरियल के दायरे से बाहर है।

### चरण 7: संशोधित PDF को सेव करें

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**इसका महत्व:**  
`Save` को कॉल करने से अपडेटेड दस्तावेज़ डिस्क पर लिखा जाता है। फ़ाइल अब नया ग्राफ़िक्स स्टेट (`GS0`) और आपके द्वारा जोड़ी गई अतिरिक्त सामग्री दोनों को समाहित करती है।

## संशोधित PDF को सेव करना – सर्वोत्तम अभ्यास

- **ओवरराइट बनाम नई फ़ाइल:** मूल फ़ाइल को ओवरराइट करना जोखिमपूर्ण हो सकता है; नई लोकेशन (`output.pdf`) पर सेव करने से स्रोत सुरक्षित रहता है।  
- **परफ़ॉर्मेंस टिप:** यदि आप कई पृष्ठों को प्रोसेस कर रहे हैं, तो `Save` को कॉल करने से पहले बैच में संशोधन करें ताकि बार‑बार I/O से बचा जा सके।  
- **लाइसेंस जांच:** सेव करने से पहले सुनिश्चित करें कि आपका Aspose.PDF लाइसेंस लागू है (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`) नहीं तो ट्रायल वॉटरमार्क जुड़ जाएगा।

## सामान्य समस्याएँ और उनके समाधान

| लक्षण | कारण | समाधान |
|---------|-------|-----|
| `"ExtGState"` तक पहुँचते समय `KeyNotFoundException` | पृष्ठ में ExtGState डिक्शनरी नहीं है। | यदि अनुपलब्ध हो तो **चरण 3** की निर्माण लॉजिक का उपयोग करके इसे जोड़ें। |
| PDF व्यूअर में पारदर्शिता दिखाई नहीं देती | व्यूअर पुरानी सामग्री कैश कर रहा है या ग्राफ़िक्स स्टेट किसी ऑब्जेक्ट पर लागू नहीं हुआ। | सुनिश्चित करें कि कंटेंट स्ट्रीम में नया स्टेट (`GS0`) रेफ़रेंस किया गया है, जैसा कि **चरण 6** में दिखाया गया है। |
| आउटपुट फ़ाइल भ्रष्ट है | PDF संस्करण मेल नहीं खाता या आवश्यक ऑब्जेक्ट्स गायब हैं। | हमेशा Aspose.PDF को ऑब्जेक्ट रेफ़रेंसेज़ संभालने दें; दिखाए गए चरणों से बाहर लो‑लेवल COS ऑब्जेक्ट्स को मैन्युअली न बदलें। |

## पूर्ण कार्यशील उदाहरण

नीचे एक पूर्ण, तैयार‑चलाने योग्य कंसोल प्रोग्राम दिया गया है जिसमें सभी चरण शामिल हैं:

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

**अपेक्षित परिणाम:**  
प्रोग्राम चलाने से उसी डायरेक्टरी में `output.pdf` बनता है। किसी भी PDF व्यूअर में फ़ाइल खोलने पर पहले पृष्ठ पर अर्द्ध‑पारदर्शी लाल आयत (50 % फ़िल अपारदर्शिता) दिखाई देती है। नीचे की सामग्री पूरी तरह से दृश्यमान रहती है क्योंकि फ़िल अपारदर्शिता घटाई गई है।

## निष्कर्ष

आप अब जानते हैं कि Aspose.PDF for .NET का उपयोग करके **PDF की पारदर्शिता कैसे बदलें** और **संशोधित PDF फ़ाइलों को सही तरीके से कैसे सेव करें**। इस ट्यूटोरियल में दस्तावेज़ लोड करना, *ExtGState* डिक्शनरी को संपादित करना, कस्टम ग्राफ़िक्स स्टेट बनाना, वैकल्पिक रूप से उसे पृष्ठ कंटेंट पर लागू करना, और बदलावों को स्थायी बनाना शामिल था।

### अगले कदम

- विभिन्न अपारदर्शिता मान (`ca` और `CA`) के साथ प्रयोग करें ताकि वांछित दृश्य प्रभाव प्राप्त हो सके।  
- `pdfDocument.Pages` पर इटरेट करके कई पृष्ठों पर ग्राफ़िक्स स्टेट लागू करें।  
- पारदर्शिता बदलावों को इमेज ओवरले या टेक्स्ट वॉटरमार्किंग जैसी अन्य ग्राफ़िक ऑपरेशन्स के साथ संयोजित करें।  

इन तकनीकों में निपुण होकर आप ऐसे परिष्कृत PDF मैनिपुलेशन पाइपलाइन बना सकते हैं जो प्रोग्रामेटिक रूप से पारदर्शिता, ब्लेंडिंग और विज़ुअल स्टाइलिंग को संभालते हैं। कोडिंग का आनंद लें!

## आगे क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच का पता लगा सकें।

- [Aspose.PDF के साथ संशोधित PDF को सहेजें – पूर्ण C# गाइड](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Aspose.PDF के साथ PDF में पारदर्शिता जोड़ें – पूर्ण C# गाइड](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Aspose.PDF के साथ PDF की अपारदर्शिता बदलें – पूर्ण C# गाइड](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}