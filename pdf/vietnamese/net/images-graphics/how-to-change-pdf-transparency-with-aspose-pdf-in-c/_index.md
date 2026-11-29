---
category: general
date: 2026-11-28
description: Thay đổi độ trong suốt của PDF bằng Aspose.PDF trong C# và tìm hiểu cách
  lưu các tệp PDF đã chỉnh sửa một cách hiệu quả.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: vi
lastmod: 2026-11-28
og_description: Thay đổi độ trong suốt của PDF bằng Aspose.PDF trong C#. Hãy theo
  dõi hướng dẫn chi tiết này để chỉnh sửa trạng thái đồ họa và lưu các tệp PDF đã
  được chỉnh sửa.
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: Thay đổi độ trong suốt PDF với Aspose.PDF – Hướng dẫn C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  headline: How to change PDF transparency with Aspose.PDF in C#
  type: TechArticle
- description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  name: How to change PDF transparency with Aspose.PDF in C#
  steps:
  - name: Load the PDF document
    text: '```csharp using Aspose.Pdf; using Aspose.Pdf.Operators; using Aspose.Pdf.XObjects;'
  - name: Access the first page’s resources
    text: '```csharp // Get the first page (pages are 1‑based) Page firstPage = pdfDocument.Pages[1];'
  - name: Retrieve or create the ExtGState dictionary
    text: '```csharp // Try to get the existing ExtGState dictionary; create it if
      missing CosPdfDictionary extGStateDict; if (resourcesEditor.ContainsKey("ExtGState"))
      { extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary(); } else
      { extGStateDict = new CosPdfDictionary(pdfDocument); resourcesEdit'
  - name: Build a new graphics state with opacity values
    text: '```csharp // Create an empty dictionary for the new graphics state CosPdfDictionary
      newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);'
  - name: Insert the graphics state into ExtGState
    text: '```csharp // Use a unique key (e.g., GS0) to store the new state extGStateDict.Add("GS0",
      newGraphicsState); ```'
  - name: Apply the graphics state to page content (optional)
    text: If you want to apply the new state to existing page elements, you must modify
      the page’s content stream. Below is a minimal example that draws a semi‑transparent
      rectangle using the newly created graphics state.
  - name: Save the modified PDF
    text: '```csharp // Persist the changes to a new file pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
      ```'
  - name: Next steps
    text: '- Experiment with different opacity values (`ca` and `CA`) to achieve the
      desired visual effect. - Apply the graphics state to multiple pages by iterating
      over `pdfDocument.Pages`. - Combine transparency changes with other graphic
      operations such as image overlay or text watermarking.'
  type: HowTo
tags:
- PDF
- C#
- Aspose.PDF
- graphics state
title: Cách thay đổi độ trong suốt của PDF bằng Aspose.PDF trong C#
url: /vi/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách thay đổi độ trong suốt PDF với Aspose.PDF trong C#

Nếu bạn cần **thay đổi độ trong suốt PDF** trong một tài liệu, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác với Aspose.PDF cho .NET. Bạn cũng sẽ học cách **lưu PDF đã chỉnh sửa** một cách đúng đắn để các thay đổi được duy trì.

Thay đổi độ trong suốt PDF là một yêu cầu phổ biến khi bạn muốn chồng lên các dấu watermark, tạo các chú thích bán trong suốt, hoặc pha trộn hình ảnh với nội dung nền. Bài hướng dẫn này sẽ đi qua toàn bộ quy trình — từ tải PDF nguồn, cập nhật trạng thái đồ họa và cuối cùng lưu tệp đã thay đổi.

## Yêu cầu trước

- .NET 6.0 hoặc mới hơn đã được cài đặt  
- Giấy phép Aspose.PDF cho .NET (hoặc khóa dùng thử miễn phí)  
- Một tệp PDF có tên `input.pdf` nằm trong thư mục bạn có thể tham chiếu (thay thế `YOUR_DIRECTORY` bằng đường dẫn thực tế)  

Không cần thêm bất kỳ gói NuGet nào ngoài `Aspose.Pdf`.

## Thay đổi độ trong suốt PDF – hướng dẫn từng bước

Cốt lõi của việc thay đổi độ trong suốt PDF nằm ở việc chỉnh sửa từ điển *ExtGState* của từ điển tài nguyên trang. Mỗi mục trong từ điển này định nghĩa một trạng thái đồ họa, bao gồm các thiết lập độ mờ và chế độ hòa trộn.

### Bước 1: Tải tài liệu PDF

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**Tại sao bước này quan trọng:**  
Mở tài liệu tạo ra một biểu diễn trong bộ nhớ mà Aspose.PDF có thể thao tác. Tất cả các thay đổi tiếp theo sẽ được áp dụng cho đối tượng này trước khi bạn lưu nó.

### Bước 2: Truy cập tài nguyên của trang đầu tiên

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Giải thích:**  
Từ điển tài nguyên chứa các đối tượng như phông chữ, hình ảnh và các mục *ExtGState*. Việc chỉnh sửa nó cho phép bạn chèn một trạng thái đồ họa mới kiểm soát độ trong suốt.

### Bước 3: Lấy hoặc tạo từ điển ExtGState

```csharp
// Try to get the existing ExtGState dictionary; create it if missing
CosPdfDictionary extGStateDict;
if (resourcesEditor.ContainsKey("ExtGState"))
{
    extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
}
else
{
    extGStateDict = new CosPdfDictionary(pdfDocument);
    resourcesEditor.Add("ExtGState", extGStateDict);
}
```

**Tại sao điều này quan trọng:**  
Nếu PDF đã định nghĩa một từ điển *ExtGState*, bạn phải tái sử dụng nó; nếu không, bạn tạo một từ điển mới. Điều này đảm bảo PDF vẫn hợp lệ.

### Bước 4: Xây dựng trạng thái đồ họa mới với các giá trị độ trong suốt

```csharp
// Create an empty dictionary for the new graphics state
CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);

