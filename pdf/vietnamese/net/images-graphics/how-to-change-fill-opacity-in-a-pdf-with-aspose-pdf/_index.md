---
category: document-processing
date: 2026-12-28
description: Tìm hiểu cách thay đổi độ trong suốt của phần tô trong PDF bằng Aspose.PDF,
  lưu các tệp PDF đã chỉnh sửa và áp dụng chế độ hòa trộn để tạo độ trong suốt tùy
  chỉnh.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: vi
lastmod: 2026-12-28
og_description: Thay đổi độ trong suốt của phần tô trong PDF, lưu PDF đã chỉnh sửa
  và áp dụng chế độ hòa trộn bằng Aspose.PDF. Tham khảo ví dụ đầy đủ này để kiểm soát
  độ trong suốt của PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Thay đổi độ trong suốt của phần tô trong PDF bằng Aspose.PDF – hướng dẫn
  từng bước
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
title: Cách thay đổi độ trong suốt của phần tô trong PDF bằng Aspose.PDF
url: /vi/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thay đổi fill opacity trong PDF bằng Aspose.PDF

Nếu bạn cần **thay đổi fill opacity** trong một PDF hiện có, hướng dẫn này cung cấp một giải pháp hoàn chỉnh, có thể chạy được. Bạn sẽ học cách điều chỉnh fill opacity, áp dụng blend mode, và **lưu PDF đã chỉnh sửa** bằng thư viện Aspose.PDF cho .NET.

Thay đổi fill opacity là một yêu cầu phổ biến khi bạn muốn tạo watermark, chồng lớp đồ họa, hoặc thêm bóng mờ nhẹ. Các bước dưới đây bao gồm mọi thứ từ thiết lập dự án đến kiểm tra PDF kết quả.

## Yêu cầu trước

