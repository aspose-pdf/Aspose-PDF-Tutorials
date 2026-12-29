---
category: document-processing
date: 2026-12-28
description: Aspose.PDF kullanarak bir PDF'de dolgu opaklığını nasıl değiştireceğinizi
  öğrenin, değiştirilmiş PDF dosyalarını kaydedin ve özel şeffaflık için karıştırma
  modunu uygulayın.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: tr
lastmod: 2026-12-28
og_description: Bir PDF'de doldurma opakitesini değiştirin, değiştirilmiş PDF'yi kaydedin
  ve Aspose.PDF kullanarak karışım modunu uygulayın. PDF şeffaflığını kontrol etmek
  için bu tam örneği izleyin.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Aspose.PDF ile bir PDF'te dolgu opaklığını değiştirin – adım adım kılavuz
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
title: Aspose.PDF ile bir PDF'de dolgu opaklığını nasıl değiştirirsiniz
url: /tr/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PDF ile bir PDF'te dolgu opaklığını nasıl değiştirirsiniz

Mevcut bir PDF'te **dolgu opaklığını değiştirmek** istiyorsanız, bu kılavuz eksiksiz, çalıştırılabilir bir çözüm sunar. Dolgu opaklığını nasıl ayarlayacağınızı, bir blend modunu nasıl uygulayacağınızı ve Aspose.PDF .NET kütüphanesini kullanarak **değiştirilmiş PDF** dosyalarını nasıl **kaydedeceğinizi** öğreneceksiniz.

Dolgu opaklığını değiştirmek, filigran oluşturmak, grafik üst üste bindirmek veya hafif gölgelendirme eklemek istediğinizde yaygın bir gereksinimdir. Aşağıdaki adımlar, proje kurulumundan ortaya çıkan PDF'nin doğrulanmasına kadar her şeyi kapsar.

