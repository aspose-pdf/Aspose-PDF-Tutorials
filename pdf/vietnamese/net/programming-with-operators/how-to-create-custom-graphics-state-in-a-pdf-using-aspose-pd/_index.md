---
category: general
date: 2026-12-02
description: Tìm hiểu cách tạo trạng thái đồ họa tùy chỉnh trong PDF bằng Aspose.Pdf.
  Hướng dẫn bao gồm việc chỉnh sửa ExtGState, cài đặt độ trong suốt và lưu tài liệu
  đã chỉnh sửa.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: vi
lastmod: 2026-12-02
og_description: Tạo trạng thái đồ họa tùy chỉnh trong PDF bằng Aspose.Pdf. Hướng dẫn
  này cho thấy cách chỉnh sửa từ điển ExtGState, thiết lập độ trong suốt và lưu kết
  quả.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Tạo trạng thái đồ họa tùy chỉnh trong PDF – hướng dẫn chi tiết Aspose.Pdf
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
title: Cách tạo trạng thái đồ họa tùy chỉnh trong PDF bằng Aspose.Pdf
url: /vi/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo trạng thái đồ họa tùy chỉnh trong PDF bằng Aspose.Pdf

Nếu bạn cần **tạo trạng thái đồ họa tùy chỉnh** trong PDF, hướng dẫn này sẽ trình bày quy trình đầy đủ với Aspose.Pdf cho .NET. Bạn sẽ thấy cách chỉnh sửa từ điển tài nguyên của trang, định nghĩa các tham số trong suốt và chế độ hòa trộn, và ghi tệp đã cập nhật trở lại đĩa.

Làm việc với trạng thái đồ họa cho phép bạn kiểm soát độ trong suốt của nét vẽ, độ trong suốt của phần tô và các phép hòa trộn trên cơ sở từng đối tượng. Ví dụ dưới đây sửa đổi trang đầu tiên của một PDF hiện có, thêm một mục ExtGState mới có tên `GS0`, và lưu kết quả dưới dạng `output.pdf`. Không cần công cụ bên ngoài nào ngoài thư viện Aspose.Pdf.

Bạn cũng sẽ học cách:

* Truy cập **dictionary ExtGState** của tài nguyên trang.
* Xây dựng **dictionary trạng thái đồ họa PDF** với các khóa `CA`, `ca`, và `BM`.
* Áp dụng trạng thái tùy chỉnh sau này trong một luồng nội dung (bước tùy chọn được hiển thị để đầy đủ).

Hướng dẫn giả định bạn đã có môi trường phát triển .NET cơ bản và tham chiếu tới gói NuGet Aspose.Pdf.

## Yêu cầu trước

* .NET 6.0 hoặc mới hơn (mã cũng hoạt động với .NET Framework 4.6+).
* Aspose.Pdf cho .NET (cài đặt qua `dotnet add package Aspose.Pdf`).
* Một tệp PDF đầu vào nằm tại `YOUR_DIRECTORY/input.pdf`.

## Bước 1: Tải tài liệu PDF

Hoạt động đầu tiên mở PDF nguồn bên trong một khối `using` để tay cầm tệp được giải phóng tự động.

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

**Tại sao điều này quan trọng:** Việc tải tài liệu tạo ra một biểu diễn trong bộ nhớ cho phép truy cập các trang, tài nguyên và các đối tượng COS cấp thấp cần thiết cho việc chỉnh sửa trạng thái đồ họa.

## Bước 2: Lấy trang đầu tiên và từ điển tài nguyên của nó

Một trang PDF lưu trữ các tài nguyên của nó (phông chữ, hình ảnh, trạng thái đồ họa, v.v.) trong một dictionary được gắn vào đối tượng trang.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Giải thích:** `DictionaryEditor` cung cấp cách truy cập dựa trên chỉ mục thuận tiện tới dictionary COS nền tảng. Thuộc tính `Resources` chứa các mục như `Font`, `XObject`, và `ExtGState`.

## Bước 3: Truy cập (hoặc tạo) mục ExtGState

Khóa `ExtGState` có thể đã tồn tại. Nếu không, Aspose.Pdf sẽ tạo một dictionary trống cho bạn.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Tại sao bước này cần thiết:** **Dictionary ExtGState** là nơi lưu trữ các đối tượng trạng thái đồ họa tùy chỉnh. Mỗi mục sẽ được tham chiếu sau này bằng tên (ví dụ, `GS0`) trong các luồng nội dung.

## Bước 4: Xây dựng một dictionary trạng thái đồ họa mới

Một dictionary trạng thái đồ họa chứa các tham số ảnh hưởng đến việc render. Trong ví dụ này chúng ta thiết lập:

* `CA` – độ trong suốt của nét vẽ (1 = hoàn toàn không trong suốt).
* `ca` – độ trong suốt của phần tô (0.5 = 50 % trong suốt).
* `BM` – chế độ hòa trộn (`Normal`).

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

**Nhận xét:** Các khóa tuân theo đặc tả PDF (§8.4.5). `CA` và `ca` kiểm soát hằng số alpha cho các thao tác vẽ nét và không vẽ nét, tương ứng. `BM` chọn chế độ hòa trộn được sử dụng khi vẽ.

