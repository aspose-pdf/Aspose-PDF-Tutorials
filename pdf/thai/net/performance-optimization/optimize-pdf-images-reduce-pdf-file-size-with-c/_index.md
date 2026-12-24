---
category: general
date: 2026-02-12
description: ปรับแต่งภาพใน PDF เพื่อลดขนาดไฟล์ PDF อย่างรวดเร็ว เรียนรู้วิธีบันทึก
  PDF ที่ปรับแต่งแล้วและบีบอัดภาพใน PDF ด้วย Aspose.Pdf ใน C#
draft: false
keywords:
- optimize pdf images
- reduce pdf file size
- save optimized pdf
- how to reduce pdf size
- how to compress pdf images
language: th
og_description: เพิ่มประสิทธิภาพภาพ PDF เพื่อลดขนาดไฟล์ คู่มือนี้แสดงวิธีบันทึก PDF
  ที่ปรับให้เหมาะสมและบีบอัดภาพ PDF อย่างมีประสิทธิภาพ
og_title: เพิ่มประสิทธิภาพภาพ PDF – ลดขนาดไฟล์ PDF ด้วย C#
tags:
- pdf
- csharp
- aspose
- image-compression
title: เพิ่มประสิทธิภาพรูปภาพ PDF – ลดขนาดไฟล์ PDF ด้วย C#
url: /th/net/performance-optimization/optimize-pdf-images-reduce-pdf-file-size-with-c/
---

# ปรับแต่งภาพใน PDF – ลดขนาดไฟล์ PDF ด้วย C#  

เคยต้อง **ปรับแต่งภาพใน PDF** แต่ไฟล์ของคุณยังหนักอยู่หรือไม่? การปรับแต่งภาพใน PDF สามารถลดขนาดไฟล์หลายเมกะไบต์ได้โดยยังคงคุณภาพภาพที่คุณต้องการไว้ ในบทเรียนนี้คุณจะได้พบวิธีง่าย ๆ เพื่อ **ลดขนาดไฟล์ PDF**, **บันทึก PDF ที่ปรับแต่งแล้ว**, และตอบคำถาม “**วิธีบีบอัดภาพใน PDF**” ที่หลายคนถามบ่อย

เราจะเดินผ่านตัวอย่างที่ทำงานได้เต็มรูปแบบโดยใช้ไลบรารี Aspose.Pdf. หลังจากทำตามขั้นตอนแล้ว คุณจะสามารถนำโค้ดไปใส่ในโปรเจกต์ .NET ใดก็ได้ รันและเห็น PDF ที่เล็กลงอย่างชัดเจน—โดยไม่ต้องใช้เครื่องมือภายนอก  

## สิ่งที่คุณจะได้เรียน  

* วิธีโหลด PDF ที่มีอยู่ด้วย Aspose.Pdf  
* ตัวเลือกการปรับแต่งที่ให้การบีบอัด JPEG แบบ lossless  
* ขั้นตอนที่แน่นอนเพื่อ **บันทึก PDF ที่ปรับแต่งแล้ว** ไปยังตำแหน่งใหม่  
* เคล็ดลับในการตรวจสอบว่าคุณภาพภาพยังคงอยู่หลังการบีบอัด  

### ข้อกำหนดเบื้องต้น  

* .NET 6.0 หรือใหม่กว่า (API นี้ทำงานกับ .NET Framework 4.6+ ด้วย)  
* ไลเซนส์ Aspose.Pdf for .NET ที่ถูกต้องหรือคีย์ทดลองฟรี  
* PDF อินพุตที่มีภาพ raster (เทคนิคนี้เหมาะกับเอกสารสแกนหรือรายงานที่มีภาพจำนวนมาก)  

หากคุณยังไม่มีสิ่งเหล่านี้ ให้ดาวน์โหลดแพ็กเกจ NuGet ตอนนี้:

```bash
dotnet add package Aspose.Pdf
```

> **Pro tip:** รุ่นทดลองฟรีจะใส่ลายน้ำเล็ก ๆ; เวอร์ชันที่มีไลเซนส์จะลบลายน้ำออกทั้งหมด

---

## ปรับแต่งภาพใน PDF ด้วย Aspose.Pdf  

ด้านล่างเป็นโปรแกรมเต็มที่คุณสามารถคัดลอก‑วางลงในแอปคอนโซล มันทำทุกอย่างตั้งแต่โหลดไฟล์ต้นฉบับจนถึงเขียนไฟล์ที่บีบอัดแล้ว

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Optimization;

