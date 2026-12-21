---
category: general
date: 2026-12-20
description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
  Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: hi
lastmod: 2026-12-20
og_description: Aspose.Pdf for .NET का उपयोग करके PDF पर 50 % अपारदर्शिता के साथ आयत
  बनाएं। यह ट्यूटोरियल सटीक कोड दिखाता है और समझाता है कि प्रत्येक कॉल क्यों महत्वपूर्ण
  है।
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: PDF पर आयत बनाएं और पारदर्शिता जोड़ें – चरण‑दर‑चरण मार्गदर्शिका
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
title: draw rectangle on pdf and add transparency – complete guide
url: /hi/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDF पर आयत बनाएं और पारदर्शिता जोड़ें – पूर्ण गाइड

यदि आपको **draw rectangle on pdf** करते समय **add transparency to pdf** जोड़ने की आवश्यकता है, तो यह गाइड तैयार‑से‑चलाने वाला समाधान प्रदान करता है। आप सीखेंगे कि मौजूदा PDF को कैसे लोड करें, एक `ExtGState` ऑब्जेक्ट बनाएं जो अपारदर्शिता (opacity) को परिभाषित करता है, और Aspose.Pdf for .NET का उपयोग करके 50 % भराव पारदर्शिता के साथ एक पीला आयत रेंडर करें।

यह ट्यूटोरियल वह सब कवर करता है जिसकी आपको ज़रूरत है: आवश्यक NuGet पैकेज, प्रत्येक कोड लाइन, ग्राफ़िक्स स्टेट क्यों महत्वपूर्ण है, और सामान्य pitfalls जैसे कि रिसोर्स एंट्रीज़ की कमी या अमान्य opacity मानों से कैसे बचें। अंत तक आपके पास एक self‑contained उदाहरण होगा जिसे आप किसी भी C# प्रोजेक्ट में डाल सकते हैं।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* .NET 6.0 SDK या बाद का संस्करण (कोड .NET Framework 4.7+ के साथ भी काम करता है)।  
* Visual Studio 2022 या कोई भी IDE जो C# को सपोर्ट करता हो।  
* Aspose.Pdf for .NET लाइसेंस (फ़्री इवैल्यूएशन टेस्टिंग के लिए काम करता है)।  
* `input.pdf` नाम की एक PDF फ़ाइल जो आप अपने कोड से रेफ़रेंस कर सकें।

कोई अतिरिक्त थर्ड‑पार्टी लाइब्रेरीज़ आवश्यक नहीं हैं।

## PDF पर आयत बनाएं – दस्तावेज़ लोड करें

पहला कदम स्रोत PDF को खोलना है। `using` स्टेटमेंट का उपयोग करने से यह सुनिश्चित होता है कि दस्तावेज़ सही तरीके से डिस्पोज़ हो, जिससे फ़ाइल लॉक नहीं होते।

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

*Why this matters*: `Document` पूरे PDF फ़ाइल को मेमोरी में दर्शाता है। इसे `using` ब्लॉक के साथ खोलने से फ़ाइल हैंडल तुरंत रिलीज़ हो जाता है जैसे ही हम परिवर्तन सहेजना समाप्त करते हैं।

## PDF में पारदर्शिता जोड़ें – ExtGState प्रविष्टि बनाएं

PDF ग्राफ़िक्स **ExtGState** डिक्शनरी का उपयोग करके ग्राफ़िक्स‑स्टेट पैरामीटर जैसे opacity को स्टोर करता है। Aspose.Pdf इसे `ExtGState` क्लास के माध्यम से एक्सपोज़ करता है, जिसे आप पेज के रिसोर्सेज़ में जोड़ते हैं।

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

*Why this matters*: `FillOpacity` प्रॉपर्टी यह नियंत्रित करती है कि किसी आकार के अंदरूनी भाग कितनी पारदर्शी हो। इसे 0.5 सेट करने से आयत का भराव 50 % पारदर्शी हो जाता है, जो **add transparency to pdf** का मूल है।

### व्यावहारिक टिप

यदि आपको कई ऑब्जेक्ट्स पर समान opacity चाहिए, तो नया `ExtGState` बनाने के बजाय वही `GS0` एंट्री पुनः उपयोग करें। इससे फ़ाइल आकार घटता है और रिसोर्स डिक्शनरी साफ़ रहती है।

## आयत ग्राफ़िक बनाएं

अब हम आकार को ड्रॉ कर सकते हैं। हम आयत को उस ग्राफ़िक्स स्टेट से जोड़ते हैं जिसे हमने अभी परिभाषित किया है, `GraphicsState` प्रॉपर्टी सेट करके।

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

*Why this matters*: `GraphicsState = "GS0"` सेट करने से हम PDF रेंडरर को पहले परिभाषित opacity मानों का उपयोग करने के लिए कहते हैं। आयत पीला दिखता है, लेकिन भराव 50 % पारदर्शिता को सम्मानित करता है।

### किनारा मामला

यदि आयत पूरी तरह अपारदर्शी दिखे, तो यह सत्यापित करें कि `ExtGState` एंट्री सही तरीके से `page.Resources.ExtGState` में जोड़ी गई है। कुछ PDFs में कई रिसोर्स डिक्शनरीज़ होती हैं (जैसे XObjects के लिए); सुनिश्चित करें कि आप लक्ष्य पेज की डिक्शनरी को एडिट कर रहे हैं।

## संशोधित PDF सहेजें

अंत में, अपडेटेड दस्तावेज़ को डिस्क पर लिखें।

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

प्रोग्राम चलाने के बाद, `output.pdf` खोलें। आपको एक पीला आयत दिखेगा जिसका अंदरूनी भाग अर्ध‑पारदर्शी है, जिससे नीचे की कोई भी सामग्री दिखाई दे सके।

## पूर्ण, चलाने योग्य उदाहरण

सब कुछ एक साथ रखते हुए, यहाँ एक सिंगल फ़ाइल है जिसे आप कंपाइल और रन कर सकते हैं।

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

**Expected output**

प्रोग्राम चलाने से `output.pdf` बनता है। इसे किसी भी PDF व्यूअर में खोलें और आपको एक पीला आयत दिखेगा जिसका अंदरूनी भाग 50 % पारदर्शी है, जिससे नीचे का कोई भी टेक्स्ट या इमेज़ दिखाई देगा।

## निष्कर्ष

आप अब जानते हैं कि Aspose.Pdf for .NET का उपयोग करके **draw rectangle on pdf** और **add transparency to pdf** कैसे किया जाता है। मुख्य कदम हैं:

1. दस्तावेज़ लोड करें।  
2. इच्छित opacity के साथ `ExtGState` जोड़ें।  
3. `Rectangle` आकार बनाएं, ग्राफ़िक्स स्टेट असाइन करें, और पेज में जोड़ें।  
4. दस्तावेज़ सहेजें।

अब आप विभिन्न रंगों, opacity स्तरों, या अन्य आकारों (ellipse, polygon) के साथ प्रयोग कर सकते हैं। आप कई ग्राफ़िक्स स्टेट्स को मिलाकर जटिल लेयरिंग इफ़ेक्ट्स भी बना सकते हैं। Happy coding!

## आपको आगे क्या सीखना चाहिए?

निम्नलिखित ट्यूटोरियल्स करीबी संबंधित विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में निपुण हो सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [C# में Aspose.Pdf API का उपयोग करके PDF पर आयत बनाएं](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [C# में PDF दस्तावेज़ बनाएं – PDF में पेज जोड़ें और आयत बनाएं](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Aspose.PDF for .NET का उपयोग करके PDF में विकर्ण रेखाएँ बनाएं](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}