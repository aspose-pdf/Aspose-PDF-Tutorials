---
category: pdf-manipulation
date: 2027-01-01
description: เพิ่มรายการ extgstate ใน PDF ด้วย Aspose.Pdf สำหรับ .NET – คู่มือแบบขั้นตอนต่อขั้นตอนในการแก้ไขสถานะกราฟิกของ
  PDF และควบคุมความโปร่งใสใน C#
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
language: th
lastmod: 2027-01-01
og_description: เพิ่มรายการ extgstate ใน PDF อย่างรวดเร็วด้วย Aspose.Pdf สำหรับ .NET.
  เรียนรู้วิธีแก้ไขทรัพยากร PDF, ตั้งค่าความโปร่งใส, และควบคุมสถานะกราฟิกใน C#
og_image_alt: Illustration of adding an ExtGState entry to a PDF using Aspose.Pdf
  in C#
og_title: เพิ่มรายการ extgstate ใน PDF ด้วย Aspose.Pdf – การสอน C#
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
title: เพิ่มรายการ extgstate ใน PDF ด้วย Aspose.Pdf ใน C#
url: /th/net/images-graphics/add-extgstate-entry-pdf-using-aspose-pdf-in-c/
---

# เพิ่มรายการ extgstate ใน PDF ด้วย Aspose.Pdf ใน C#

**Add extgstate entry pdf** เป็นความต้องการทั่วไปเมื่อคุณต้องการควบคุมความโปร่งใส, โหมดการผสมสี, หรือพารามิเตอร์สถานะกราฟิกอื่น ๆ ในไฟล์ PDF บทเรียนนี้จะแสดงวิธีโหลด PDF, แก้ไขทรัพยากรของหน้า, สร้างพจนานุกรมสถานะกราฟิกใหม่, แทรกลงในพจนานุกรม ExtGState, และบันทึกเอกสารที่แก้ไขแล้ว—ทั้งหมดด้วย Aspose.Pdf สำหรับ .NET

คุณจะได้เห็นตัวอย่างที่ทำงานได้เต็มรูปแบบและสามารถรันได้กับ .NET 6.0 หรือใหม่กว่า, ดังนั้นคุณสามารถนำเทคนิคนี้ไปใช้ในแอปคอนโซล, Web API, หรือบริการพื้นหลังโดยไม่ต้องใช้เครื่องมือเพิ่มเติมใด ๆ

## สิ่งที่คุณต้องมี

- .NET 6.0 หรือใหม่กว่า (โค้ดนี้ยังทำงานบน .NET Framework 4.6+)
- แพคเกจ NuGet **Aspose.Pdf for .NET** (`Aspose.Pdf`)
- ไฟล์ PDF ที่คุณต้องการแก้ไข (ชื่อ `input.pdf` ในตัวอย่าง)
- IDE เช่น Visual Studio หรือ VS Code

## ขั้นตอนที่ 1: โหลด PDF ต้นฉบับ (add extgstate entry pdf – load)

ขั้นตอนแรกคือการเปิดไฟล์ PDF ที่มีอยู่แล้ว คลาส `Document` ของ Aspose.Pdf แทน PDF ทั้งไฟล์และให้คุณเข้าถึงหน้า, ทรัพยากร, และอ็อบเจ็กต์ PDF ระดับต่ำโดยตรง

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

> **เคล็ดลับ:** การใส่ `Document` ไว้ในคำสั่ง `using` จะปล่อยตัวจัดการไฟล์โดยอัตโนมัติ แม้จะเกิดข้อยกเว้นก็ตาม

## ขั้นตอนที่ 2: เข้าถึงตัวแก้ไขทรัพยากรของหน้าที่ 1 (modify PDF resources)

แต่ละหน้าของ PDF มีพจนานุกรม *Resources* ที่เก็บฟอนต์, รูปภาพ, และอ็อบเจ็กต์สถานะกราฟิก เพื่อแก้ไขพจนานุกรมนั้นคุณต้องใช้ `DictionaryEditor`

```csharp
    // Get the first page (pages are 1‑based)
    var firstPage = pdfDocument.Pages[1];

    // Create an editor for the page’s Resources dictionary
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

`DictionaryEditor` ช่วยให้คุณอ่าน, เพิ่ม, หรือแทนที่รายการได้โดยไม่ต้องจัดการกับอ็อบเจ็กต์ COS ระดับต่ำโดยตรง

## ขั้นตอนที่ 3: ดึง (หรือสร้าง) พจนานุกรม ExtGState (ExtGState dictionary)

พจนานุกรม **ExtGState** เก็บอ็อบเจ็กต์สถานะกราฟิกที่มีชื่อ เช่น การตั้งค่าความโปร่งใส หากพจนานุกรมนี้ไม่มีอยู่ Aspose.Pdf จะสร้างพจนานุกรมเปล่าให้โดยอัตโนมัติ

```csharp
    // Obtain the ExtGState dictionary; create it if missing
    var extGStateDict = resourcesEditor["ExtGState"] as CosPdfDictionary
                        ?? new CosPdfDictionary(pdfDocument);