// Define the desired parameters
var graphicsStateEntries = new[]
{
    // CA – stroke opacity (1 = fully opaque)
    new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
    // ca – fill opacity (0.5 = 50 % transparent)
    new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
    // BM – blend mode (Normal is the default)
    new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
};

foreach (var entry in graphicsStateEntries)
{
    newGraphicsState.Add(entry);
}
```

**Giải thích:**  
- `CA` kiểm soát độ trong suốt của các thao tác nét (đường viền).  
- `ca` kiểm soát độ trong suốt của các thao tác tô (hình dạng đặc).  
- `BM` xác định cách nội dung mới hòa trộn với nội dung hiện có. Đặt nó thành **Normal** giữ nguyên hành vi hợp thành thông thường.

### Bước 5: Chèn trạng thái đồ họa vào ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**Tại sao điều này quan trọng:**  
Khóa (`GS0`) trở thành một tham chiếu bạn có thể sử dụng sau này trong các luồng nội dung để áp dụng các thiết lập độ trong suốt.

### Bước 6: Áp dụng trạng thái đồ họa vào nội dung trang (tùy chọn)

Nếu bạn muốn áp dụng trạng thái mới cho các phần tử hiện có của trang, bạn phải chỉnh sửa luồng nội dung của trang. Dưới đây là một ví dụ tối thiểu vẽ một hình chữ nhật bán trong suốt bằng cách sử dụng trạng thái đồ họa vừa tạo.

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**Lưu ý:**  
Nếu bạn chỉ cần thay đổi độ trong suốt của các đối tượng đã tồn tại (ví dụ: watermark được thêm ở nơi khác), bạn có thể cần tìm và thay thế các tham chiếu trạng thái đồ họa của chúng. Kịch bản này phức tạp hơn và nằm ngoài phạm vi của tutorial cơ bản này.

### Bước 7: Lưu PDF đã chỉnh sửa

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**Tại sao điều này quan trọng:**  
Gọi `Save` ghi tài liệu đã cập nhật lên đĩa. Tệp bây giờ chứa trạng thái đồ họa mới (`GS0`) và bất kỳ nội dung bổ sung nào bạn đã thêm.

## Lưu PDF đã chỉnh sửa – các thực tiễn tốt nhất

- **Ghi đè so với tệp mới:** Ghi đè lên tệp gốc có thể rủi ro; lưu vào vị trí mới (`output.pdf`) sẽ bảo toàn nguồn gốc.  
- **Mẹo hiệu suất:** Nếu bạn đang xử lý nhiều trang, hãy thực hiện các thay đổi theo lô trước khi gọi `Save` để tránh I/O lặp lại.  
- **Kiểm tra giấy phép:** Đảm bảo giấy phép Aspose.PDF của bạn đã được áp dụng (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`) trước khi lưu, nếu không sẽ có watermark dùng thử được thêm.

## Các lỗi thường gặp và cách tránh

