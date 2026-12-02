---
category: general
date: 2026-12-02
description: Tạo client OpenAI bằng C# và tóm tắt PDF bằng AI sử dụng Aspose.Pdf.AI.
  Học cách tạo bản tóm tắt PDF và chuyển PDF thành bản tóm tắt trong vài phút.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: vi
lastmod: 2026-12-02
og_description: Tạo client OpenAI trong C# và tóm tắt PDF bằng AI. Hướng dẫn này cho
  thấy cách tạo tóm tắt PDF và chuyển PDF thành tóm tắt bằng Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Tạo client OpenAI và tóm tắt PDF bằng AI – hướng dẫn C# đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Create OpenAI client in C# and summarize PDF with AI using Aspose.Pdf.AI.
    Learn to generate PDF summary and convert PDF to summary in minutes.
  headline: How to create OpenAI client and summarize PDF with AI
  type: TechArticle
tags:
- OpenAI
- PDF
- C#
- Aspose.Pdf.AI
title: Cách tạo client OpenAI và tóm tắt PDF bằng AI
url: /vi/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo client OpenAI và tóm tắt PDF bằng AI

Nếu bạn cần **tạo client OpenAI** trong một dự án .NET, hướng dẫn này sẽ chỉ cho bạn cách thực hiện và sau đó sử dụng client để **tóm tắt PDF bằng AI**. Bạn sẽ có được một tài liệu tóm tắt ngắn gọn và một phiên bản văn bản thuần mà bạn có thể nhúng ở bất kỳ đâu.

Bài hướng dẫn bao gồm mọi bước cần thiết, từ việc cài đặt gói Aspose.Pdf.AI đến lưu PDF tóm tắt đã tạo. Không cần tham chiếu bên ngoài; các mẫu mã hoàn chỉnh và sẵn sàng chạy.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 hoặc phiên bản mới hơn đã được cài đặt  
* Giấy phép Aspose.Pdf.AI (hoặc bản dùng thử miễn phí)  
* Khóa API OpenAI có quyền truy cập vào endpoint chat/completion  
* Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ C#)  

Các mục này là những phụ thuộc duy nhất cho giải pháp được trình bày dưới đây.

## Bước 1: Cài đặt gói NuGet Aspose.Pdf.AI

Mở terminal trong thư mục giải pháp của bạn và chạy:

```bash
dotnet add package Aspose.Pdf.AI
```

Gói này chứa `OpenAIClient`, các factory copilot và các lớp xử lý PDF mà bạn sẽ sử dụng sau.

## Bước 2: Tạo client OpenAI

Đoạn mã đầu tiên thực hiện tạo client để giao tiếp với dịch vụ OpenAI. Thay thế `YOUR_API_KEY` bằng khóa bạn đã lấy từ cổng OpenAI.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Tại sao điều này quan trọng*: Đối tượng `OpenAIClient` duy trì kết nối HTTP, tiêu đề xác thực và logic thử lại. Khởi tạo một lần và tái sử dụng nó trong các lời gọi giúp giảm độ trễ và tránh việc trao đổi token lặp lại.

## Bước 3: Cấu hình tùy chọn copilot tóm tắt

Bạn phải chỉ định cho copilot PDF nào sẽ đọc và mức độ xác định mong muốn cho đầu ra. Tham số temperature kiểm soát tính ngẫu nhiên; giá trị `0.5` cân bằng giữa sáng tạo và khả năng tái tạo.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Tại sao điều này quan trọng*: Phương thức `WithDocument` tải lên PDF nguồn lên engine AI, cho phép mô hình trích xuất ngữ cảnh. Điều chỉnh temperature ảnh hưởng đến cách diễn đạt của bản tóm tắt được tạo.

## Bước 4: Xây dựng copilot tóm tắt

Đối tượng copilot điều phối tương tác giữa client OpenAI và engine tóm tắt.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Tại sao điều này quan trọng*: Mẫu factory bao bọc các bước khởi tạo phức tạp, đảm bảo copilot được kết nối đúng với cả client và nguồn PDF.

## Bước 5: Tạo tóm tắt dạng văn bản thuần (cách tóm tắt PDF)

Lời gọi bất đồng bộ trả về một chuỗi chứa nội dung rút gọn của PDF nguồn.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Kết quả mong đợi** – một đoạn (hoặc một vài đoạn) nắm bắt các ý chính của `SampleDocument.pdf`. Độ dài phụ thuộc vào tài liệu gốc và thiết lập temperature.

## Bước 6: Lấy tài liệu PDF chứa tóm tắt (tạo PDF tóm tắt)

Nếu bạn muốn một biểu diễn trực quan, yêu cầu phiên bản PDF của tóm tắt. Phương thức này trả về một đối tượng `Aspose.Pdf.Document`.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Bạn có thể kiểm tra `summaryDoc` trong bộ nhớ, thêm các trang bổ sung, hoặc hợp nhất nó với các PDF khác trước khi lưu.

## Bước 7: Lưu PDF tóm tắt vào đĩa (chuyển PDF thành tóm tắt)

Cuối cùng, ghi PDF tóm tắt vào vị trí bạn chọn.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

Phương thức `SaveSummaryAsync` tự động xử lý việc tạo tệp, nén và chèn metadata.

## Ví dụ đầy đủ, có thể chạy

Dưới đây là một ứng dụng console tự chứa thực hiện tất cả các bước đã mô tả ở trên. Sao chép mã vào một dự án console .NET mới và chạy sau khi thay thế các giá trị placeholder.

