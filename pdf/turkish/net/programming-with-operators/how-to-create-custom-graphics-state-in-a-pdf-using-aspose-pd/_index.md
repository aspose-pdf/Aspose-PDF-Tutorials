---
category: general
date: 2026-12-02
description: Aspose.Pdf ile bir PDF'de özel grafik durumu oluşturmayı öğrenin. Kılavuz,
  ExtGState düzenlemesi, şeffaflık ayarları ve değiştirilmiş belgenin kaydedilmesini
  kapsar.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: tr
lastmod: 2026-12-02
og_description: Aspose.Pdf ile bir PDF'de özel grafik durumu oluşturun. Bu öğreticide
  ExtGState sözlüğünü nasıl düzenleyeceğiniz, şeffaflığı nasıl ayarlayacağınız ve
  sonucu nasıl kaydedeceğiniz gösterilmektedir.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: PDF'de Özel Grafik Durumu Oluşturma – Adım Adım Aspose.Pdf Rehberi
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
title: Aspose.Pdf kullanarak PDF'de özel grafik durumu nasıl oluşturulur
url: /tr/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Pdf kullanarak bir PDF'de özel grafik durumu oluşturma

Bir PDF'de **özel grafik durumu oluşturmanız** gerekiyorsa, bu öğretici Aspose.Pdf for .NET ile tam süreci gösterir. Sayfanın kaynak sözlüğünü nasıl düzenleyeceğinizi, şeffaflık ve karıştırma modu parametrelerini nasıl tanımlayacağınızı ve güncellenen dosyayı diske nasıl yazacağınızı göreceksiniz.

Grafik durumu ile çalışmak, çizgi opaklığını, dolgu opaklığını ve karıştırma işlemlerini nesne bazında kontrol etmenizi sağlar. Aşağıdaki örnek mevcut bir PDF'in ilk sayfasını değiştirir, `GS0` adlı yeni bir ExtGState girdisi ekler ve sonucu `output.pdf` olarak kaydeder. Aspose.Pdf kütüphanesinin dışındaki hiçbir araç gerekmemektedir.

Ayrıca şunları da öğreneceksiniz:

* Bir sayfanın kaynaklarının **ExtGState sözlüğüne** erişme.
* `CA`, `ca` ve `BM` anahtarlarıyla bir **PDF grafik durumu sözlüğü** oluşturma.
* Özel durumu daha sonra bir içerik akışına uygulama (tamamlayıcılık için gösterilen isteğe bağlı adım).

Bu öğretici, temel bir .NET geliştirme ortamına ve Aspose.Pdf NuGet paketine referansınızın olduğuna varsayar.

## Önkoşullar

* .NET 6.0 veya üzeri (kod .NET Framework 4.6+ ile de çalışır).
* Aspose.Pdf for .NET (`dotnet add package Aspose.Pdf` komutuyla kurulur).
* `YOUR_DIRECTORY/input.pdf` konumunda bir giriş PDF dosyası.

## Adım 1: PDF belgesini yükleme

İlk işlem, kaynak PDF'i bir `using` bloğu içinde açar, böylece dosya tutamağı otomatik olarak serbest bırakılır.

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

**Neden önemli:** Belgeyi yüklemek, sayfaları, kaynakları ve grafik durumu düzenlemesi için gerekli düşük seviyeli COS nesnelerini ortaya çıkaran bellek içi bir temsil oluşturur.

## Adım 2: İlk sayfayı ve onun kaynak sözlüğünü alın

Bir PDF sayfası, kaynaklarını (yazı tipleri, görüntüler, grafik durumları vb.) sayfa nesnesine eklenmiş bir sözlükte depolar.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Açıklama:** `DictionaryEditor`, temel COS sözlüğüne indeks tabanlı kolay erişim sağlar. `Resources` özelliği `Font`, `XObject` ve `ExtGState` gibi girdileri tutar.

## Adım 3: ExtGState girdisine erişin (veya oluşturun)

`ExtGState` anahtarı zaten mevcut olabilir. Eğer yoksa, Aspose.Pdf sizin için boş bir sözlük oluşturur.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Neden bu adım gerekir:** **ExtGState sözlüğü**, özel grafik durumu nesnelerinin bulunduğu yerdir. Her girdi, içerik akışları içinde adla (ör. `GS0`) daha sonra referans alınır.

## Adım 4: Yeni bir grafik durumu sözlüğü oluşturma

Bir grafik durumu sözlüğü, renderlemeyi etkileyen parametreleri içerir. Bu örnekte şunları ayarlıyoruz:

* `CA` – çizgi opaklığı (1 = tamamen opak).
* `ca` – dolgu opaklığı (0.5 = %50 şeffaf).
* `BM` – karıştırma modu (`Normal`).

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

**İçgörü:** Anahtarlar PDF spesifikasyonuna (§8.4.5) göre belirlenir. `CA` ve `ca` sırasıyla çizgi ve dolgu işlemleri için alfa sabitini kontrol eder. `BM` çizim sırasında kullanılan karıştırma modunu seçer.