| Triệu chứng | Nguyên nhân | Giải pháp |
|------------|-------------|-----------|
| `KeyNotFoundException` khi truy cập `"ExtGState"` | Trang không có từ điển ExtGState. | Sử dụng logic tạo từ **Bước 3** để thêm nếu thiếu. |
| Độ trong suốt không hiển thị trong trình xem PDF | Trình xem lưu bộ nhớ đệm nội dung cũ hoặc trạng thái đồ họa không được áp dụng cho bất kỳ đối tượng nào. | Đảm bảo bạn tham chiếu trạng thái mới (`GS0`) trong luồng nội dung, như trong **Bước 6**. |
| Tệp đầu ra bị hỏng | Phiên bản PDF không khớp hoặc thiếu các đối tượng cần thiết. | Luôn để Aspose.PDF xử lý các tham chiếu đối tượng; tránh thao tác thủ công các đối tượng COS cấp thấp ngoài các bước đã trình bày. |

## Ví dụ đầy đủ hoạt động

Dưới đây là một chương trình console hoàn chỉnh, sẵn sàng chạy, tích hợp tất cả các bước:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Optional: apply your license here
        // var license = new License();
        // license.SetLicense("Aspose.Pdf.lic");

        // 1. Load the PDF
        var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");

        // 2. Get first page and its resources
        Page firstPage = pdfDocument.Pages[1];
        var resourcesEditor = new DictionaryEditor(firstPage.Resources);

        // 3. Retrieve or create ExtGState dictionary
        CosPdfDictionary extGStateDict;
        if (resourcesEditor.ContainsKey("ExtGState"))
            extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
        else
        {
            extGStateDict = new CosPdfDictionary(pdfDocument);
            resourcesEditor.Add("ExtGState", extGStateDict);
        }

        // 4. Create new graphics state (50 % fill opacity)
        CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
        var entries = new[]
        {
            new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
            new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
            new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
        };
        foreach (var e in entries) newGraphicsState.Add(e);

        // 5. Add graphics state to ExtGState dictionary
        extGStateDict.Add("GS0", newGraphicsState);

        // 6. (Optional) Apply the state to draw a semi‑transparent rectangle
        var content = firstPage.Contents[1];
        content.Operators.Insert(0, new SetGraphicsState("GS0"));
        content.Operators.Add(new Rectangle(100, 500, 200, 600));
        content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
        content.Operators.Add(new FillPath());

        // 7. Save the modified PDF
        pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");

        Console.WriteLine("PDF transparency changed and saved as output.pdf");
    }
}
```

**Kết quả mong đợi:**  
Chạy chương trình sẽ tạo `output.pdf` trong cùng thư mục. Mở tệp trong bất kỳ trình xem PDF nào sẽ hiển thị một hình chữ nhật màu đỏ bán trong suốt (độ trong suốt tô 50 %) trên trang đầu tiên. Nội dung nền của trang vẫn hiển thị đầy đủ vì độ trong suốt tô đã được giảm.

## Kết luận

Bạn giờ đã biết cách **thay đổi độ trong suốt PDF** bằng Aspose.PDF cho .NET và cách **lưu PDF đã chỉnh sửa** một cách chính xác. Bài hướng dẫn đã bao gồm việc tải tài liệu, chỉnh sửa từ điển *ExtGState*, tạo một trạng thái đồ họa tùy chỉnh, tùy chọn áp dụng nó vào nội dung trang, và lưu các thay đổi.

### Các bước tiếp theo

- Thử nghiệm các giá trị độ trong suốt khác nhau (`ca` và `CA`) để đạt được hiệu ứng hình ảnh mong muốn.  
- Áp dụng trạng thái đồ họa cho nhiều trang bằng cách lặp qua `pdfDocument.Pages`.  
- Kết hợp việc thay đổi độ trong suốt với các thao tác đồ họa khác như chồng ảnh hoặc đánh dấu bản quyền bằng văn bản.  

Bằng cách thành thạo các kỹ thuật này, bạn có thể xây dựng các pipeline xử lý PDF tinh vi, quản lý độ trong suốt, pha trộn và kiểu dáng hình ảnh một cách lập trình. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Lưu PDF đã chỉnh sửa với Aspose.PDF – Hướng dẫn C# đầy đủ](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Thêm độ trong suốt vào PDF với Aspose.PDF – Hướng dẫn C# đầy đủ](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Thay đổi độ mờ PDF với Aspose.PDF – Hướng dẫn C# đầy đủ](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}