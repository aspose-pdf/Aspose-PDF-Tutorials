---
category: general
date: 2026-12-20
description: Aspose.Pdf for .NET을 사용하여 PDF에 사각형을 그리고 투명도를 추가합니다. 반투명 노란색 사각형을 렌더링하는
  정확한 단계, 코드 및 팁을 알아보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: ko
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: PDF에 사각형 그리기 및 투명도 추가 – 단계별 가이드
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
url: /ko/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDF에 사각형 그리기 및 투명도 추가 – 완전 가이드

PDF에 **사각형을 그리면서** **투명도를 추가**해야 할 경우, 이 가이드는 바로 실행할 수 있는 솔루션을 제공합니다. 기존 PDF를 로드하고, 불투명도를 정의하는 `ExtGState` 객체를 생성한 뒤, Aspose.Pdf for .NET을 사용해 50 % 채우기 투명도를 가진 노란색 사각형을 렌더링하는 방법을 배웁니다.

이 튜토리얼에서는 필요한 NuGet 패키지, 코드 한 줄 한 줄의 설명, 그래픽 상태가 중요한 이유, 리소스 항목 누락이나 잘못된 투명도 값과 같은 흔한 함정을 피하는 방법 등을 모두 다룹니다. 마지막에는 어떤 C# 프로젝트에도 바로 넣어 사용할 수 있는 완전한 예제를 제공합니다.

## 사전 요구 사항

시작하기 전에 아래 항목을 준비하세요:

* .NET 6.0 SDK 이상 (코드는 .NET Framework 4.7+에서도 동작합니다).  
* Visual Studio 2022 또는 C#를 지원하는 기타 IDE.  
* Aspose.Pdf for .NET 라이선스 (무료 평가판으로 테스트 가능).  
* 코드에서 참조할 수 있는 폴더에 `input.pdf` 라는 이름의 PDF 파일을 배치합니다.

추가 서드파티 라이브러리는 필요하지 않습니다.

## PDF에 사각형 그리기 – 문서 로드

첫 번째 단계는 원본 PDF를 여는 것입니다. `using` 문을 사용하면 문서가 올바르게 해제되어 파일 잠금 문제를 방지할 수 있습니다.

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

*왜 중요한가*: `Document`는 전체 PDF 파일을 메모리에 나타냅니다. `using` 블록으로 열면 변경 사항을 저장한 직후 파일 핸들이 해제됩니다.

## PDF에 투명도 추가 – ExtGState 항목 만들기

PDF 그래픽은 **ExtGState** 사전을 사용해 불투명도와 같은 그래픽 상태 매개변수를 저장합니다. Aspose.Pdf에서는 `ExtGState` 클래스를 통해 이를 노출하며, 페이지의 리소스에 추가합니다.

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

*왜 중요한가*: `FillOpacity` 속성은 도형 내부의 투명도를 제어합니다. 값을 0.5로 설정하면 사각형 채우기가 50 % 투명해져 **PDF에 투명도 추가**의 핵심이 됩니다.

### 실용 팁

여러 객체에 동일한 투명도를 적용해야 한다면 새 `ExtGState`를 만들지 말고 동일한 `GS0` 항목을 재사용하세요. 이렇게 하면 파일 크기가 줄어들고 리소스 사전이 깔끔해집니다.

## 사각형 그래픽 만들기

이제 도형을 그릴 차례입니다. 앞서 정의한 그래픽 상태를 `GraphicsState` 속성에 지정해 사각형에 연결합니다.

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

*왜 중요한가*: `GraphicsState = "GS0"`을 설정하면 PDF 렌더러가 앞서 정의한 투명도 값을 사용하도록 지시합니다. 사각형은 노란색으로 표시되지만 채우기는 50 % 투명도를 유지합니다.

### 예외 상황

사각형이 완전히 불투명하게 보인다면 `ExtGState` 항목이 `page.Resources.ExtGState`에 올바르게 추가됐는지 확인하세요. 일부 PDF는 여러 리소스 사전을 가지고 있을 수 있으니(예: XObject용) 대상 페이지에 해당하는 사전을 수정했는지 점검합니다.

## 수정된 PDF 저장

마지막으로 업데이트된 문서를 디스크에 기록합니다.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

프로그램을 실행한 뒤 `output.pdf`를 열어보세요. 노란색 사각형 내부가 반투명하게 표시되어 아래에 있는 내용이 보일 것입니다.

## 완전하고 실행 가능한 예제

전체 코드를 하나의 파일에 모아 컴파일하고 실행할 수 있는 예제입니다.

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

**예상 결과**

프로그램을 실행하면 `output.pdf`가 생성됩니다. PDF 뷰어에서 열면 내부가 50 % 투명한 노란색 사각형이 표시되어, 그 아래의 텍스트나 이미지가 드러납니다.

## 결론

이제 Aspose.Pdf for .NET을 사용해 **PDF에 사각형을 그리기**와 **PDF에 투명도 추가**하는 방법을 알게 되었습니다. 핵심 단계는 다음과 같습니다:

1. 문서를 로드한다.  
2. 원하는 투명도를 가진 `ExtGState`를 추가한다.  
3. `Rectangle` 도형을 만들고 그래픽 상태를 할당한 뒤 페이지에 추가한다.  
4. 문서를 저장한다.

이후 색상, 투명도 수준, 다른 도형(타원, 다각형) 등으로 실험해 볼 수 있습니다. 또한 복잡한 레이어링 효과를 위해 여러 그래픽 상태를 조합하는 방법도 탐구해 보세요. 즐거운 코딩 되세요!

## 다음에 배워야 할 내용

아래 튜토리얼은 이 가이드에서 다룬 기술을 기반으로 하는 관련 주제를 다룹니다. 각 리소스에는 완전한 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}