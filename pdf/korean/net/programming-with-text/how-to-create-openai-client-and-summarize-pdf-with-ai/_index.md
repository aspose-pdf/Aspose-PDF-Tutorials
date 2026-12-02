---
category: general
date: 2026-12-02
description: C#에서 OpenAI 클라이언트를 생성하고 Aspose.Pdf.AI를 사용해 AI로 PDF를 요약하세요. 몇 분 안에 PDF
  요약을 생성하고 PDF를 요약으로 변환하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: ko
lastmod: 2026-12-02
og_description: C#에서 OpenAI 클라이언트를 생성하고 AI로 PDF를 요약합니다. 이 튜토리얼에서는 Aspose.Pdf.AI를 사용하여
  PDF 요약을 생성하고 PDF를 요약으로 변환하는 방법을 보여줍니다.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: OpenAI 클라이언트를 만들고 AI로 PDF 요약하기 – 전체 C# 가이드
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
title: OpenAI 클라이언트를 만들고 AI로 PDF 요약하는 방법
url: /ko/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# OpenAI 클라이언트를 생성하고 AI로 PDF 요약하기

.NET 프로젝트에서 **OpenAI 클라이언트를 생성**해야 한다면, 이 가이드는 정확히 어떻게 수행하고 그 클라이언트를 사용해 **AI로 PDF를 요약**하는지 보여줍니다. 간결한 요약 문서와 어디에든 삽입할 수 있는 일반 텍스트 버전을 얻을 수 있습니다.

이 튜토리얼은 Aspose.Pdf.AI 패키지 설치부터 생성된 요약 PDF 저장까지 필요한 모든 단계를 다룹니다. 외부 참조가 필요 없으며, 코드 샘플은 완전하고 바로 실행할 수 있습니다.

## 사전 요구 사항