## Prerequisites

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 SDK veya daha yeni bir sürüm  
* Visual Studio 2022 (veya herhangi bir C# IDE)  
* Aspose.PDF for .NET lisansı veya ücretsiz bir değerlendirme anahtarı  
* Kod içinde referans verebileceğiniz bir klasörde bulunan `input.pdf` adlı PDF dosyası  

Bu gereksinimler minimumdur; kod Windows, macOS ve Linux'ta çalışır çünkü Aspose.PDF platform bağımsızdır.

## Step 1: Create a new C# console project

Bir terminal veya Visual Studio komut istemcisi açın ve şu komutu çalıştırın:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` komutu, **PDF şeffaflığını değiştirmek** için gereken graphics‑state sözlüğünü destekleyen en son stabil Aspose.PDF sürümünü indirir.

## Step 2: Load the PDF document

`YOUR_DIRECTORY/` kısmını `input.pdf` dosyasını içeren mutlak ya da göreli yol ile değiştirin.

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

Belgeyi bir `using` bloğu içinde yüklemek, işlem tamamlandığında tüm dosya tutucularının otomatik olarak serbest bırakılmasını garanti eder.

## Step 3: Create a graphics‑state object with the desired opacity

Aspose.PDF, PDF **ExtGState** sözlüğüne doğrudan karşılık gelen `GraphicsState` sınıfını sunar. Bu nesne üzerinde dolgu opaklığı (`FillOpacity`), kenar opaklığı (`StrokeOpacity`) ve blend modu (`BlendMode`) ayarlayabilirsiniz.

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

* `FillOpacity`, doldurulmuş yolların opaklığını kontrol eder – bu, istediğiniz **dolgu opaklığını değiştirme** işlemidir.  
* `StrokeOpacity`, kenar çizgili yolların opaklığını kontrol eder.  
* `BlendMode`, özel bir blend modu uygulamanızı sağlar; varsayılan `Normal`dır, ancak `Multiply` veya `Overlay` gibi herhangi bir PDF‑standardı adıyla değiştirilebilir.

### Pro ipucu
Birden fazla opaklık ayarı gerekiyorsa, ek girişler (`GS1`, `GS2`, …) oluşturun ve içerik akışında uygun anahtarı referans alın.

## Step 4: Use the graphics state in a content stream (optional)

Etkiyi hemen görmek istiyorsanız, yeni graphics state'i kullanan yarı‑şeffaf bir dikdörtgen çizebilirsiniz. `ContentStream` sınıfı, düşük‑seviye PDF operatörleri oluşturmanıza olanak tanır.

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

Yalnızca mevcut nesneleri değiştirmek istiyorsanız, yeni bir akış eklemek yerine orijinal içerik akışını düzenleyebilirsiniz. Bu yaklaşım daha ileri düzeydedir ve aşağıdaki **Aspose PDF örneği** bölümünde ele alınmıştır.

## Step 5: Save the modified PDF

Son olarak, güncellenmiş belgeyi yeni bir dosyaya yazın:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

`Save` yöntemi aynı ada sahip mevcut bir dosyanın üzerine yazar; bu yüzden kaynağı değiştirmek isterseniz orijinal dosya adını da kullanabilirsiniz.

### Expected output

Programı çalıştırdığınızda bir onay satırı basılır:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

`output.pdf` dosyasını açtığınızda, (isteğe bağlı içerik akışı eklediyseniz) yarı‑şeffaf mavi bir dikdörtgenle birlikte orijinal sayfa gösterilir. Dikdörtgenin dolgu opaklığı %50'dir ve **dolgu opaklığını değiştirme** işleminin başarılı olduğunu gösterir.

## Full source code – a complete **Aspose PDF example**

Aşağıdaki kodu `Program.cs` dosyanıza kopyalayın, `pdfDir` yolunu ayarlayın ve başka bir değişiklik yapmadan çalıştırın.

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

Bu programı çalıştırdığınızda, `input.pdf` ile aynı sayfalara sahip ve tanımladığınız şeffaflık değişikliklerini içeren bir `output.pdf` oluşturulur.

## Common questions and edge‑case handling

### How does this differ from using `PdfCanvas`?

`PdfCanvas`, yüksek‑seviye çizim yöntemleri sunar ancak düşük‑seviye graphics‑state sözlüğünü soyutlar. `ExtGState`'i doğrudan düzenlemek (gösterildiği gibi) **PDF şeffaflığını değiştirme** üzerinde ince ayar yapmanızı sağlar; bu sadece yeni çizilen nesneler için değil, mevcut içerik için de geçerlidir.

### What if the PDF already contains an `ExtGState` entry named `GS0`?

Aynı anahtarla yeni bir giriş atamak önceki tanımı üzerine yazar. Orijinali korumak isterseniz farklı bir anahtar (ör. `GS1`) seçin ve içerik akışınızda bu anahtarı referans alın.

### Can I change opacity for only a subset of objects on the page?

Evet. Etkilemek istediğiniz nesnelerden önce `q` (graphics state kaydet) ekleyin, `GS0 gs` uygulayın, nesneleri çizin, ardından `Q` (graphics state geri yükle) ile opaklık değişikliğini yalnızca seçilen çizim komutlarına izole edin.

### Is the `GraphicsState` class available in all Aspose.PDF versions?

`GraphicsState`, Aspose.PDF for .NET sürüm 21.12'den beri mevcuttur. Daha eski bir sürüm kullanıyorsanız, yukarıdaki özelliklere erişmek için en son pakete yükseltmeniz gerekir.

## Conclusion

Artık Aspose.PDF ile bir PDF'te **dolgu opaklığını değiştirme**, **blend modunu uygulama** ve **değiştirilmiş PDF** dosyalarını güvenli bir şekilde **kaydetme** konularını biliyorsunuz. Örnek, graphics‑state sözlüğünün düşük‑seviye manipülasyonunu ve etkiyi görselleştirmek için isteğe bağlı bir içerik‑akışı eklemesini göstermektedir.

Sonraki adımda, **kenar opaklığını değiştirme**, **şeffaflık içeren görüntü filigranları ekleme** veya **birden çok PDF'yi toplu işleme** gibi ilgili konuları keşfedin. Bu konular, az önce öğrendiğiniz `GraphicsState` temelleri üzerine inşa edilmiştir. İyi kodlamalar!

## What Should You Learn Next?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımları keşfetmeniz için adım‑adım açıklamalı tam çalışan kod örnekleri içerir.

- [Change PDF Opacity with Aspose.PDF – Complete C# Guide](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [How to change PDF transparency in C# using Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [How to Change Stamp Positions in PDFs Using Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}