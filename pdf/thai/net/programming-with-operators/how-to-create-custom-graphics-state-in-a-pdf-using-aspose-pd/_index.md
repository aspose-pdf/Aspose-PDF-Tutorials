---
category: general
date: 2026-12-02
description: เรียนรู้วิธีสร้างสถานะกราฟิกแบบกำหนดเองใน PDF ด้วย Aspose.Pdf คู่มือนี้ครอบคลุมการแก้ไข
  ExtGState การตั้งค่าความโปร่งใส และการบันทึกเอกสารที่แก้ไขแล้ว
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: th
lastmod: 2026-12-02
og_description: สร้างสถานะกราฟิกแบบกำหนดเองใน PDF ด้วย Aspose.Pdf บทเรียนนี้แสดงวิธีแก้ไขพจนานุกรม
  ExtGState ตั้งค่าความโปร่งใส และบันทึกผลลัพธ์.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: สร้างสถานะกราฟิกแบบกำหนดเองใน PDF – คู่มือ Aspose.Pdf ขั้นตอนโดยขั้นตอน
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
title: วิธีสร้างสถานะกราฟิกแบบกำหนดเองใน PDF ด้วย Aspose.Pdf
url: /th/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้าง custom graphics state ใน PDF ด้วย Aspose.Pdf

หากคุณต้องการ **สร้าง custom graphics state** ใน PDF บทแนะนำนี้จะแสดงกระบวนการทั้งหมดด้วย Aspose.Pdf for .NET คุณจะได้เห็นวิธีแก้ไข resource dictionary ของหน้า, กำหนดค่าความโปร่งใสและ blend mode, และบันทึกไฟล์ที่อัปเดตกลับไปยังดิสก์

การทำงานกับ graphics state ช่วยให้คุณควบคุมความทึบของ stroke, ความทึบของ fill, และการผสมสีบนพื้นฐานของแต่ละอ็อบเจ็กต์ ตัวอย่างด้านล่างแก้ไขหน้าแรกของ PDF ที่มีอยู่แล้ว, เพิ่มรายการ ExtGState ใหม่ชื่อ `GS0`, และบันทึกผลลัพธ์เป็น `output.pdf` ไม่ต้องใช้เครื่องมือภายนอกใด ๆ นอกจากไลบรารี Aspose.Pdf

คุณจะได้เรียนรู้ว่า:

* เข้าถึง **ExtGState dictionary** ของ resource ของหน้า
* สร้าง **PDF graphics state dictionary** ด้วยคีย์ `CA`, `ca`, และ `BM`
* ใช้ state ที่กำหนดเองใน content stream (ขั้นตอนเสริมเพื่อความสมบูรณ์)

บทแนะนำนี้สมมติว่าคุณมีสภาพแวดล้อมการพัฒนา .NET เบื้องต้นและอ้างอิงไปยังแพคเกจ Aspose.Pdf NuGet

## ข้อกำหนดเบื้องต้น

* .NET 6.0 หรือใหม่กว่า (โค้ดนี้ยังทำงานกับ .NET Framework 4.6+)
* Aspose.Pdf for .NET (ติดตั้งด้วย `dotnet add package Aspose.Pdf`)
* ไฟล์ PDF อินพุตที่อยู่ใน `YOUR_DIRECTORY/input.pdf`

## ขั้นตอนที่ 1: โหลดเอกสาร PDF

การดำเนินการแรกเปิด PDF ต้นฉบับภายในบล็อก `using` เพื่อให้ไฟล์ถูกปล่อยอัตโนมัติ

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

**ทำไมจึงสำคัญ:** การโหลดเอกสารจะสร้างตัวแทนในหน่วยความจำที่เปิดเผยหน้า, resource, และอ็อบเจ็กต์ COS ระดับต่ำที่จำเป็นสำหรับการแก้ไข graphics state

## ขั้นตอนที่ 2: ดึงหน้าแรกและ resource dictionary ของมัน

หน้า PDF เก็บ resource (ฟอนต์, รูปภาพ, graphics state ฯลฯ) ไว้ใน dictionary ที่แนบกับอ็อบเจ็กต์หน้า

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**คำอธิบาย:** `DictionaryEditor` ให้การเข้าถึงแบบ index‑based ที่สะดวกต่อ dictionary COS ภายใน `Resources` มีรายการเช่น `Font`, `XObject`, และ `ExtGState`

## ขั้นตอนที่ 3: เข้าถึง (หรือสร้าง) รายการ ExtGState

คีย์ `ExtGState` อาจมีอยู่แล้ว หากไม่มี Aspose.Pdf จะสร้าง dictionary ว่างให้คุณโดยอัตโนมัติ

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**ทำไมขั้นตอนนี้จำเป็น:** **ExtGState dictionary** คือที่ที่อ็อบเจ็กต์ graphics state แบบกำหนดเองอยู่ แต่ละรายการจะถูกอ้างอิงต่อไปด้วยชื่อ (เช่น `GS0`) ภายใน content stream

## ขั้นตอนที่ 4: สร้าง graphics state dictionary ใหม่

graphics state dictionary มีพารามิเตอร์ที่ส่งผลต่อการเรนเดอร์ ในตัวอย่างนี้เราตั้งค่า:

* `CA` – ความทึบของ stroke (1 = ทึบเต็ม)
* `ca` – ความทึบของ fill (0.5 = โปร่งใส 50 %)
* `BM` – blend mode (`Normal`)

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

**ข้อมูลเชิงลึก:** คีย์เหล่านี้ตามสเปค PDF (§8.4.5) `CA` และ `ca` ควบคุมค่า alpha สำหรับการ stroke และ non‑stroking ตามลำดับ `BM` เลือกโหมดการผสมสีที่ใช้เมื่อวาด