* .NET 6.0 이상이 설치되어 있음  
* Aspose.Pdf.AI 라이선스(또는 무료 체험)  
* 채팅/완료 엔드포인트에 접근할 수 있는 OpenAI API 키  
* Visual Studio 2022(또는 C#을 지원하는 IDE)  

이 항목들이 아래에 제시된 솔루션에 필요한 유일한 종속성입니다.

## 1단계: Aspose.Pdf.AI NuGet 패키지 설치

솔루션 폴더에서 터미널을 열고 다음을 실행합니다:

```bash
dotnet add package Aspose.Pdf.AI
```

이 패키지에는 나중에 사용할 `OpenAIClient`, 코파일럿 팩토리 및 PDF 처리 클래스가 포함되어 있습니다.

## 2단계: OpenAI 클라이언트 생성

첫 번째 실행 가능한 코드 라인은 OpenAI 서비스와 통신하는 클라이언트를 생성합니다. `YOUR_API_KEY`를 OpenAI 포털에서 받은 키로 교체하십시오.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*왜 중요한가*: `OpenAIClient` 객체는 HTTP 연결, 인증 헤더 및 재시도 로직을 유지합니다. 한 번 인스턴스화하고 호출 간에 재사용하면 지연 시간이 감소하고 중복 토큰 교환을 방지합니다.

## 3단계: 요약 코파일럿 옵션 구성

코파일럿에게 어떤 PDF를 읽을지와 출력의 결정성을 지정해야 합니다. temperature는 무작위성을 제어하며, `0.5` 값은 창의성과 재현성을 균형 있게 맞춥니다.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*왜 중요한가*: `WithDocument` 메서드는 원본 PDF를 AI 엔진에 업로드하여 모델이 컨텍스트를 추출하도록 합니다. temperature를 조정하면 생성된 요약의 문구에 영향을 줍니다.

## 4단계: 요약 코파일럿 구축

코파일럿 객체는 OpenAI 클라이언트와 요약 엔진 간의 상호 작용을 조정합니다.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*왜 중요한가*: 팩토리 패턴은 복잡한 초기화 단계를 캡슐화하여 코파일럿이 클라이언트와 PDF 소스 모두에 올바르게 연결되도록 보장합니다.

## 5단계: 일반 텍스트 요약 생성 (PDF 요약 방법)

비동기 호출은 원본 PDF의 압축된 내용을 포함하는 문자열을 반환합니다.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**예상 출력** – `SampleDocument.pdf`의 주요 아이디어를 포착하는 한 문단(또는 여러 문단)입니다. 길이는 원본 문서와 temperature 설정에 따라 달라집니다.

## 6단계: 요약을 포함한 PDF 문서 얻기 (PDF 요약 생성)

시각적 표현을 원한다면 요약의 PDF 버전을 요청하십시오. 이 메서드는 `Aspose.Pdf.Document` 객체를 반환합니다.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

`summaryDoc`을 메모리에서 검사하고, 추가 페이지를 삽입하거나 다른 PDF와 병합한 뒤 저장할 수 있습니다.

## 7단계: 요약 PDF를 디스크에 저장 (PDF를 요약으로 변환)

마지막으로, 원하는 위치에 요약 PDF를 기록합니다.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

`SaveSummaryAsync` 메서드는 파일 생성, 압축 및 메타데이터 삽입을 자동으로 처리합니다.

## 전체 실행 가능한 예제

아래는 위에서 설명한 모든 단계를 수행하는 독립형 콘솔 애플리케이션입니다. 코드를 새 .NET 콘솔 프로젝트에 복사하고 플레이스홀더 값을 교체한 후 실행하십시오.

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

### 코드가 수행하는 작업

| 단계 | 작업 | 이유 |
|------|------|------|
| 1 | `OpenAIClient`를 API 키와 함께 인스턴스화 | OpenAI 서비스에 대한 인증된 접근을 제공 |
| 2 | temperature와 소스 PDF를 구성 | 출력 변동성을 제어하고 엔진에 읽을 파일을 지정 |
| 3 | 팩토리를 통해 `ISummaryCopilot` 생성 | 클라이언트와 옵션이 올바르게 연결됨을 보장 |
| 4 | `GetSummaryAsync` 호출 | 간결한 텍스트 요약을 가져옴 |
| 5 | `GetSummaryDocumentAsync` 호출 | 동일한 요약을 포함하는 PDF 생성 |
| 6 | `SaveSummaryAsync` 호출 | PDF를 디스크에 저장하여 이후 사용에 활용 |

## 일반적인 변형 및 엣지 케이스

* **다른 temperature 값** – 낮은 값(`0.0 – 0.3`)은 보다 결정적인 요약을 제공하고, 높은 값(`0.7 – 1.0`)은 창의적인 문구를 도입합니다. 필요에 따라 톤을 선택하십시오.
* **대용량 PDF** – 10 MB보다 큰 문서는 섹션으로 나누어 각각 요약을 수행하면 좋습니다. API는 요청당 하나의 파일만 허용하므로 청킹을 통해 크기 제한을 피할 수 있습니다.
* **맞춤 프롬프트** – 특정 구조(예: 불릿 포인트)를 따르는 요약이 필요하면 `OpenAISummaryCopilotOptions`의 `WithPrompt(string)` 메서드를 사용해 지시문을 앞에 추가하십시오.
* **오류 처리** – 비동기 호출을 `try … catch` 블록으로 감싸 네트워크 타임아웃이나 인증 실패를 우아하게 처리하십시오.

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

## 전문가 팁

* **OpenAI 클라이언트를 재사용**하여 동일 애플리케이션 내에서 여러 요약을 수행하면 연결 오버헤드를 줄일 수 있습니다.
* **생성된 PDF를 캐시**하면 동일한 소스 문서에 대한 반복 요청을 예상할 때 불필요한 API 호출을 방지하고 크레딧을 절약할 수 있습니다.
* **생성된 PDF 메타데이터**(`summaryDoc.Info`)를 검사하여 소스 파일 참조를 삽입하면 감사 추적에 도움이 됩니다.

## 결론

이제 **OpenAI 클라이언트를 생성**, 요약 옵션을 구성하고 Aspose.Pdf.AI를 사용해 **PDF 요약 파일을 생성**하는 방법을 알게 되었습니다. 전체 예제는 일반 텍스트 요약과 PDF 기반 버전을 모두 보여주며, 소스 문서에서 저장된 출력까지의 전체 워크플로를 다룹니다.

여기서부터는 맞춤 프롬프트, 다중 문서 집계, 또는 요청 시 요약을 반환하는 웹 API와의 통합과 같은 추가 기능을 탐색할 수 있습니다. temperature 설정과 프롬프트 엔지니어링을 실험하여 생성된 콘텐츠의 스타일을 미세 조정하십시오.

코딩 즐겁게 하세요!

## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 리소스는 단계별 설명과 함께 완전한 코드 예제를 제공하여 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하도록 돕습니다.

- [C#에서 Aspose.Pdf.AI와 함께 OpenAI API 클라이언트를 초기화하고 AI로 PDF를 요약하는 방법](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Aspose.Pdf.AI와 OpenAI를 사용해 PDF 요약 생성하기](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [C#에서 Aspose.Pdf.AI를 사용해 PDF를 요약으로 변환하는 방법](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}