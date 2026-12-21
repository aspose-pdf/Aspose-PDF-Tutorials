---
category: general
date: 2026-12-20
description: Aspose.Pdf for .NET kullanarak PDF üzerine dikdörtgen çizin ve şeffaflık
  ekleyin. Yarı şeffaf sarı bir dikdörtgen oluşturmak için kesin adımları, kodu ve
  ipuçlarını öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: tr
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: PDF'de dikdörtgen çizin ve şeffaflık ekleyin – adım adım rehber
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
title: PDF'de dikdörtgen çiz ve şeffaflık ekle – tam rehber
url: /tr/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDF üzerinde dikdörtgen çizme ve şeffaflık ekleme – tam kılavuz

Eğer **PDF üzerinde dikdörtgen çizmek** ve **PDF'e şeffaflık eklemek** istiyorsanız, bu kılavuz hazır‑çalıştırılabilir bir çözüm sunar. Mevcut bir PDF'i nasıl yükleyeceğinizi, opaklığı tanımlayan bir `ExtGState` nesnesi oluşturmayı ve Aspose.Pdf for .NET kullanarak %50 dolgu şeffaflığına sahip sarı bir dikdörtgen nasıl çizeceğinizi öğreneceksiniz.

Bu öğretici, ihtiyacınız olan her şeyi kapsar: gerekli NuGet paketleri, her kod satırı, grafik durumunun neden önemli olduğu ve eksik kaynak girdileri ya da geçersiz opaklık değerleri gibi yaygın tuzaklardan nasıl kaçınılacağı. Sonunda, herhangi bir C# projesine ekleyebileceğiniz bağımsız bir örnek elde edeceksiniz.

## Önkoşullar

Başlamadan önce şunların kurulu olduğundan emin olun:

* .NET 6.0 SDK veya daha yeni bir sürüm (kod .NET Framework 4.7+ ile de çalışır).  
* Visual Studio 2022 veya C# destekleyen herhangi bir IDE.  
* Aspose.Pdf for .NET lisansı (ücretsiz deneme sürümü test için yeterlidir).  
* Kodunuzdan referans verebileceğiniz bir klasörde bulunan `input.pdf` adlı bir PDF dosyası.

Ek üçüncü‑taraf kütüphanelerine ihtiyaç yoktur.

## PDF üzerinde dikdörtgen çizme – belgeyi yükleme

İlk adım, kaynak PDF'i açmaktır. Bir `using` ifadesi, belgenin doğru şekilde dispose edilmesini sağlayarak dosya kilitlenmelerini önler.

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

*Bu neden önemlidir*: `Document` PDF dosyasının tamamını bellekte temsil eder. `using` bloğu içinde açmak, değişiklikleri kaydettikten hemen sonra dosya tutamacının serbest bırakılmasını garantiler.

## PDF'e şeffaflık ekleme – ExtGState girdisi oluşturma

PDF grafikleri, opaklık gibi grafik‑durumu parametrelerini saklamak için bir **ExtGState** sözlüğü kullanır. Aspose.Pdf bu işlevi `ExtGState` sınıfı aracılığıyla sunar; bu sınıfı sayfanın kaynaklarına eklemeniz gerekir.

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

*Bu neden önemlidir*: `FillOpacity` özelliği, bir şeklin iç kısmının ne kadar şeffaf olacağını kontrol eder. Değeri 0.5 olarak ayarlamak, dikdörtgenin dolgusunu %50 şeffaf yapar; bu da **PDF'e şeffaflık ekleme** işleminin temelidir.

### Pratik ipucu

Aynı opaklığı birden fazla nesneye uygulamanız gerekiyorsa, yeni bir `ExtGState` oluşturmak yerine aynı `GS0` girdisini yeniden kullanın. Bu, dosya boyutunu azaltır ve kaynak sözlüğünü düzenli tutar.

## Dikdörtgen grafiğini oluşturma

Şimdi şekli çizebiliriz. Daha önce tanımladığımız grafik durumunu, `GraphicsState` özelliğini ayarlayarak dikdörtgene ilişkilendiririz.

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

*Bu neden önemlidir*: `GraphicsState = "GS0"` ayarı, PDF renderlayıcısına daha önce tanımlanan opaklık değerlerini kullanmasını söyler. Dikdörtgen sarı görünür, ancak dolgu %50 şeffaflığı korur.

### Kenar durumu

Dikdörtgen tamamen opak görünüyorsa, `ExtGState` girdisinin `page.Resources.ExtGState` içine doğru şekilde eklendiğini doğrulayın. Bazı PDF'lerde birden fazla kaynak sözlüğü (ör. XObject'ler için) bulunabilir; hedef sayfaya ait sözlüğü düzenlediğinizden emin olun.

## Değiştirilmiş PDF'i kaydetme

Son olarak, güncellenen belgeyi diske yazın.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Programı çalıştırdıktan sonra `output.pdf` dosyasını açın. İç kısmı yarı şeffaf bir sarı dikdörtgen görmelisiniz; altındaki içerik görünür olacaktır.

## Tam, çalıştırılabilir örnek

Her şeyi bir araya getirdiğimizde, derleyip çalıştırabileceğiniz tek bir dosya aşağıdadır.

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

**Beklenen çıktı**

Program çalıştırıldığında `output.pdf` oluşturulur. Herhangi bir PDF görüntüleyicide açtığınızda, içi %50 şeffaf bir sarı dikdörtgen göreceksiniz; bu da altındaki metin ya da görsellerin görünmesini sağlar.

## Sonuç

Artık **PDF üzerinde dikdörtgen çizme** ve **PDF'e şeffaflık ekleme** işlemlerini Aspose.Pdf for .NET kullanarak nasıl yapacağınızı biliyorsunuz. Temel adımlar şunlardır:

1. Belgeyi yükleyin.  
2. İstenen opaklığa sahip bir `ExtGState` ekleyin.  
3. Bir `Rectangle` şekli oluşturun, grafik durumunu atayın ve sayfaya ekleyin.  
4. Belgeyi kaydedin.

Buradan itibaren farklı renkler, opaklık seviyeleri veya başka şekiller (elips, çokgen) deneyebilirsiniz. Ayrıca karmaşık katmanlama efektleri için birden fazla grafik durumu birleştirmeyi keşfedebilirsiniz. İyi kodlamalar!

## Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak tam çalışan kod örnekleri ve adım‑adım açıklamalar içerir.

- [C#'ta Aspose.Pdf API kullanarak PDF üzerine dikdörtgen çizme](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [C#'ta PDF Belgesi Oluşturma – PDF'e Sayfa Ekleme ve Dikdörtgen Çizme](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Aspose.PDF for .NET kullanarak PDF'de Çapraz Çizgiler Çizme](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}