## ขั้นตอนที่ 5: แทรก graphics state ที่กำหนดเองภายใต้ชื่อที่ไม่ซ้ำกัน

คุณสามารถเลือกชื่อใดก็ได้ที่ไม่ชนกับรายการที่มีอยู่ ที่นี่เราใช้ `GS0`

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**ผลลัพธ์:** resource dictionary ของหน้าตอนนี้มีรายการ `/GS0` ที่สามารถอ้างอิงด้วย operator `gs` ภายใน content stream ใดก็ได้

## ขั้นตอนเสริม 6: ใช้ custom graphics state กับการวาดรูป

หากต้องการเห็นผลทันที ให้เพิ่มสี่เหลี่ยมง่าย ๆ ที่ใช้ state ใหม่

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

**คำอธิบาย:** `SetExtGraphicsState` แทรก operator `gs` พร้อมชื่อ `GS0` สี่เหลี่ยมต่อมาจะถูกเติมด้วยความโปร่งใส 50 % เนื่องจากค่าของ `ca` ที่เรากำหนด

## ขั้นตอนที่ 7: บันทึก PDF ที่แก้ไขแล้ว

สุดท้ายให้เขียนเอกสารที่อัปเดตไปยังไฟล์ใหม่

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

เมื่อคุณเปิด `output.pdf` ด้วยโปรแกรมดู PDF ใด ๆ เนื้อหาที่วาดด้วย `GS0` จะปรากฏด้วยความโปร่งใสและ blend mode ที่กำหนด

### ผลลัพธ์ที่คาดหวัง

* ไฟล์ `output.pdf` มีหน้าต้นฉบับเดิมบวกกับสี่เหลี่ยมสีแดงที่เราวาด (หากทำขั้นตอนเสริม) ที่แสดงที่ความโปร่งใส 50 %
* resource dictionary ของหน้าตอนนี้มีรายการคล้ายกับ:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

ซึ่งยืนยันว่า **custom graphics state** ถูกเพิ่มสำเร็จ

## คำถามที่พบบ่อยและกรณีขอบ

| Question | Answer |
|----------|--------|
| **What if the page has no ExtGState entry?** | `DictionaryEditor["ExtGState"]` จะสร้าง dictionary ว่างโดยอัตโนมัติ ดังนั้นคุณสามารถเพิ่มรายการได้โดยไม่ต้องตรวจสอบล่วงหน้า |
| **Can I reuse the same graphics state on multiple pages?** | ใช่ คุณสามารถสร้าง dictionary ครั้งเดียวแล้วเพิ่มอ้างอิงลงใน `/ExtGState` ของแต่ละหน้า หรือเพิ่มรายการเดียวกันใน resource ของแต่ละหน้า |
| **Do I need to close the document manually?** | คำสั่ง `using` จะทำการ dispose อ็อบเจ็กต์ `Document` ซึ่งจะ flush การเปลี่ยนแปลงทั้งหมดและปล่อยไฟล์แฮนด์เลอร์ |
| **Which blend modes are supported?** | PDF 1.4+ รองรับ `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, และ `Luminosity`. ใช้ชื่อใดก็ได้เหล่านี้เป็นค่าให้กับคีย์ `BM` |
| **How does this differ from using the high‑level API?** | API ระดับสูง (เช่น `PdfPage.AddImage`) ซ่อนการจัดการ graphics state ไว้ให้ การแก้ไข COS dictionary ให้คุณควบคุมพารามิเตอร์การเรนเดอร์อย่างละเอียดที่ API ระดับสูงไม่เปิดเผย |

## สรุป

คุณได้เรียนรู้วิธี **สร้าง custom graphics state** ใน PDF ด้วย Aspose.Pdf, แก้ไข ExtGState dictionary, กำหนดค่าความโปร่งใสและ blend mode, และบันทึกการเปลี่ยนแปลง เทคนิคนี้ช่วยให้คุณทำเอฟเฟกต์การเรนเดอร์ขั้นสูง เช่น overlay โปร่งใส, การผสมสีแบบกำหนดเอง, และการควบคุม graphics ของอ็อบเจ็กต์แต่ละตัว

## ขั้นตอนต่อไป

* สำรวจคีย์ graphics state อื่น ๆ เช่น `LW` (line width) หรือ `LC` (line cap) เพื่อปรับแต่ง stroke ให้ละเอียดยิ่งขึ้น *(secondary keyword: Aspose.Pdf ExtGState editing)*
* รวมหลาย custom state เพื่อสร้างไลบรารีของโปรไฟล์การเรนเดอร์ที่นำกลับมาใช้ได้ *(secondary keyword: PDF graphics state dictionary)*
* ใช้ operator `SetExtGraphicsState` ร่วมกับการเรนเดอร์ข้อความเพื่อสร้าง watermark ที่มีความโปร่งใสควบคุมได้ *(secondary keyword: PDF transparency settings)*
* อ่านเอกสาร Aspose.Pdf เกี่ยวกับ **low‑level COS manipulation** เพื่อทำความเข้าใจโครงสร้างภายในของ PDF อย่างลึกซึ้ง *(secondary keyword: modify PDF resources dictionary)*

คุณสามารถปรับโค้ดให้ทำงานกับเอกสารหลายหน้า, เปลี่ยนค่าความโปร่งใส, หรือใช้ blend mode อื่น ๆ การทดลองจะช่วยให้คุณค้นพบศักยภาพเต็มรูปแบบของ custom graphics state ในกระบวนการทำงานกับ PDF ของคุณ

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}