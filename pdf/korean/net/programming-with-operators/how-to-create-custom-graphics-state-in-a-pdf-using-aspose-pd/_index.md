---
category: general
date: 2026-12-02
description: Aspose.Pdf를 사용하여 PDF에서 사용자 정의 그래픽 상태를 만드는 방법을 배우세요. 이 가이드는 ExtGState
  편집, 투명도 설정 및 수정된 문서 저장을 다룹니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: ko
lastmod: 2026-12-02
og_description: Aspose.Pdf를 사용하여 PDF에서 사용자 정의 그래픽 상태를 생성합니다. 이 튜토리얼에서는 ExtGState 사전을
  편집하고 투명도를 설정한 뒤 결과를 저장하는 방법을 보여줍니다.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: PDF에서 사용자 정의 그래픽 상태 만들기 – 단계별 Aspose.Pdf 가이드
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
title: Aspose.Pdf를 사용하여 PDF에서 사용자 정의 그래픽 상태를 만드는 방법
url: /ko/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Pdf를 사용하여 PDF에서 사용자 정의 그래픽 상태 만들기

PDF에서 **사용자 정의 그래픽 상태**를 만들어야 하는 경우, 이 튜토리얼에서는 Aspose.Pdf for .NET을 사용한 전체 과정을 보여줍니다. 페이지의 리소스 사전을 편집하고, 투명도와 블렌드 모드 매개변수를 정의한 뒤, 업데이트된 파일을 디스크에 저장하는 방법을 확인할 수 있습니다.

그래픽 상태를 다루면 객체별로 스트로크 불투명도, 채우기 불투명도 및 블렌드 연산을 제어할 수 있습니다. 아래 예제는 기존 PDF의 첫 번째 페이지를 수정하고, `GS0`이라는 새 ExtGState 항목을 추가한 뒤, 결과를 `output.pdf`로 저장합니다. Aspose.Pdf 라이브러리 외에 별도의 도구가 필요하지 않습니다.

또한 다음을 배울 수 있습니다:

* 페이지 리소스의 **ExtGState 사전**에 접근하기
* `CA`, `ca`, `BM` 키를 사용하여 **PDF 그래픽 상태 사전** 만들기
* (선택 사항) 콘텐츠 스트림에서 사용자 정의 상태 적용하기

이 튜토리얼은 기본적인 .NET 개발 환경과 Aspose.Pdf NuGet 패키지에 대한 참조가 있다고 가정합니다.

## Prerequisites

* .NET 6.0 이상 (코드는 .NET Framework 4.6+에서도 동작합니다)
* Aspose.Pdf for .NET (`dotnet add package Aspose.Pdf` 로 설치)
* `YOUR_DIRECTORY/input.pdf` 경로에 위치한 입력 PDF 파일

## Step 1: Load the PDF document

첫 번째 작업은 `using` 블록 안에서 소스 PDF를 열어 파일 핸들이 자동으로 해제되도록 합니다.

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

**Why this matters:** 문서를 로드하면 페이지, 리소스 및 그래픽 상태 편집에 필요한 저수준 COS 객체에 접근할 수 있는 메모리 내 표현이 생성됩니다.

## Step 2: Retrieve the first page and its resource dictionary

PDF 페이지는 자신의 리소스(폰트, 이미지, 그래픽 상태 등)를 페이지 객체에 연결된 사전에 저장합니다.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Explanation:** `DictionaryEditor`는 기본 COS 사전에 대한 인덱스 기반 접근을 편리하게 제공합니다. `Resources` 속성에는 `Font`, `XObject`, `ExtGState`와 같은 항목이 포함됩니다.

## Step 3: Access (or create) the ExtGState entry

`ExtGState` 키가 이미 존재할 수 있습니다. 존재하지 않으면 Aspose.Pdf가 빈 사전을 자동으로 생성합니다.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Why this step is required:** **ExtGState 사전**은 사용자 정의 그래픽 상태 객체가 위치하는 곳입니다. 각 항목은 나중에 콘텐츠 스트림 내부에서 이름(예: `GS0`)으로 참조됩니다.

## Step 4: Build a new graphics state dictionary

그래픽 상태 사전에는 렌더링에 영향을 주는 매개변수가 포함됩니다. 이 예제에서는 다음을 설정합니다:

* `CA` – 스트로크 불투명도 (1 = 완전 불투명)
* `ca` – 채우기 불투명도 (0.5 = 50 % 투명)
* `BM` – 블렌드 모드 (`Normal`)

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

