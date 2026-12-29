---
category: document-processing
date: 2026-12-28
description: เรียนรู้วิธีเปลี่ยนความทึบของการเติมใน PDF ด้วย Aspose.PDF, บันทึกไฟล์
  PDF ที่แก้ไขแล้ว, และใช้โหมดผสมเพื่อความโปร่งใสที่กำหนดเอง.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: th
lastmod: 2026-12-28
og_description: เปลี่ยนความทึบของการเติมใน PDF, บันทึก PDF ที่แก้ไขแล้ว, และใช้โหมดผสมด้วย
  Aspose.PDF. ทำตามตัวอย่างเต็มนี้เพื่อควบคุมความโปร่งใสของ PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: เปลี่ยนความทึบของการเติมใน PDF ด้วย Aspose.PDF – คู่มือขั้นตอนโดยละเอียด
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
title: วิธีเปลี่ยนความทึบของการเติมใน PDF ด้วย Aspose.PDF
url: /th/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีการเปลี่ยนความทึบของการเติมสีใน PDF ด้วย Aspose.PDF

หากคุณต้องการ **เปลี่ยนความทึบของการเติมสี** ใน PDF ที่มีอยู่แล้ว คู่มือนี้จะให้วิธีแก้ที่สมบูรณ์และสามารถรันได้ คุณจะได้เรียนรู้วิธีปรับความทึบของการเติมสี, ใช้โหมดผสม, และ **บันทึกไฟล์ PDF ที่แก้ไข** ด้วยไลบรารี Aspose.PDF สำหรับ .NET

