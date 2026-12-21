---
category: general
date: 2026-12-20
description: วาดสี่เหลี่ยมบน PDF และเพิ่มความโปร่งใสโดยใช้ Aspose.Pdf สำหรับ .NET.
  เรียนรู้ขั้นตอนที่แน่นอน, โค้ดและเคล็ดลับเพื่อแสดงสี่เหลี่ยมสีเหลืองกึ่งโปร่งใส.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: th
lastmod: 2026-12-20
og_description: วาดสี่เหลี่ยมบน PDF ด้วยความโปร่งแสง 50 % โดยใช้ Aspose.Pdf สำหรับ
  .NET. บทเรียนนี้แสดงโค้ดที่แน่นอนและอธิบายว่าทำไมแต่ละการเรียกจึงสำคัญ.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: draw rectangle on pdf and add transparency – step‑by‑step guide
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
url: /th/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วาดสี่เหลี่ยมบน PDF และเพิ่มความโปร่งใส – คู่มือเต็ม

หากคุณต้องการ **วาดสี่เหลี่ยมบน pdf** พร้อมกับ **เพิ่มความโปร่งใสให้กับ pdf** คู่มือนี้จะให้วิธีแก้ที่พร้อมใช้งาน คุณจะได้เรียนรู้วิธีโหลด PDF ที่มีอยู่แล้ว, สร้างอ็อบเจ็กต์ `ExtGState` ที่กำหนดความทึบแสง, และเรนเดอร์สี่เหลี่ยมสีเหลืองที่มีความโปร่งใส 50 % ด้วย Aspose.Pdf for .NET

บทเรียนนี้ครอบคลุมทุกอย่างที่คุณต้องการ: แพคเกจ NuGet ที่จำเป็น, โค้ดแต่ละบรรทัด, ทำไมสถานะกราฟิกจึงสำคัญ, และวิธีหลีกเลี่ยงข้อผิดพลาดทั่วไป เช่น การขาดรายการทรัพยากรหรือค่าความทึบแสงที่ไม่ถูกต้อง เมื่อจบคุณจะมีตัวอย่างที่ทำงานได้เองซึ่งสามารถนำไปใส่ในโปรเจกต์ C# ใดก็ได้

## Prerequisites

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

* .NET 6.0 SDK หรือใหม่กว่า (โค้ดนี้ยังทำงานได้กับ .NET Framework 4.7+)  
* Visual Studio 2022 หรือ IDE ใด ๆ ที่รองรับ C#  
* ใบอนุญาต Aspose.Pdf for .NET (เวอร์ชันทดลองฟรีใช้สำหรับทดสอบได้)  
* ไฟล์ PDF ชื่อ `input.pdf` ที่วางไว้ในโฟลเดอร์ที่คุณสามารถอ้างอิงจากโค้ดได้

ไม่ต้องใช้ไลบรารีของบุคคลที่สามเพิ่มเติม

## Draw rectangle on pdf – load the document

ขั้นตอนแรกคือการเปิด PDF ต้นฉบับ การใช้คำสั่ง `using` จะรับประกันว่าหนังสือจะถูกทำลายอย่างถูกต้อง ป้องกันการล็อกไฟล์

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

*ทำไมจึงสำคัญ*: `Document` แทนไฟล์ PDF ทั้งไฟล์ในหน่วยความจำ การเปิดด้วยบล็อก `using` ทำให้ตัวจัดการไฟล์ถูกปล่อยออกทันทีหลังจากบันทึกการเปลี่ยนแปลงเสร็จ

## Add transparency to pdf – create an ExtGState entry

กราฟิก PDF ใช้พจนานุกรม **ExtGState** เพื่อเก็บพารามิเตอร์ของสถานะกราฟิก เช่น ความทึบแสง Aspose.Pdf เปิดเผยสิ่งนี้ผ่านคลาส `ExtGState` ซึ่งคุณจะเพิ่มเข้าไปในทรัพยากรของหน้า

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

