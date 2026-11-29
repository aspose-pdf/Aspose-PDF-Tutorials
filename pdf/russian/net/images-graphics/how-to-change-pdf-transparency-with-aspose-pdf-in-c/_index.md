---
category: general
date: 2026-11-28
description: Измените прозрачность PDF с помощью Aspose.PDF в C# и узнайте, как эффективно
  сохранять изменённые PDF‑файлы.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: ru
lastmod: 2026-11-28
og_description: Измените прозрачность PDF с помощью Aspose.PDF в C#. Следуйте этому
  полному руководству, чтобы редактировать графические состояния и сохранять изменённые
  PDF‑файлы.
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: Изменение прозрачности PDF с помощью Aspose.PDF – учебник C#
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
title: Как изменить прозрачность PDF с помощью Aspose.PDF в C#
url: /ru/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как изменить прозрачность PDF с помощью Aspose.PDF в C#

Если вам нужно **изменить прозрачность PDF** в документе, это руководство покажет, как сделать это с помощью Aspose.PDF для .NET. Вы также узнаете правильный способ **сохранения изменённого PDF**‑файла, чтобы изменения сохранялись.

Изменение прозрачности PDF часто требуется, когда нужно наложить водяные знаки, создать полупрозрачные аннотации или смешать изображения с содержимым под ними. В этом учебнике рассматривается полный процесс — от загрузки исходного PDF до обновления его графического состояния и окончательного сохранения изменённого файла.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

- .NET 6.0 или более поздняя версия  
- Лицензия Aspose.PDF для .NET (или бесплатный оценочный ключ)  
- PDF‑файл с именем `input.pdf`, расположенный в папке, к которой вы можете обратиться (замените `YOUR_DIRECTORY` реальным путём)  

Дополнительные пакеты NuGet не требуются, кроме `Aspose.Pdf`.

## Изменение прозрачности PDF – пошаговое руководство

Суть изменения прозрачности PDF заключается в редактировании словаря *ExtGState* в словаре ресурсов страницы. Каждая запись в этом словаре определяет графическое состояние, включающее параметры непрозрачности и режима смешивания.

### Шаг 1: Загрузка PDF‑документа

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**Почему этот шаг важен:**  
Открытие документа создаёт представление в памяти, которое Aspose.PDF может изменять. Все последующие изменения применяются к этому объекту перед сохранением.

### Шаг 2: Доступ к ресурсам первой страницы

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Объяснение:**  
Словарь ресурсов содержит объекты, такие как шрифты, изображения и записи *ExtGState*. Его редактирование позволяет добавить новое графическое состояние, управляющее прозрачностью.

### Шаг 3: Получение или создание словаря ExtGState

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

**Почему это важно:**  
Если PDF уже содержит словарь *ExtGState*, его нужно переиспользовать; иначе создаётся новый. Это гарантирует корректность PDF‑файла.

### Шаг 4: Создание нового графического состояния с параметрами непрозрачности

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

**Объяснение:**  
- `CA` управляет непрозрачностью операций обводки (контуров).  
- `ca` управляет непрозрачностью операций заливки (сплошных фигур).  
- `BM` определяет, как новое содержимое будет смешиваться с существующим. Установка в **Normal** сохраняет обычное поведение композитинга.

### Шаг 5: Вставка графического состояния в ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**Почему это важно:**  
Ключ (`GS0`) становится ссылкой, которую можно использовать позже в потоках содержимого для применения настроек прозрачности.

### Шаг 6: Применение графического состояния к содержимому страницы (по желанию)

Если вы хотите применить новое состояние к существующим элементам страницы, необходимо изменить поток содержимого страницы. Ниже приведён минимальный пример, рисующий полупрозрачный прямоугольник с использованием только что созданного графического состояния.

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**Примечание:**  
Если вам нужно лишь изменить прозрачность уже существующих объектов (например, водяных знаков, добавленных где‑то ещё), возможно, придётся находить и заменять их ссылки на графическое состояние. Этот сценарий более сложный и выходит за рамки данного базового руководства.

### Шаг 7: Сохранение изменённого PDF

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**Почему это важно:**  
Вызов `Save` записывает обновлённый документ на диск. Файл теперь содержит новое графическое состояние (`GS0`) и любой добавленный вами контент.

## Сохранение изменённого PDF – лучшие практики

- **Перезапись vs. новый файл:** Перезаписывать оригинал рискованно; сохранение в новое место (`output.pdf`) сохраняет исходный файл.  
- **Подсказка по производительности:** При обработке множества страниц группируйте изменения и вызывайте `Save` один раз, чтобы избежать повторных операций ввода‑вывода.  
- **Проверка лицензии:** Убедитесь, что лицензия Aspose.PDF применена (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`) перед сохранением, иначе будет добавлен пробный водяной знак.

## Распространённые ошибки и как их избежать

| Признак | Причина | Решение |
|---------|---------|---------|
| `KeyNotFoundException` при доступе к `"ExtGState"` | У страницы отсутствует словарь ExtGState. | Используйте логику создания из **Шага 3**, чтобы добавить его при отсутствии. |
| Прозрачность не видна в просмотрщике PDF | Просмотрщик кэширует старое содержимое или графическое состояние не применено к объектам. | Убедитесь, что вы ссылаетесь на новое состояние (`GS0`) в потоке содержимого, как показано в **Шаге 6**. |
| Выходной файл повреждён | Несоответствие версии PDF или отсутствие необходимых объектов. | Всегда позволяйте Aspose.PDF управлять ссылками на объекты; избегайте ручного вмешательства в низкоуровневые COS‑объекты за пределами показанных шагов. |

## Полный рабочий пример

Ниже представлена полностью готовая к запуску консольная программа, включающая все шаги:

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

**Ожидаемый результат:**  
Запуск программы создаёт `output.pdf` в той же директории. Открытие файла в любом PDF‑просмотрщике показывает полупрозрачный красный прямоугольник (50 % непрозрачности заливки) на первой странице. При этом содержимое страницы остаётся полностью видимым, поскольку непрозрачность заливки уменьшена.

## Заключение

Теперь вы знаете, как **изменять прозрачность PDF** с помощью Aspose.PDF для .NET и как правильно **сохранять изменённые PDF**‑файлы. В руководстве рассмотрены загрузка документа, редактирование словаря *ExtGState*, создание пользовательского графического состояния, его опциональное применение к содержимому страницы и сохранение изменений.

### Следующие шаги

- Поэкспериментируйте с различными значениями непрозрачности (`ca` и `CA`), чтобы достичь нужного визуального эффекта.  
- Применяйте графическое состояние к нескольким страницам, перебирая `pdfDocument.Pages`.  
- Комбинируйте изменения прозрачности с другими графическими операциями, такими как наложение изображений или добавление текстовых водяных знаков.  

Освоив эти приёмы, вы сможете создавать сложные конвейеры обработки PDF, которые программно управляют прозрачностью, смешиванием и визуальным оформлением. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, развивая техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, помогающими вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Сохранить изменённый PDF с Aspose.PDF – Полное руководство C#](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Добавить прозрачность в PDF с Aspose.PDF – Полное руководство C#](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Изменить непрозрачность PDF с Aspose.PDF – Полное руководство C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}