การเปลี่ยนความทึบของการเติมสีเป็นความต้องการทั่วไปเมื่อคุณต้องการสร้างลายน้ำ, วางกราฟิกทับ, หรือเพิ่มเงาแบบอ่อน ขั้นตอนต่อไปนี้ครอบคลุมทุกอย่างตั้งแต่การตั้งค่าโปรเจกต์จนถึงการตรวจสอบ PDF ที่ได้

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* .NET 6.0 SDK หรือใหม่กว่า  
* Visual Studio 2022 (หรือ IDE สำหรับ C# ใดก็ได้)  
* ไลเซนส์ Aspose.PDF for .NET หรือคีย์ประเมินผลฟรี  
* ไฟล์ PDF ชื่อ `input.pdf` ที่วางไว้ในโฟลเดอร์ที่คุณสามารถอ้างอิงจากโค้ดได้  

ข้อกำหนดเหล่านี้เป็นขั้นต่ำ; โค้ดทำงานบน Windows, macOS, และ Linux เนื่องจาก Aspose.PDF ไม่ขึ้นกับแพลตฟอร์ม

## ขั้นตอนที่ 1: สร้างโปรเจกต์คอนโซล C# ใหม่

เปิดเทอร์มินัลหรือ Visual Studio command prompt แล้วรัน:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

คำสั่ง `dotnet add package` จะดึงเวอร์ชันล่าสุดของ Aspose.PDF ที่รองรับพจนานุกรม graphics‑state ที่จำเป็นสำหรับ **การเปลี่ยนความโปร่งใสของ PDF**  

## ขั้นตอนที่ 2: โหลดเอกสาร PDF

แทนที่ `YOUR_DIRECTORY/` ด้วยพาธแบบ absolute หรือ relative ที่มีไฟล์ `input.pdf`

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

การโหลดเอกสารภายในบล็อก `using` จะรับประกันว่าการจัดการไฟล์ทั้งหมดจะถูกปล่อยอัตโนมัติหลังจากการดำเนินการเสร็จสิ้น  

## ขั้นตอนที่ 3: สร้างอ็อบเจ็กต์ graphics‑state พร้อมความทึบที่ต้องการ

Aspose.PDF มีคลาส `GraphicsState` ซึ่งแมปโดยตรงกับพจนานุกรม PDF **ExtGState** คุณสามารถตั้งค่าความทึบของการเติมสี (`FillOpacity`), ความทึบของการวาดเส้น (`StrokeOpacity`), และโหมดผสม (`BlendMode`) บนอ็อบเจ็กต์นี้ได้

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

* `FillOpacity` ควบคุมความทึบของเส้นทางที่เติมสี – นี่คือ **การเปลี่ยนความทึบของการเติมสี** ที่คุณต้องการ  
* `StrokeOpacity` ควบคุมความทึบของเส้นทางที่วาดเส้น  
* `BlendMode` ให้คุณกำหนดโหมดผสมแบบกำหนดเอง; ค่าเริ่มต้นคือ `Normal` แต่คุณสามารถเปลี่ยนเป็นชื่อมาตรฐานของ PDF เช่น `Multiply` หรือ `Overlay` ได้  

### เคล็ดลับพิเศษ
หากต้องการตั้งค่าความทึบหลายค่า ให้สร้างรายการเพิ่มเติม (`GS1`, `GS2`, …) แล้วอ้างอิงคีย์ที่เหมาะสมใน content stream  

## ขั้นตอนที่ 4: ใช้ graphics state ใน content stream (ไม่บังคับ)

เพื่อดูผลทันที คุณสามารถวาดสี่เหลี่ยมกึ่งโปร่งใสที่ใช้ graphics state ใหม่ คลาส `ContentStream` ช่วยให้คุณสร้างตัวดำเนินการ PDF ระดับต่ำได้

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

หากคุณต้องการแก้ไขอ็อบเจ็กต์ที่มีอยู่แล้ว คุณสามารถแก้ไข content stream เดิมแทนการเพิ่มใหม่ วิธีนี้ค่อนข้างขั้นสูงและอธิบายในส่วน **ตัวอย่าง Aspose PDF** ด้านล่าง  

## ขั้นตอนที่ 5: บันทึก PDF ที่แก้ไขแล้ว

สุดท้าย ให้เขียนเอกสารที่อัปเดตลงไฟล์ใหม่:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

เมธอด `Save` จะเขียนทับไฟล์ที่มีชื่อเดียวกัน หากต้องการแทนที่ไฟล์ต้นฉบับก็สามารถใช้ชื่อไฟล์เดิมได้  

### ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมจะแสดงบรรทัดยืนยัน:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

เปิด `output.pdf` จะเห็นหน้าต้นฉบับพร้อมสี่เหลี่ยมสีน้ำเงินกึ่งโปร่งใส (หากคุณเพิ่ม content stream ทางเลือก) ความทึบของการเติมสีของสี่เหลี่ยมคือ 50 % แสดงว่า **การเปลี่ยนความทึบของการเติมสี** ทำงานสำเร็จ  

## โค้ดเต็ม – ตัวอย่าง **Aspose PDF** อย่างสมบูรณ์

คัดลอกโค้ดต่อไปนี้ไปยังไฟล์ `Program.cs` ของคุณ ปรับพาธ `pdfDir` แล้วรันโดยไม่ต้องแก้ไขเพิ่มเติม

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

การรันโปรแกรมนี้จะสร้างไฟล์ `output.pdf` ที่มีหน้าเดียวกับ `input.pdf` พร้อมการเปลี่ยนความโปร่งใสที่คุณกำหนด  

## คำถามที่พบบ่อยและการจัดการกรณีขอบ

### แตกต่างจากการใช้ `PdfCanvas` อย่างไร?

`PdfCanvas` มีเมธอดวาดระดับสูงแต่ซ่อนพจนานุกรม graphics‑state ระดับต่ำ การแก้ไข `ExtGState` โดยตรง (ตามที่แสดง) ให้คุณควบคุม **การเปลี่ยนความโปร่งใสของ PDF** อย่างละเอียดสำหรับเนื้อหาใด ๆ ไม่ใช่แค่วัตถุที่วาดใหม่เท่านั้น  

### ถ้า PDF มีรายการ `ExtGState` ชื่อ `GS0` อยู่แล้วจะทำอย่างไร?

การกำหนดรายการใหม่ด้วยคีย์เดียวกันจะเขียนทับคำนิยามเดิม หากต้องการเก็บไว้ ให้เลือกคีย์อื่น (เช่น `GS1`) แล้วอ้างอิงคีย์นั้นใน content stream ของคุณ  

### สามารถเปลี่ยนความทึบได้เฉพาะบางอ็อบเจ็กต์บนหน้าได้หรือไม่?

ทำได้ โดยใส่ `q` (save graphics state) ก่อนอ็อบเจ็กต์ที่ต้องการเปลี่ยน, ใช้ `GS0 gs`, วาดอ็อบเจ็กต์, แล้วตามด้วย `Q` (restore graphics state) เพื่อแยกการเปลี่ยนความทึบออกจากคำสั่งวาดอื่น ๆ  

### คลาส `GraphicsState` มีในทุกเวอร์ชันของ Aspose.PDF หรือไม่?

`GraphicsState` มีตั้งแต่เวอร์ชัน 21.12 ของ Aspose.PDF for .NET หากคุณใช้เวอร์ชันเก่า ให้อัปเกรดเป็นแพ็กเกจล่าสุดเพื่อเข้าถึงคุณสมบัติดังกล่าว  

## สรุป

ตอนนี้คุณรู้วิธี **เปลี่ยนความทึบของการเติมสี** ใน PDF ด้วย Aspose.PDF, วิธี **ใช้โหมดผสม**, และวิธี **บันทึกไฟล์ PDF ที่แก้ไข** อย่างปลอดภัย ตัวอย่างนี้แสดงการจัดการระดับต่ำของพจนานุกรม graphics‑state รวมถึงการเพิ่ม content‑stream ทางเลือกเพื่อให้เห็นผล  

ต่อไปลองสำรวจหัวข้อที่เกี่ยวข้องเช่น **การเปลี่ยนความทึบของการวาดเส้น**, **การเพิ่มลายน้ำรูปภาพพร้อมความโปร่งใส**, หรือ **การประมวลผลหลาย PDF เป็นชุด** ทุกหัวข้อนี้ต่อยอดจากพื้นฐาน `GraphicsState` ที่คุณเพิ่งเรียนรู้แล้ว ขอให้สนุกกับการเขียนโค้ด!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [เปลี่ยนความทึบของ PDF ด้วย Aspose.PDF – คู่มือ C# ฉบับสมบูรณ์](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [วิธีการเปลี่ยนความโปร่งใสของ PDF ใน C# ด้วย Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [วิธีการเปลี่ยนตำแหน่งสแตมป์ใน PDF ด้วย Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}