class Program
{
    static void Main()
    {
        // 👉 Step 1: Load the PDF document you want to optimize
        // Replace YOUR_DIRECTORY with the actual folder path on your machine.
        using (var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf"))
        {
            // 👉 Step 2: Create optimization options and choose lossless JPEG compression for images
            var optimizationOptions = new PdfOptimizationOptions
            {
                // Lossless JPEG keeps visual fidelity while still shrinking the file.
                ImageCompression = ImageCompressionMode.JpegLossless
            };

            // 👉 Step 3: Apply the optimization settings to the document
            pdfDocument.Optimize(optimizationOptions);

            // 👉 Step 4: Save the optimized PDF to a new file
            pdfDocument.Save(@"YOUR_DIRECTORY\optimized.pdf");
        }

        Console.WriteLine("✅ PDF images optimized! Check YOUR_DIRECTORY for optimized.pdf");
    }
}
```

### ทำไมต้องใช้ JPEG lossless?  

* **รักษาคุณภาพ** – แตกต่างจากโหมด lossy ที่บีบอัดแบบรุนแรง, เวอร์ชัน lossless จะคงพิกเซลทุกจุดไว้ ทำให้ใบแจ้งหนี้สแกนของคุณยังคมชัด  
* **ลดขนาด** – แม้ไม่ทิ้งข้อมูล, การเข้ารหัส entropy ของ JPEG มักลดสตรีมภาพได้ 30‑50 % ซึ่งเป็นจุดที่เหมาะเมื่อต้อง **ลดขนาดไฟล์ PDF** โดยไม่ทำให้อ่านยาก  

---

## ลดขนาดไฟล์ PDF โดยการบีบอัดภาพ  

หากคุณอยากลองโหมดบีบอัดอื่น ๆ ที่อาจให้ผลลัพธ์ดีกว่า, Aspose.Pdf รองรับหลายตัวเลือก:

| โหมด | การลดขนาดโดยประมาณ | ผลกระทบต่อภาพ |
|------|------------------------|---------------|
| **JpegLossy** | 50‑70 % | มี artefacts ชัดเจนบนภาพความละเอียดต่ำ |
| **Flate** | 20‑40 % | ไม่สูญเสียคุณภาพ, แต่ลดขนาดได้ไม่ดีบนภาพถ่าย |
| **CCITT** | สูงสุด 80 % (เฉพาะขาว‑ดำ) | ใช้ได้เฉพาะการสแกนโมโนโครม |

คุณสามารถเปลี่ยน `ImageCompressionMode.JpegLossless` เป็นโหมดใดโหมดหนึ่งข้างต้นได้, แต่ต้องจำไว้ว่า **วิธีลดขนาด PDF** เพิ่มเติมมักต้องยอมรับการสูญเสียคุณภาพบางส่วน

```csharp
optimizationOptions.ImageCompression = ImageCompressionMode.JpegLossy; // for aggressive reduction
```

---

## บันทึก PDF ที่ปรับแต่งแล้วลงดิสก์  

เมธอด `PdfDocument.Save` จะเขียนทับหรือสร้างไฟล์ใหม่ หากคุณต้องการเก็บไฟล์ต้นฉบับไว้ไม่เปลี่ยน (เป็นแนวปฏิบัติที่ดีเมื่อ **บันทึก PDF ที่ปรับแต่งแล้ว**), ควรบันทึกไปยังพาธที่ต่างออกไป—as shown in the example.  

> **Note:** คำสั่ง `using` ทำให้เอกสารถูกทำลายอย่างถูกต้อง, ปล่อยไฟล์แฮนด์เดิลทันที. หากลืมทำเช่นนี้ไฟล์ต้นฉบับอาจถูกล็อกและเกิดข้อผิดพลาด “file in use” ที่หายาก

---

## ตรวจสอบผลลัพธ์  

หลังจากรันโปรแกรม, คุณจะได้ไฟล์สองไฟล์:

* `input.pdf` – ไฟล์ต้นฉบับ, อาจมีขนาดหลายเมกะไบต์  
* `optimized.pdf` – เวอร์ชันที่ถูกย่อขนาด  

คุณสามารถตรวจสอบความแตกต่างของขนาดไฟล์ได้อย่างรวดเร็วด้วยคำสั่งหนึ่งบรรทัดใน PowerShell:

```powershell
Get-Item "YOUR_DIRECTORY\*.pdf" | Select-Object Name, Length
```

หากการลดขนาดไม่เป็นไปตามที่คาด, พิจารณา **กรณีพิเศษ** เหล่านี้:

1. **กราฟิกเวกเตอร์** – ไม่ได้รับผลจากการบีบอัดภาพ. ใช้ `Optimize` พร้อม `RemoveUnusedObjects = true` เพื่อลบองค์ประกอบที่ไม่ใช้  
2. **ภาพที่บีบอัดแล้วอยู่แล้ว** – JPEG ที่บีบอัดเต็มที่แล้วจะไม่ลดขนาดมาก. การแปลงเป็น PNG แล้วบีบอัดด้วย JPEG lossless อาจช่วยได้  
3. **สแกนความละเอียดสูง** – ลด DPI ก่อนบีบอัดสามารถให้การประหยัดที่มาก. Aspose ให้คุณตั้งค่า `Resolution` ใน `PdfOptimizationOptions`

```csharp
optimizationOptions.ImageResolution = 150; // downsample to 150 DPI
```

---

## ตัวอย่างทำงานเต็มรูปแบบ (ทุกขั้นตอนในไฟล์เดียว)

สำหรับผู้ที่ชอบมองโค้ดในไฟล์เดียว, นี่คือโปรแกรมทั้งหมดอีกครั้ง, พร้อมคอมเมนต์ที่แสดงการปรับแต่งเพิ่มเติม (คอมเมนต์ถูกปิดไว้):

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Optimization;

class OptimizePdfImagesDemo
{
    static void Main()
    {
        // Path variables – adjust to your environment
        string inputPath  = @"C:\Temp\input.pdf";
        string outputPath = @"C:\Temp\optimized.pdf";

        // Load the PDF
        using (var doc = new Document(inputPath))
        {
            // Set up optimization options
            var opts = new PdfOptimizationOptions
            {
                ImageCompression   = ImageCompressionMode.JpegLossless,
                // Uncomment to try a more aggressive mode:
                // ImageCompression = ImageCompressionMode.JpegLossy,
                // Uncomment to downsample images (helps with huge scans):
                // ImageResolution = 150,
                RemoveUnusedObjects = true   // cleans up hidden streams
            };

            // Apply options
            doc.Optimize(opts);

            // Save the new file
            doc.Save(outputPath);
        }

        Console.WriteLine($"✅ Optimized PDF saved to: {outputPath}");
    }
}
```

รันแอป, เปิด PDF ทั้งสองไฟล์ข้างกัน, คุณจะเห็นเลย์เอาต์หน้าเดียวกัน—แต่ขนาดไฟล์ลดลงอย่างเห็นได้ชัด

---

## 🎉 สรุป  

ตอนนี้คุณรู้วิธี **ปรับแต่งภาพใน PDF** ด้วย Aspose.Pdf, ซึ่งช่วยให้คุณ **ลดขนาดไฟล์ PDF**, **บันทึก PDF ที่ปรับแต่งแล้ว**, และตอบคำถามคลาสสิก “**วิธีบีบอัดภาพใน PDF**”. แนวคิดหลักคือเลือก `ImageCompressionMode` ที่เหมาะ, หากต้องการอาจลดความละเอียดก่อนบีบอัด, แล้วให้ Aspose จัดการส่วนที่เหลือ

พร้อมก้าวต่อไปหรือยัง? ลองผสานวิธีนี้กับ:

* **การดึงข้อความจาก PDF** – เพื่อสร้างคลังข้อมูลที่ค้นหาได้  
* **การประมวลผลเป็นชุด** – วนลูปโฟลเดอร์ PDF เพื่อทำการลดขนาดจำนวนมากอัตโนมัติ  
* **การจัดเก็บบนคลาวด์** – อัปโหลดไฟล์ที่ปรับแต่งแล้วไปยัง Azure Blob หรือ AWS S3 เพื่อลดค่าใช้จ่ายการจัดเก็บ  

ลองใช้งาน, ปรับตัวเลือกตามต้องการ, และดู PDF ของคุณหดลงโดยไม่สูญเสียคุณภาพ. Happy coding!  

![ภาพหน้าจอแสดงขนาดไฟล์ก่อนและหลังเมื่อปรับแต่งภาพใน PDF](/images/optimize-pdf-images-example.png)