## Bước 5: Chèn trạng thái đồ họa tùy chỉnh dưới một tên duy nhất

Bạn có thể chọn bất kỳ tên nào không trùng với các mục hiện có. Ở đây chúng ta sử dụng `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Kết quả:** Dictionary tài nguyên của trang hiện đã chứa một mục `/GS0` có thể được tham chiếu bằng toán tử `gs` trong bất kỳ luồng nội dung nào.

## Bước tùy chọn 6: Áp dụng trạng thái đồ họa tùy chỉnh vào một thao tác vẽ

Nếu bạn muốn thấy hiệu ứng ngay lập tức, hãy thêm một hình chữ nhật đơn giản sử dụng trạng thái mới.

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

**Giải thích:** `SetExtGraphicsState` chèn toán tử `gs` với tên `GS0`. Hình chữ nhật tiếp theo được tô với độ trong suốt 50 % do giá trị `ca` mà chúng ta đã định nghĩa.

## Bước 7: Lưu PDF đã chỉnh sửa

Cuối cùng, ghi tài liệu đã cập nhật vào một tệp mới.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Khi bạn mở `output.pdf` trong một trình xem PDF, bất kỳ nội dung nào được vẽ bằng `GS0` sẽ hiển thị với độ trong suốt và chế độ hòa trộn đã chỉ định.

### Kết quả mong đợi

* Tệp `output.pdf` chứa các trang gốc cộng thêm, nếu bạn đã chạy bước tùy chọn, một hình chữ nhật màu đỏ được render với độ trong suốt 50 %.
* Dictionary tài nguyên của trang hiện bao gồm một mục tương tự như:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Điều này xác nhận rằng **trạng thái đồ họa tùy chỉnh** đã được thêm thành công.

## Các câu hỏi thường gặp và trường hợp đặc biệt

| Question | Answer |
|----------|--------|
| **Nếu trang không có mục ExtGState thì sao?** | `DictionaryEditor["ExtGState"]` tự động tạo một dictionary trống, vì vậy bạn có thể thêm mục một cách an toàn mà không cần kiểm tra trước. |
| **Tôi có thể tái sử dụng cùng một trạng thái đồ họa trên nhiều trang không?** | Có. Tạo dictionary một lần và thêm tham chiếu vào dictionary `/ExtGState` của mỗi trang, hoặc thêm cùng một mục vào tài nguyên của mỗi trang. |
| **Tôi có cần đóng tài liệu một cách thủ công không?** | Câu lệnh `using` sẽ giải phóng đối tượng `Document`, thực hiện flush tất cả các thay đổi và giải phóng tay cầm tệp. |
| **Các chế độ hòa trộn nào được hỗ trợ?** | PDF 1.4+ định nghĩa các chế độ `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, và `Luminosity`. Sử dụng bất kỳ tên nào trong số này làm giá trị cho khóa `BM`. |
| **Điều này khác như thế nào so với việc sử dụng API cấp cao?** | API cấp cao (ví dụ, `PdfPage.AddImage`) ẩn đi trạng thái đồ họa. Việc chỉnh sửa dictionary COS cho phép bạn kiểm soát chi tiết các tham số render mà API cấp cao không cung cấp. |

## Tóm tắt

Bây giờ bạn đã biết cách **tạo trạng thái đồ họa tùy chỉnh** trong PDF bằng Aspose.Pdf, chỉnh sửa dictionary ExtGState, định nghĩa các tham số độ trong suốt và chế độ hòa trộn, và lưu các thay đổi. Kỹ thuật này cho phép các hiệu ứng render nâng cao như lớp phủ trong suốt, các phép hòa trộn tùy chỉnh, và kiểm soát đồ họa theo từng đối tượng.

## Các bước tiếp theo

* Khám phá các khóa trạng thái đồ họa khác như `LW` (độ rộng nét) hoặc `LC` (đầu nét) để tùy chỉnh nét vẽ hơn nữa. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Kết hợp nhiều trạng thái tùy chỉnh để xây dựng thư viện các hồ sơ render có thể tái sử dụng. *(secondary keyword: PDF graphics state dictionary)*
* Sử dụng toán tử `SetExtGraphicsState` kết hợp với việc render văn bản để tạo hiệu ứng watermark với độ trong suốt được kiểm soát. *(secondary keyword: PDF transparency settings)*
* Xem lại tài liệu Aspose.Pdf về **low‑level COS manipulation** để hiểu sâu hơn về nội bộ PDF. *(secondary keyword: modify PDF resources dictionary)*

Bạn có thể tự do điều chỉnh mã cho tài liệu đa trang, các giá trị độ trong suốt khác nhau, hoặc các chế độ hòa trộn thay thế. Thử nghiệm sẽ khám phá toàn bộ tiềm năng của trạng thái đồ họa tùy chỉnh trong quy trình làm việc PDF của bạn.

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách thêm trạng thái đồ họa pdf và kiểm soát độ trong suốt với Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Thêm trạng thái đồ họa pdf với Aspose.Pdf – hướng dẫn từng bước](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [Cách tạo trạng thái đồ họa trống trong PDF bằng C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}