* .NET 6.0 SDK hoặc phiên bản mới hơn đã được cài đặt  
* Visual Studio 2022 (hoặc bất kỳ IDE C# nào)  
* Giấy phép Aspose.PDF for .NET hoặc khóa đánh giá miễn phí  
* Tệp PDF có tên `input.pdf` đặt trong thư mục bạn có thể tham chiếu từ mã  

Các yêu cầu này là tối thiểu; mã chạy trên Windows, macOS và Linux vì Aspose.PDF không phụ thuộc vào nền tảng.

## Bước 1: Tạo một dự án console C# mới

Mở terminal hoặc command prompt của Visual Studio và chạy:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Lệnh `dotnet add package` sẽ tải phiên bản Aspose.PDF ổn định mới nhất, hỗ trợ từ điển graphics‑state cần thiết để **thay đổi độ trong suốt PDF**.

## Bước 2: Tải tài liệu PDF

Thay thế `YOUR_DIRECTORY/` bằng đường dẫn tuyệt đối hoặc tương đối chứa `input.pdf`.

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

Việc tải tài liệu trong một khối `using` đảm bảo rằng tất cả các handle tệp được giải phóng tự động sau khi thao tác hoàn tất.

## Bước 3: Tạo đối tượng graphics‑state với độ trong suốt mong muốn

Aspose.PDF cung cấp lớp `GraphicsState`, ánh xạ trực tiếp tới từ điển PDF **ExtGState**. Bạn có thể đặt fill opacity (`FillOpacity`), stroke opacity (`StrokeOpacity`), và blend mode (`BlendMode`) cho đối tượng này.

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

* `FillOpacity` kiểm soát độ trong suốt của các đường đã được tô – đây là **thay đổi fill opacity** mà bạn yêu cầu.  
* `StrokeOpacity` kiểm soát độ trong suốt của các đường viền.  
* `BlendMode` cho phép bạn áp dụng một blend mode tùy chỉnh; `Normal` là mặc định, nhưng bạn có thể thay thế bằng bất kỳ tên chuẩn PDF nào như `Multiply` hoặc `Overlay`.

### Mẹo chuyên nghiệp
Nếu bạn cần nhiều cài đặt độ trong suốt, tạo các mục bổ sung (`GS1`, `GS2`, …) và tham chiếu khóa phù hợp trong content stream.

## Bước 4: Sử dụng graphics state trong một content stream (tùy chọn)

Để thấy hiệu ứng ngay lập tức, bạn có thể vẽ một hình chữ nhật bán trong suốt sử dụng graphics state mới. Lớp `ContentStream` cho phép bạn xây dựng các toán tử PDF cấp thấp.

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

Nếu bạn chỉ cần chỉnh sửa các đối tượng hiện có, bạn có thể sửa content stream gốc thay vì thêm một stream mới. Cách này phức tạp hơn và được trình bày trong phần **Aspose PDF example** bên dưới.

## Bước 5: Lưu PDF đã chỉnh sửa

Cuối cùng, ghi tài liệu đã cập nhật vào một tệp mới:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Phương thức `Save` sẽ ghi đè bất kỳ tệp nào đã tồn tại cùng tên, vì vậy bạn cũng có thể dùng tên tệp gốc nếu muốn thay thế nguồn.

### Kết quả mong đợi

Chạy chương trình sẽ in ra một dòng xác nhận:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Mở `output.pdf` sẽ hiển thị trang gốc cộng với một hình chữ nhật xanh lam bán trong suốt (nếu bạn đã thêm content stream tùy chọn). Độ trong suốt fill của hình chữ nhật là 50 %, chứng minh rằng thao tác **thay đổi fill opacity** đã thành công.

## Toàn bộ mã nguồn – một **ví dụ Aspose PDF** hoàn chỉnh

Sao chép đoạn mã sau vào tệp `Program.cs` của bạn, điều chỉnh đường dẫn `pdfDir`, và chạy mà không cần thay đổi thêm.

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

Chạy chương trình này sẽ tạo ra một `output.pdf` chứa các trang giống như `input.pdf` cộng với các thay đổi độ trong suốt mà bạn đã định nghĩa.

## Các câu hỏi thường gặp và xử lý các trường hợp đặc biệt

### Điều này khác gì so với việc sử dụng `PdfCanvas`?

`PdfCanvas` cung cấp các phương pháp vẽ cấp cao nhưng ẩn đi từ điển graphics‑state cấp thấp. Việc chỉnh sửa `ExtGState` trực tiếp (như đã minh họa) cho phép bạn kiểm soát chi tiết **thay đổi độ trong suốt PDF** cho bất kỳ nội dung hiện có nào, không chỉ các đối tượng mới vẽ.

### Nếu PDF đã chứa một mục `ExtGState` có tên `GS0` thì sao?

Gán một mục mới với cùng khóa sẽ ghi đè định nghĩa trước đó. Nếu bạn muốn giữ nguyên bản gốc, chọn một khóa khác (ví dụ, `GS1`) và tham chiếu khóa đó trong content stream của bạn.

### Tôi có thể thay đổi độ trong suốt chỉ cho một phần các đối tượng trên trang không?

Có. Chèn `q` (lưu graphics state) trước các đối tượng bạn muốn ảnh hưởng, áp dụng `GS0 gs`, vẽ các đối tượng, sau đó `Q` (khôi phục graphics state). Điều này cô lập việc thay đổi độ trong suốt cho các lệnh vẽ đã chọn.

### Lớp `GraphicsState` có sẵn trong mọi phiên bản Aspose.PDF không?

`GraphicsState` đã có trong Aspose.PDF for .NET kể từ phiên bản 21.12. Nếu bạn đang dùng phiên bản cũ hơn, hãy nâng cấp lên gói mới nhất để truy cập các thuộc tính đã nêu.

## Kết luận

Bây giờ bạn đã biết cách **thay đổi fill opacity** trong PDF bằng Aspose.PDF, cách **áp dụng blend mode**, và cách **lưu các tệp PDF đã chỉnh sửa** một cách an toàn. Ví dụ này minh họa cả việc thao tác cấp thấp trên từ điển graphics‑state và việc thêm content‑stream tùy chọn để hiển thị hiệu ứng.

Tiếp theo, khám phá các chủ đề liên quan như **thay đổi stroke opacity**, **thêm watermark hình ảnh với độ trong suốt**, hoặc **xử lý hàng loạt nhiều PDF**. Mỗi chủ đề này đều dựa trên các nguyên tắc `GraphicsState` mà bạn vừa nắm vững. Chúc lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh kèm giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Thay đổi độ trong suốt PDF với Aspose.PDF – Hướng dẫn C# đầy đủ](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Cách thay đổi độ trong suốt PDF trong C# bằng Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Cách thay đổi vị trí Stamp trong PDF bằng Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}