**Insight:** 키는 PDF 사양 (§8.4.5)을 따릅니다. `CA`와 `ca`는 각각 스트로크와 비스트로크 연산에 대한 알파 상수를 제어합니다. `BM`은 그리기 시 사용되는 블렌드 모드를 선택합니다.

## Step 5: Insert the custom graphics state under a unique name

기존 항목과 충돌하지 않는 이름을 선택하면 됩니다. 여기서는 `GS0`을 사용합니다.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Result:** 페이지의 리소스 사전에 `/GS0` 항목이 추가되어, 어떤 콘텐츠 스트림에서도 `gs` 연산자로 참조할 수 있게 됩니다.

## Optional Step 6: Apply the custom graphics state to a drawing operation

즉시 효과를 확인하고 싶다면, 새 상태를 사용하는 간단한 사각형을 추가합니다.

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

**Explanation:** `SetExtGraphicsState`는 이름이 `GS0`인 `gs` 연산자를 삽입합니다. 이후 사각형은 정의한 `ca` 값 때문에 50 % 불투명도로 채워집니다.

## Step 7: Save the modified PDF

마지막으로, 업데이트된 문서를 새 파일에 기록합니다.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

`output.pdf`를 PDF 뷰어에서 열면 `GS0`으로 그린 모든 콘텐츠가 지정한 투명도와 블렌드 모드로 표시됩니다.

### Expected output

* `output.pdf` 파일에는 원본 페이지와, 선택 단계가 실행된 경우 50 % 불투명도로 렌더링된 빨간 사각형이 포함됩니다.
* 페이지의 리소스 사전에는 다음과 유사한 항목이 포함됩니다:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

이를 통해 **사용자 정의 그래픽 상태**가 성공적으로 추가되었음을 확인할 수 있습니다.

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| **What if the page has no ExtGState entry?** | `DictionaryEditor["ExtGState"]`는 자동으로 빈 사전을 생성하므로 사전 확인 없이 안전하게 항목을 추가할 수 있습니다. |
| **Can I reuse the same graphics state on multiple pages?** | 가능합니다. 사전을 한 번 만들고 각 페이지의 `/ExtGState` 사전에 참조를 추가하거나, 동일한 항목을 각 페이지 리소스에 추가하면 됩니다. |
| **Do I need to close the document manually?** | `using` 문이 `Document` 객체를 자동으로 Dispose 하여 모든 변경 사항을 플러시하고 파일 핸들을 해제합니다. |
| **Which blend modes are supported?** | PDF 1.4+에서는 `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, `Luminosity` 를 지원합니다. `BM` 키 값으로 이 이름들 중 하나를 사용하면 됩니다. |
| **How does this differ from using the high‑level API?** | 고수준 API(예: `PdfPage.AddImage`)는 그래픽 상태를 추상화합니다. COS 사전을 직접 편집하면 고수준 API가 노출하지 않는 세밀한 렌더링 매개변수를 제어할 수 있습니다. |

## Recap

이제 Aspose.Pdf를 사용해 PDF에 **사용자 정의 그래픽 상태**를 만들고, ExtGState 사전을 편집하며, 불투명도와 블렌드 모드 매개변수를 정의하고, 변경 사항을 저장하는 방법을 알게 되었습니다. 이 기술을 활용하면 투명 오버레이, 맞춤 블렌드 연산, 객체별 그래픽 제어와 같은 고급 렌더링 효과를 구현할 수 있습니다.

## Next steps

* `LW`(선 두께) 또는 `LC`(선 캡)와 같은 다른 그래픽 상태 키를 탐색해 스트로크를 더욱 세밀하게 커스터마이즈하세요. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* 여러 사용자 정의 상태를 결합해 재사용 가능한 렌더링 프로파일 라이브러리를 구축하세요. *(secondary keyword: PDF graphics state dictionary)*
* `SetExtGraphicsState` 연산자를 텍스트 렌더링과 결합해 투명도 제어가 가능한 워터마크 효과를 구현하세요. *(secondary keyword: PDF transparency settings)*
* PDF 내부 구조에 대한 심층적인 이해를 위해 **low‑level COS manipulation**에 관한 Aspose.Pdf 문서를 검토하세요. *(secondary keyword: modify PDF resources dictionary)*

코드를 다중 페이지 문서, 다른 불투명도 값, 또는 대체 블렌드 모드에 맞게 자유롭게 적용해 보세요. 실험을 통해 PDF 워크플로우에서 사용자 정의 그래픽 상태가 제공하는 전체 잠재력을 발견할 수 있습니다.


## What Should You Learn Next?


다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 리소스에는 완전한 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}