```csharp
using System;
using System.Threading.Tasks;
using Aspose.Pdf;
using Aspose.Pdf.AI;

class Program
{
    // Replace with your actual OpenAI API key
    private const string ApiKey = "YOUR_API_KEY";

    // Adjust paths to match your environment
    private const string SourcePdfPath = "YOUR_DIRECTORY/SampleDocument.pdf";
    private const string OutputPdfPath = "YOUR_DIRECTORY/Summary_out.pdf";

    static async Task Main()
    {
        // Step 1: Create OpenAI client
        using var openAiClient = OpenAIClient
            .CreateWithApiKey(ApiKey)
            .Build();

        // Step 2: Set up summary copilot options
        var summaryOptions = OpenAISummaryCopilotOptions
            .Create()
            .WithTemperature(0.5)
            .WithDocument(SourcePdfPath);

        // Step 3: Build the summary copilot
        ISummaryCopilot summaryCopilot =
            AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);

        // Step 4: Generate plain‑text summary
        string summaryText = await summaryCopilot.GetSummaryAsync();
        Console.WriteLine("=== Text Summary ===");
        Console.WriteLine(summaryText);
        Console.WriteLine();

        // Step 5: Get PDF version of the summary
        Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();

        // Step 6: Save the PDF summary to a file
        await summaryCopilot.SaveSummaryAsync(OutputPdfPath);
        Console.WriteLine($"=== PDF Summary saved to {OutputPdfPath} ===");
    }
}
```

### Những gì mã thực hiện

| Bước | Hành động | Lý do |
|------|-----------|-------|
| 1 | Khởi tạo `OpenAIClient` với khóa API của bạn | Cung cấp quyền truy cập đã xác thực tới các dịch vụ OpenAI |
| 2 | Cấu hình temperature và PDF nguồn | Kiểm soát độ biến đổi của đầu ra và cho engine biết file nào sẽ đọc |
| 3 | Tạo `ISummaryCopilot` thông qua factory | Đảm bảo việc kết nối đúng giữa client và các tùy chọn |
| 4 | Gọi `GetSummaryAsync` | Lấy một bản tóm tắt văn bản ngắn gọn |
| 5 | Gọi `GetSummaryDocumentAsync` | Tạo một PDF chứa cùng bản tóm tắt |
| 6 | Gọi `SaveSummaryAsync` | Lưu PDF vào đĩa để sử dụng tiếp theo |

## Các biến thể thường gặp và trường hợp đặc biệt

* **Giá trị temperature khác nhau** – Giá trị thấp (`0.0 – 0.3`) tạo ra các bản tóm tắt có tính xác định cao hơn; giá trị cao (`0.7 – 1.0`) mang lại cách diễn đạt sáng tạo. Chọn dựa trên tông giọng bạn cần.  
* **PDF lớn** – Đối với tài liệu lớn hơn 10 MB, hãy cân nhắc chia chúng thành các phần và tóm tắt từng phần riêng biệt. API chỉ chấp nhận một file mỗi yêu cầu, vì vậy việc chia nhỏ giúp tránh giới hạn kích thước.  
* **Prompt tùy chỉnh** – Nếu bạn cần một bản tóm tắt theo cấu trúc cụ thể (ví dụ: dạng danh sách gạch đầu dòng), sử dụng phương thức `WithPrompt(string)` trên `OpenAISummaryCopilotOptions` để thêm hướng dẫn trước.  
* **Xử lý lỗi** – Bao bọc các lời gọi bất đồng bộ trong khối `try … catch` để xử lý thời gian chờ mạng hoặc lỗi xác thực một cách nhẹ nhàng.  

```csharp
try
{
    string summary = await summaryCopilot.GetSummaryAsync();
    // Process summary...
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Summarization failed: {ex.Message}");
}
```

## Mẹo chuyên nghiệp

* **Tái sử dụng client OpenAI** cho nhiều lần tóm tắt trong cùng một ứng dụng để giảm chi phí kết nối.  
* **Lưu vào cache PDF đã tạo** nếu bạn dự đoán sẽ có nhiều yêu cầu lặp lại cho cùng một tài liệu nguồn; điều này tránh các cuộc gọi API không cần thiết và tiết kiệm credit.  
* **Kiểm tra metadata của PDF đã tạo** (`summaryDoc.Info`) để nhúng tham chiếu tới file nguồn, giúp theo dõi kiểm toán.

## Kết luận

Bây giờ bạn đã biết cách **tạo client OpenAI**, cấu hình các tùy chọn tóm tắt, và **tạo file PDF tóm tắt** bằng Aspose.Pdf.AI. Ví dụ hoàn chỉnh minh họa cả bản tóm tắt dạng văn bản thuần và phiên bản dựa trên PDF, bao phủ toàn bộ quy trình từ tài liệu nguồn đến đầu ra đã lưu.

Từ đây bạn có thể khám phá các tính năng bổ sung như prompt tùy chỉnh, tổng hợp đa tài liệu, hoặc tích hợp với một web API trả về tóm tắt theo yêu cầu. Thử nghiệm các thiết lập temperature và kỹ thuật prompt để tinh chỉnh phong cách của nội dung được tạo.

Chúc lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoạt động đầy đủ kèm theo giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách khởi tạo client OpenAI API trong C# với Aspose.Pdf.AI và tóm tắt PDF bằng AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Tạo PDF tóm tắt với Aspose.Pdf.AI và OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Cách chuyển PDF thành tóm tắt với Aspose.Pdf.AI trong C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}