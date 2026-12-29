---
category: document-processing
date: 2026-12-28
description: Узнайте, как изменить непрозрачность заливки в PDF с помощью Aspose.PDF,
  сохранять изменённые PDF‑файлы и применять режим наложения для пользовательской
  прозрачности.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: ru
lastmod: 2026-12-28
og_description: Измените непрозрачность заливки в PDF, сохраните изменённый PDF и
  примените режим наложения с помощью Aspose.PDF. Следуйте этому полному примеру,
  чтобы управлять прозрачностью PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Измените непрозрачность заливки в PDF с помощью Aspose.PDF – пошаговое руководство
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
title: Как изменить непрозрачность заливки в PDF с помощью Aspose.PDF
url: /ru/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как изменить непрозрачность заливки в PDF с помощью Aspose.PDF

Если вам нужно **изменить непрозрачность заливки** в существующем PDF, это руководство предоставляет полное, готовое к запуску решение. Вы узнаете, как настроить непрозрачность заливки, применить режим наложения и **сохранить изменённые PDF** файлы с использованием библиотеки Aspose.PDF для .NET.

Изменение непрозрачности заливки — распространённая задача, когда необходимо создавать водяные знаки, накладывать графику или добавлять лёгкую затенённость. Ниже приведены все шаги от настройки проекта до проверки полученного PDF.

## Prerequisites

Перед началом убедитесь, что у вас есть:

* .NET 6.0 SDK или более поздняя версия установлен(а)  
* Visual Studio 2022 (или любой IDE для C#)  
* Лицензия Aspose.PDF для .NET или бесплатный оценочный ключ  
* PDF‑файл с именем `input.pdf`, размещённый в папке, к которой вы можете обратиться из кода  

Эти требования минимальны; код работает на Windows, macOS и Linux, поскольку Aspose.PDF независим от платформы.

## Step 1: Create a new C# console project

Откройте терминал или командную строку Visual Studio и выполните:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Команда `dotnet add package` загружает последнюю стабильную версию Aspose.PDF, которая поддерживает словарь graphics‑state, необходимый для **изменения прозрачности PDF**.

## Step 2: Load the PDF document

Замените `YOUR_DIRECTORY/` на абсолютный или относительный путь, содержащий `input.pdf`.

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

Загрузка документа внутри блока `using` гарантирует автоматическое освобождение всех файловых дескрипторов после завершения операции.

## Step 3: Create a graphics‑state object with the desired opacity

Aspose.PDF предоставляет класс `GraphicsState`, который напрямую отображается в словарь PDF **ExtGState**. На этом объекте можно задать непрозрачность заливки (`FillOpacity`), непрозрачность обводки (`StrokeOpacity`) и режим наложения (`BlendMode`).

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

* `FillOpacity` управляет непрозрачностью заполненных путей — это **изменение непрозрачности заливки**, которое вы запросили.  
* `StrokeOpacity` управляет непрозрачностью обводки путей.  
* `BlendMode` позволяет применить пользовательский режим наложения; `Normal` является значением по умолчанию, но вы можете заменить его любым стандартным именем PDF, например `Multiply` или `Overlay`.

### Pro tip
Если вам нужны несколько настроек непрозрачности, создайте дополнительные записи (`GS1`, `GS2`, …) и указывайте соответствующий ключ в потоке содержимого.

## Step 4: Use the graphics state in a content stream (optional)

Чтобы увидеть эффект сразу, можно нарисовать полупрозрачный прямоугольник, использующий новое состояние графики. Класс `ContentStream` позволяет формировать низкоуровневые PDF‑операторы.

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

Если нужно только изменить существующие объекты, можно отредактировать оригинальный поток содержимого вместо добавления нового. Такой подход более продвинутый и описан в разделе **Aspose PDF example** ниже.

## Step 5: Save the modified PDF

Наконец, запишите обновлённый документ в новый файл:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Метод `Save` перезаписывает любой существующий файл с тем же именем, поэтому при желании вы можете использовать оригинальное имя файла, чтобы заменить исходный.

### Expected output

Запуск программы выводит строку подтверждения:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Открытие `output.pdf` показывает оригинальную страницу плюс полупрозрачный синий прямоугольник (если вы добавили необязательный поток содержимого). Непрозрачность заливки прямоугольника составляет 50 %, что демонстрирует успешное выполнение операции **изменения непрозрачности заливки**.

## Full source code – a complete **Aspose PDF example**

Скопируйте следующий код в файл `Program.cs`, скорректируйте путь `pdfDir` и запустите без дальнейших изменений.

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

Запуск этой программы создаёт `output.pdf`, содержащий те же страницы, что и `input.pdf`, плюс изменения прозрачности, которые вы задали.

## Common questions and edge‑case handling

### How does this differ from using `PdfCanvas`?

`PdfCanvas` предлагает высокоуровневые методы рисования, но скрывает низкоуровневый словарь graphics‑state. Прямое редактирование `ExtGState` (как показано) даёт точный контроль над **изменением прозрачности PDF** для любого существующего содержимого, а не только для вновь нарисованных объектов.

### What if the PDF already contains an `ExtGState` entry named `GS0`?

Создание новой записи с тем же ключом перезапишет предыдущее определение. Если нужно сохранить оригинал, выберите другой ключ (например, `GS1`) и указывайте его в вашем потоке содержимого.

### Can I change opacity for only a subset of objects on the page?

Да. Вставьте `q` (сохранить состояние графики) перед объектами, которые хотите затронуть, примените `GS0 gs`, нарисуйте объекты, затем `Q` (восстановить состояние графики). Это изолирует изменение непрозрачности только для выбранных команд рисования.

### Is the `GraphicsState` class available in all Aspose.PDF versions?

`GraphicsState` присутствует в Aspose.PDF для .NET, начиная с версии 21.12. Если вы используете более старую версию, обновитесь до последнего пакета, чтобы получить доступ к показанным выше свойствам.

## Conclusion

Теперь вы знаете, как **изменить непрозрачность заливки** в PDF с помощью Aspose.PDF, как **применить режим наложения** и как **безопасно сохранить изменённые PDF** файлы. Пример демонстрирует как низкоуровневое манипулирование словарём graphics‑state, так и добавление необязательного потока содержимого для визуализации эффекта.

Далее изучайте связанные темы, такие как **изменение непрозрачности обводки**, **добавление водяных знаков‑изображений с прозрачностью** или **пакетная обработка нескольких PDF**. Все они опираются на те же фундаментальные принципы `GraphicsState`, которые вы только что освоили. Приятного кодинга!

## What Should You Learn Next?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогающими вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в собственных проектах.

- [Изменение непрозрачности PDF с Aspose.PDF – Полное руководство C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Как изменить прозрачность PDF в C# с использованием Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Как изменить позиции штампов в PDF с помощью Aspose.PDF .NET | Формы и аннотации](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}