*ทำไมจึงสำคัญ*: คุณสมบัติ `FillOpacity` ควบคุมความโปร่งใสของภายในรูปทรง การตั้งค่าเป็น 0.5 จะทำให้การเติมสีของสี่เหลี่ยมโปร่งใส 50 % ซึ่งเป็นหัวใจของ **add transparency to pdf**

### Practical tip

หากต้องการความทึบแสงเดียวกันบนหลายวัตถุ ให้ใช้รายการ `GS0` เดิมแทนการสร้าง `ExtGState` ใหม่ วิธีนี้จะลดขนาดไฟล์และทำให้พจนานุกรมทรัพยากรเป็นระเบียบ

## Create the rectangle graphic

ตอนนี้เราสามารถวาดรูปทรงได้ เราเชื่อมสี่เหลี่ยมกับสถานะกราฟิกที่กำหนดไว้โดยตั้งค่าคุณสมบัติ `GraphicsState`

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

*ทำไมจึงสำคัญ*: การตั้งค่า `GraphicsState = "GS0"` บอกเรนเดอร์ PDF ให้ใช้ค่าความโปร่งใสที่กำหนดไว้ก่อนหน้า สี่เหลี่ยมจะเป็นสีเหลือง แต่การเติมสีจะเคารพความโปร่งใส 50 %

### Edge case

หากสี่เหลี่ยมปรากฏเป็นสีทึบเต็มที่ ให้ตรวจสอบว่ารายการ `ExtGState` ถูกเพิ่มอย่างถูกต้องใน `page.Resources.ExtGState` บาง PDF มีพจนานุกรมทรัพยากรหลายชุด (เช่น สำหรับ XObjects) ให้แน่ใจว่าคุณแก้ไขพจนานุกรมของหน้าที่ต้องการ

## Save the modified PDF

สุดท้ายให้เขียนเอกสารที่อัปเดตกลับไปยังดิสก์

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

หลังจากรันโปรแกรมแล้ว เปิด `output.pdf` คุณจะเห็นสี่เหลี่ยมสีเหลืองที่ภายในเป็นกึ่งโปร่งใส ทำให้เนื้อหาที่อยู่ด้านล่างสามารถมองเห็นได้

## Complete, runnable example

รวมทุกอย่างเข้าด้วยกัน นี่คือตัวอย่างไฟล์เดียวที่คุณสามารถคอมไพล์และรันได้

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

**ผลลัพธ์ที่คาดหวัง**

การรันโปรแกรมจะสร้าง `output.pdf` เปิดไฟล์นี้ในโปรแกรมอ่าน PDF ใดก็ได้ คุณจะเห็นสี่เหลี่ยมสีเหลืองที่ภายในโปร่งใส 50 % ทำให้ข้อความหรือรูปภาพใด ๆ ที่อยู่ด้านล่างปรากฏขึ้น

## Conclusion

ตอนนี้คุณรู้วิธี **วาดสี่เหลี่ยมบน pdf** และ **เพิ่มความโปร่งใสให้กับ pdf** ด้วย Aspose.Pdf for .NET ขั้นตอนสำคัญคือ:

1. โหลดเอกสาร  
2. เพิ่ม `ExtGState` พร้อมความทึบแสงที่ต้องการ  
3. สร้างรูปทรง `Rectangle` กำหนดสถานะกราฟิกและเพิ่มลงในหน้า  
4. บันทึกเอกสาร

จากนี้คุณสามารถทดลองเปลี่ยนสี, ระดับความโปร่งใส, หรือรูปทรงอื่น ๆ (วงรี, โพลิกอน) คุณอาจสำรวจการผสานหลายสถานะกราฟิกเพื่อสร้างเอฟเฟกต์การเลเยอร์ที่ซับซ้อน ขอให้สนุกกับการเขียนโค้ด!

## What Should You Learn Next?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบต่าง ๆ ในโปรเจกต์ของคุณ

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}