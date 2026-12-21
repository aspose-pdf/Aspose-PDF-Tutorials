---
category: general
date: 2026-12-20
description: Vẽ hình chữ nhật trên PDF và thêm độ trong suốt bằng Aspose.Pdf cho .NET.
  Tìm hiểu các bước chi tiết, mã nguồn và mẹo để tạo ra một hình chữ nhật màu vàng
  bán trong suốt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: vi
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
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
title: Vẽ hình chữ nhật trên PDF và thêm độ trong suốt – hướng dẫn đầy đủ
url: /vi/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# vẽ hình chữ nhật trên pdf và thêm độ trong suốt – hướng dẫn đầy đủ

Nếu bạn cần **draw rectangle on pdf** trong khi **add transparency to pdf**, hướng dẫn này cung cấp một giải pháp sẵn sàng chạy. Bạn sẽ học cách tải một PDF hiện có, tạo một đối tượng `ExtGState` định nghĩa độ mờ, và vẽ một hình chữ nhật màu vàng với độ trong suốt 50 % bằng cách sử dụng Aspose.Pdf cho .NET.

Bài hướng dẫn bao gồm mọi thứ bạn cần: các gói NuGet bắt buộc, từng dòng mã, lý do trạng thái đồ họa quan trọng, và cách tránh các lỗi thường gặp như thiếu mục tài nguyên hoặc giá trị độ trong suốt không hợp lệ. Khi kết thúc, bạn sẽ có một ví dụ tự chứa mà bạn có thể chèn vào bất kỳ dự án C# nào.

## Yêu cầu trước

* .NET 6.0 SDK hoặc phiên bản sau (mã cũng hoạt động với .NET Framework 4.7+).  
* Visual Studio 2022 hoặc bất kỳ IDE nào hỗ trợ C#.  
* Giấy phép Aspose.Pdf cho .NET (phiên bản đánh giá miễn phí hoạt động cho việc thử nghiệm).  
* Một tệp PDF có tên `input.pdf` được đặt trong thư mục bạn có thể tham chiếu từ mã của mình.

Không cần thư viện bên thứ ba nào khác.

## Vẽ hình chữ nhật trên pdf – tải tài liệu

Bước đầu tiên là mở PDF nguồn. Sử dụng câu lệnh `using` đảm bảo tài liệu được giải phóng đúng cách, ngăn ngừa việc khóa tệp.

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

*Tiêu sao điều này quan trọng*: `Document` đại diện cho toàn bộ tệp PDF trong bộ nhớ. Mở nó bằng khối `using` đảm bảo tay cầm tệp được giải phóng ngay khi chúng ta hoàn thành việc lưu các thay đổi.

## Thêm độ trong suốt vào pdf – tạo mục ExtGState

Đồ họa PDF sử dụng một từ điển **ExtGState** để lưu các tham số trạng thái đồ họa như độ trong suốt. Aspose.Pdf cung cấp điều này qua lớp `ExtGState`, mà bạn thêm vào tài nguyên của trang.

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

*Tiêu sao điều này quan trọng*: Thuộc tính `FillOpacity` điều khiển mức độ trong suốt của phần bên trong một hình dạng. Đặt nó thành 0.5 làm cho phần tô của hình chữ nhật trong suốt 50 %, đây là cốt lõi của **add transparency to pdf**.

### Mẹo thực tế

Nếu bạn cần cùng mức độ trong suốt cho nhiều đối tượng, hãy tái sử dụng cùng một mục `GS0` thay vì tạo một `ExtGState` mới. Điều này giảm kích thước tệp và giữ cho từ điển tài nguyên gọn gàng.

## Tạo đồ họa hình chữ nhật

Bây giờ chúng ta có thể vẽ hình dạng. Chúng ta liên kết hình chữ nhật với trạng thái đồ họa mà vừa định nghĩa bằng cách đặt thuộc tính `GraphicsState` của nó.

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

*Tiêu sao điều này quan trọng*: Bằng cách đặt `GraphicsState = "GS0"` chúng ta nói cho trình render PDF sử dụng các giá trị độ trong suốt đã định nghĩa trước. Hình chữ nhật hiển thị màu vàng, nhưng phần tô tuân theo độ trong suốt 50 %.

### Trường hợp đặc biệt

Nếu hình chữ nhật hiển thị hoàn toàn không trong suốt, hãy kiểm tra xem mục `ExtGState` đã được thêm đúng vào `page.Resources.ExtGState` chưa. Một số PDF chứa nhiều từ điển tài nguyên (ví dụ, cho XObjects); hãy chắc chắn bạn chỉnh sửa từ điển thuộc về trang mục tiêu.

## Lưu PDF đã chỉnh sửa

Cuối cùng, ghi tài liệu đã cập nhật trở lại đĩa.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Sau khi chạy chương trình, mở `output.pdf`. Bạn sẽ thấy một hình chữ nhật màu vàng với phần bên trong bán trong suốt, cho phép bất kỳ nội dung nào ở dưới hiển thị.

## Ví dụ hoàn chỉnh, có thể chạy được

Kết hợp mọi thứ lại, đây là một tệp duy nhất bạn có thể biên dịch và chạy.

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

**Kết quả mong đợi**

Chạy chương trình sẽ tạo ra `output.pdf`. Mở nó trong bất kỳ trình xem PDF nào và bạn sẽ thấy một hình chữ nhật màu vàng với phần bên trong trong suốt 50 %, lộ ra bất kỳ văn bản hoặc hình ảnh nào ở dưới.

## Kết luận

Bây giờ bạn đã biết cách **draw rectangle on pdf** và **add transparency to pdf** bằng Aspose.Pdf cho .NET. Các bước chính là:

1. Tải tài liệu.  
2. Thêm một `ExtGState` với độ trong suốt mong muốn.  
3. Tạo một hình dạng `Rectangle`, gán trạng thái đồ họa, và thêm nó vào trang.  
4. Lưu tài liệu.

Từ đây bạn có thể thử nghiệm với các màu sắc khác nhau, mức độ trong suốt, hoặc các hình dạng khác (ellipse, polygon). Bạn cũng có thể khám phá việc kết hợp nhiều trạng thái đồ họa để tạo hiệu ứng lớp phức tạp. Chúc lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Vẽ hình chữ nhật trên PDF bằng Aspose.Pdf API trong C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Tạo tài liệu PDF trong C# – Thêm trang vào PDF & Vẽ hình chữ nhật](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Vẽ đường chéo trong PDF bằng Aspose.PDF cho .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}