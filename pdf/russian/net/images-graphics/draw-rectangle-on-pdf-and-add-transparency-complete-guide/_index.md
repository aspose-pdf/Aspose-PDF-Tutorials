---
category: general
date: 2026-12-20
description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
  Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: ru
lastmod: 2026-12-20
og_description: нарисовать прямоугольник в PDF с 50 % непрозрачностью, используя Aspose.Pdf
  для .NET. Этот учебник показывает точный код и объясняет, почему каждый вызов имеет
  значение.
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
title: Нарисовать прямоугольник в PDF и добавить прозрачность – полное руководство
url: /ru/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Нарисовать прямоугольник в PDF и добавить прозрачность – полное руководство

Если вам нужно **draw rectangle on pdf** и **add transparency to pdf**, это руководство предоставляет готовое решение. Вы узнаете, как загрузить существующий PDF, создать объект `ExtGState`, определяющий непрозрачность, и отрисовать жёлтый прямоугольник с 50 % прозрачностью заливки с помощью Aspose.Pdf for .NET.

В учебнике рассматривается всё необходимое: требуемые пакеты NuGet, каждая строка кода, почему важен графический статус и как избежать распространённых ошибок, таких как отсутствие записей ресурсов или неверные значения непрозрачности. К концу вы получите автономный пример, который можно вставить в любой проект C#.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 SDK или новее (код также работает с .NET Framework 4.7+).  
* Visual Studio 2022 или любая IDE, поддерживающая C#.  
* Лицензия Aspose.Pdf for .NET (бесплатная оценочная версия подходит для тестирования).  
* PDF‑файл с именем `input.pdf`, размещённый в папке, к которой ваш код может обращаться.

Дополнительные сторонние библиотеки не требуются.

## Нарисовать прямоугольник в PDF – загрузка документа

Первый шаг – открыть исходный PDF. Использование конструкции `using` гарантирует корректное освобождение документа, предотвращая блокировку файла.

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

*Почему это важно*: `Document` представляет весь PDF‑файл в памяти. Открытие его внутри блока `using` обеспечивает освобождение файлового дескриптора сразу после сохранения изменений.

## Добавить прозрачность в PDF – создать запись ExtGState

Графика PDF использует словарь **ExtGState** для хранения параметров графического состояния, таких как непрозрачность. Aspose.Pdf предоставляет доступ к этому через класс `ExtGState`, который добавляется в ресурсы страницы.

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

*Почему это важно*: Свойство `FillOpacity` управляет тем, насколько прозрачным будет внутренний слой фигуры. Установка значения 0.5 делает заливку прямоугольника на 50 % прозрачной, что является сутью **add transparency to pdf**.

### Практический совет

Если вам нужна одинаковая непрозрачность для нескольких объектов, переиспользуйте одну запись `GS0` вместо создания нового `ExtGState`. Это уменьшит размер файла и сделает словарь ресурсов более упорядоченным.

## Создать графику прямоугольника

Теперь можно отрисовать форму. Мы связываем прямоугольник с графическим состоянием, которое только что определили, задав его свойство `GraphicsState`.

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

*Почему это важно*: Установив `GraphicsState = "GS0"`, мы говорим PDF‑рендереру использовать ранее заданные параметры непрозрачности. Прямоугольник будет жёлтым, но заливка будет учитывать 50 % прозрачность.

### Пограничный случай

Если прямоугольник выглядит полностью непрозрачным, проверьте, что запись `ExtGState` действительно добавлена в `page.Resources.ExtGState`. В некоторых PDF‑файлах существует несколько словарей ресурсов (например, для XObject); убедитесь, что вы редактируете словарь, принадлежащий целевой странице.

## Сохранить изменённый PDF

Наконец, запишите обновлённый документ обратно на диск.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

После выполнения программы откройте `output.pdf`. Вы должны увидеть жёлтый прямоугольник с полупрозрачной заливкой, позволяющей просвечивать любой находящийся под ним контент.

## Полный, исполняемый пример

Объединив всё вместе, получаем один файл, который можно скомпилировать и запустить.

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

**Ожидаемый результат**

Запуск программы создаёт `output.pdf`. Откройте его в любом PDF‑просмотрщике, и вы увидите жёлтый прямоугольник, заливка которого на 50 % прозрачна, раскрывая любой текст или изображения под ним.

## Заключение

Теперь вы знаете, как **draw rectangle on pdf** и **add transparency to pdf** с помощью Aspose.Pdf for .NET. Ключевые шаги:

1. Загрузить документ.  
2. Добавить `ExtGState` с нужной непрозрачностью.  
3. Создать форму `Rectangle`, назначить ей графическое состояние и добавить её на страницу.  
4. Сохранить документ.

Отсюда вы можете экспериментировать с разными цветами, уровнями непрозрачности или другими фигурами (эллипсами, полигонами). Также можно изучить комбинирование нескольких графических состояний для сложных эффектов наложения. Удачной разработки!

## Что изучать дальше?

Следующие учебники охватывают близко связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}