```

ตอนนี้ `extGStateDict` พร้อมรับรายการใหม่แล้ว

## ขั้นตอนที่ 4: สร้างพจนานุกรมสถานะกราฟิกใหม่ (C# PDF graphics state)

พจนานุกรมสถานะกราฟิกจะมีคีย์เช่น `CA` (ความทึบของเส้น), `ca` (ความทึบของการเติม), และ `BM` (โหมดการผสม) คุณสามารถตั้งค่าการผสมใด ๆ ที่สเปค PDF รองรับ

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

> **ทำไมคีย์เหล่านี้ถึงสำคัญ:**  
> • `CA` และ `ca` ควบคุมความโปร่งใสของเส้นและการเติมตามลำดับ  
> • `BM` กำหนดโหมดการผสม; ค่าเริ่มต้นคือ `Normal` แต่คุณสามารถใช้ `Multiply`, `Screen` ฯลฯ เพื่อสร้างเอฟเฟกต์ที่สร้างสรรค์ได้

## ขั้นตอนที่ 5: แทรกสถานะกราฟิกใหม่ลงใน ExtGState (PDF transparency settings)

กำหนดชื่อที่ไม่ซ้ำให้กับสถานะใหม่ (เช่น `GS0`) การเพิ่มลงในพจนานุกรม ExtGState ทำให้สามารถอ้างอิงจากสตรีมเนื้อหาใด ๆ บนหน้าได้

```csharp
    // Add the new graphics state under a custom name
    extGStateDict.Add("GS0", newGraphicsState);

    // Store the updated ExtGState dictionary back into the page resources
    resourcesEditor["ExtGState"] = extGStateDict;
```

สตรีมเนื้อหาใดก็สามารถอ้างอิง `/GS0` ด้วยโอเปอเรเตอร์ `gs` เพื่อใช้ความโปร่งใสและโหมดการผสมที่กำหนดไว้ได้ทันที

## ขั้นตอนที่ 6: บันทึก PDF ที่แก้ไขแล้ว (add extgstate entry pdf – save)

สุดท้ายให้เขียนการเปลี่ยนแปลงลงไฟล์ใหม่ คุณสามารถเขียนทับไฟล์เดิมหรือเก็บทั้งสองเวอร์ชันเพื่อเปรียบเทียบได้

```csharp
    // Save the updated PDF
    pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
}
```

### ผลลัพธ์ที่คาดหวัง

เมื่อคุณเปิด `output.pdf` ด้วยโปรแกรมดู PDF ใด ๆ การดำเนินการวาดที่ใช้สถานะกราฟิก `/GS0` จะแสดงความทึบของการเติมที่ 50 % ขณะที่ความทึบของเส้นยังคง 100 % หากคุณเพิ่มสี่เหลี่ยมด้วยโอเปอเรเตอร์ `gs` ในสตรีมเนื้อหา คุณจะเห็นเอฟเฟกต์ความโปร่งใสทันที

## ตัวอย่างทำงานเต็มรูปแบบ

คัดลอกและวางโค้ดด้านล่างลงในโปรเจกต์คอนโซลเพื่อดูกระบวนการทั้งหมด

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

เรียกโปรแกรมแล้วเปิด `output.pdf` เพื่อตรวจสอบว่ามีการเพิ่มสถานะกราฟิกแล้วหรือไม่

## ความแตกต่างทั่วไปและกรณีขอบ

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Multiple pages** | Loop through `pdfDocument.Pages` and repeat steps 2‑5 for each page that needs the new state. |
| **Different opacity values** | Change the numbers passed to `CosPdfNumber` (e.g., `0.2` for 20 % opacity). |
| **Custom blend mode** | Replace `"Normal"` with `"Multiply"`, `"Screen"`, or any PDF‑specified blend mode. |
| **Name conflict** | Check `extGStateDict.ContainsKey("GS0")` before adding, or use a different key such as `"GS1"`. |
| **Saving to a stream** | Call `pdfDocument.Save(outputStream)` instead of a file path when working in a web API. |

## พิจารณาด้านประสิทธิภาพ

- **Memory usage:** Loading a large PDF fully into memory can be expensive. If you only need to modify a single page, consider using `PdfProcessor` (available in newer Aspose.Pdf versions) which works in a streaming fashion.
- **Thread safety:** `Document` instances are not thread‑safe. Create a separate `Document` per thread if you process many PDFs in parallel.

## ขั้นตอนต่อไป

ตอนนี้คุณรู้แล้วว่า **how to add extgstate entry pdf** คุณสามารถ:

- ใช้สถานะกราฟิกใหม่กับสตรีมเนื้อหาเดิม (`gs /GS0` operator).  
- ผสานหลายสถานะกราฟิกเพื่อสร้างเอฟเฟกต์เช่นเงาตกหรือซอฟต์มาสก์.  
- สำรวจคุณลักษณะอื่นของ Aspose.Pdf for .NET เช่น การบีบอัดภาพ, การจัดการฟิลด์ฟอร์ม, และการแปลงเป็น PDF/A.

สำหรับการศึกษาเพิ่มเติม ดูเอกสารอย่างเป็นทางการของ Aspose.Pdf ที่เกี่ยวกับ [graphics state objects](https://docs.aspose.com/pdf/net/graphics-state/) และส่วนที่ 8.4.4 ของสเปค PDF เพื่อดูรายการคีย์ที่รองรับทั้งหมด

---

*Happy coding! If you encounter any issues, feel free to leave a comment or explore the Aspose community forums for additional tips.*

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณ

- [Add custom ExtGState PDF with Aspose.PDF – step‑by‑step guide](/pdf/english/net/images-graphics/add-custom-extgstate-pdf-with-aspose-pdf-step-by-step-guide/)
- [Add graphics state to PDF using Aspose.PDF for .NET (C#)](/pdf/english/net/programming-with-operators/how-to-add-graphics-state-pdf-using-aspose-pdf-in-c/)
- [Add Transparency to PDF with Aspose PDF in C# – Step‑by‑Step Guide](/pdf/english/net/images-graphics/add-transparency-to-pdf-with-aspose-pdf-in-c-step-by-step-gu/)