## Adım 5: Özel grafik durumunu benzersiz bir ad altında ekleme

Mevcut girdilerle çakışmayan herhangi bir ad seçebilirsiniz. Burada `GS0` kullanıyoruz.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Sonuç:** Sayfanın kaynak sözlüğü artık herhangi bir içerik akışında `gs` operatörüyle referans alınabilecek `/GS0` girdisini içeriyor.

## İsteğe Bağlı Adım 6: Özel grafik durumunu bir çizim işlemine uygulama

Etkisini hemen görmek istiyorsanız, yeni durumu kullanan basit bir dikdörtgen ekleyin.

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

**Açıklama:** `SetExtGraphicsState`, `GS0` adıyla `gs` operatörünü ekler. Sonraki dikdörtgen, tanımladığımız `ca` değeri nedeniyle %50 opaklıkla doldurulur.

## Adım 7: Değiştirilen PDF'i kaydetme

Son olarak, güncellenen belgeyi yeni bir dosyaya yazın.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

`output.pdf` dosyasını bir PDF görüntüleyicide açtığınızda, `GS0` ile çizilen tüm içerikler belirtilen şeffaflık ve karıştırma modu ile görünecektir.

### Beklenen çıktı

* `output.pdf` dosyası, orijinal sayfaları ve isteğe bağlı adımı çalıştırdıysanız %50 şeffaflıkta render edilen kırmızı bir dikdörtgen içerir.
* Sayfanın kaynak sözlüğü artık aşağıdakine benzer bir girdi içerir:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Bu, **özel grafik durumunun** başarıyla eklendiğini doğrular.

## Yaygın sorular ve kenar durumları

| Soru | Cevap |
|----------|--------|
| **Sayfada ExtGState girişi yoksa ne olur?** | `DictionaryEditor["ExtGState"]` otomatik olarak boş bir sözlük oluşturur, böylece önceden kontrol etmeden güvenle girdiler ekleyebilirsiniz. |
| **Aynı grafik durumunu birden fazla sayfada yeniden kullanabilir miyim?** | Evet. Sözlüğü bir kez oluşturup her sayfanın `/ExtGState` sözlüğüne bir referans ekleyebilir veya aynı girdiyi her sayfanın kaynaklarına ekleyebilirsiniz. |
| **Belgeyi manuel olarak kapatmam gerekiyor mu?** | `using` ifadesi `Document` nesnesini yok eder, bu da tüm değişiklikleri yazar ve dosya tutamaçlarını serbest bırakır. |
| **Hangi karıştırma modları destekleniyor?** | PDF 1.4+ `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` ve `Luminosity` karıştırma modlarını tanımlar. `BM` anahtarı için değer olarak bu isimlerden herhangi birini kullanabilirsiniz. |
| **Bu, yüksek seviyeli API kullanmaktan nasıl farklıdır?** | Yüksek seviyeli API (ör. `PdfPage.AddImage`) grafik durumunu soyutlar. COS sözlüğünü düzenlemek, yüksek seviyeli API'nin ortaya çıkarmadığı render parametreleri üzerinde ayrıntılı kontrol sağlar. |

## Özet

Artık Aspose.Pdf ile bir PDF'de **özel grafik durumu oluşturma**, ExtGState sözlüğünü düzenleme, opaklık ve karıştırma modu parametrelerini tanımlama ve değişiklikleri kalıcı hale getirme konusunda bilgi sahibisiniz. Bu teknik, şeffaf üst katmanlar, özel karıştırma işlemleri ve nesne bazlı grafik kontrolü gibi gelişmiş render efektlerini mümkün kılar.

## Sonraki adımlar

* `LW` (çizgi genişliği) veya `LC` (çizgi ucu) gibi diğer grafik durumu anahtarlarını keşfederek çizgileri daha da özelleştirin. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Birden fazla özel durumu birleştirerek yeniden kullanılabilir render profilleri kütüphanesi oluşturun. *(secondary keyword: PDF graphics state dictionary)*
* `SetExtGraphicsState` operatörünü metin renderiyle birleştirerek kontrol edilen opaklıkta filigran etkileri elde edin. *(secondary keyword: PDF transparency settings)*
* PDF iç yapıları hakkında daha derin bilgiler için **düşük seviyeli COS manipülasyonu** üzerine Aspose.Pdf belgelerini inceleyin. *(secondary keyword: modify PDF resources dictionary)*

Kodları çok sayfalı belgeler, farklı opaklık değerleri veya alternatif karıştırma modları için özgürce uyarlayabilirsiniz. Deneyim, PDF iş akışlarınızdaki özel grafik durumlarının tam potansiyelini ortaya çıkaracaktır.

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Aspose.PDF ile grafik durumu ekleme ve şeffaflığı kontrol etme](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Aspose.Pdf ile grafik durumu ekleme – adım adım rehber](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [C# ile PDF'de boş grafik durumu oluşturma](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}