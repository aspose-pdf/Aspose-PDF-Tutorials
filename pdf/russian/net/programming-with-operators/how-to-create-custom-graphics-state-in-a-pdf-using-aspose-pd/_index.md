---
category: general
date: 2026-12-02
description: Узнайте, как создать пользовательское графическое состояние в PDF с помощью
  Aspose.Pdf. Руководство охватывает редактирование ExtGState, настройки прозрачности
  и сохранение изменённого документа.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: ru
lastmod: 2026-12-02
og_description: Создайте пользовательское графическое состояние в PDF с помощью Aspose.Pdf.
  Этот учебник показывает, как редактировать словарь ExtGState, установить прозрачность
  и сохранить результат.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Создание пользовательского графического состояния в PDF – пошаговое руководство
  Aspose.Pdf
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
title: Как создать пользовательское графическое состояние в PDF с помощью Aspose.Pdf
url: /ru/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать пользовательское графическое состояние в PDF с помощью Aspose.Pdf

Если вам нужно **создать пользовательское графическое состояние** в PDF, этот учебник показывает полный процесс с Aspose.Pdf для .NET. Вы увидите, как редактировать словарь ресурсов страницы, задавать параметры прозрачности и режима наложения, а также записать обновлённый файл обратно на диск.

Работа с графическим состоянием позволяет управлять непрозрачностью обводки, непрозрачностью заливки и операциями наложения для каждого объекта отдельно. В примере ниже изменяется первая страница существующего PDF, добавляется новая запись ExtGState с именем `GS0` и сохраняется результат как `output.pdf`. Для этого не требуются внешние инструменты, кроме библиотеки Aspose.Pdf.

Вы также узнаете, как:

* Получить доступ к **ExtGState dictionary** ресурсов страницы.
* Создать **PDF graphics state dictionary** с ключами `CA`, `ca` и `BM`.
* Применить пользовательское состояние позже в потоке содержимого (опциональный шаг показан для полноты).

Учебник предполагает, что у вас есть базовая среда разработки .NET и ссылка на пакет Aspose.Pdf NuGet.

## Требования

* .NET 6.0 или новее (код также работает с .NET Framework 4.6+).
* Aspose.Pdf for .NET (устанавливается через `dotnet add package Aspose.Pdf`).
* Входной PDF‑файл, расположенный по пути `YOUR_DIRECTORY/input.pdf`.

## Шаг 1: Загрузка PDF‑документа

Первая операция открывает исходный PDF внутри блока `using`, поэтому файловый дескриптор освобождается автоматически.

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

**Почему это важно:** Загрузка документа создаёт представление в памяти, которое раскрывает страницы, ресурсы и низкоуровневые COS‑объекты, необходимые для редактирования графического состояния.

## Шаг 2: Получение первой страницы и её словаря ресурсов

Страница PDF хранит свои ресурсы (шрифты, изображения, графические состояния и т.д.) в словаре, прикреплённом к объекту страницы.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Объяснение:** `DictionaryEditor` предоставляет удобный индексированный доступ к базовому COS‑словарю. Свойство `Resources` содержит такие записи, как `Font`, `XObject` и `ExtGState`.

## Шаг 3: Доступ (или создание) к записи ExtGState

Ключ `ExtGState` может уже существовать. Если его нет, Aspose.Pdf создаёт пустой словарь для вас.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Почему этот шаг необходим:** **ExtGState dictionary** — место, где находятся пользовательские объекты графического состояния. Каждая запись позже ссылается по имени (например, `GS0`) внутри потоков содержимого.

## Шаг 4: Создание нового словаря графического состояния

Словарь графического состояния содержит параметры, влияющие на отрисовку. В этом примере мы задаём:

* `CA` – непрозрачность обводки (1 = полностью непрозрачно).
* `ca` – непрозрачность заливки (0.5 = 50 % прозрачности).
* `BM` – режим наложения (`Normal`).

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

**Понимание:** Ключи соответствуют спецификации PDF (§8.4.5). `CA` и `ca` управляют альфа‑константой для операций обводки и заполнения соответственно. `BM` выбирает режим наложения, используемый при рисовании.

## Шаг 5: Вставка пользовательского графического состояния под уникальным именем

Вы можете выбрать любое имя, которое не конфликтует с существующими записями. Здесь мы используем `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Результат:** Словарь ресурсов страницы теперь содержит запись `/GS0`, которую можно вызвать оператором `gs` в любом потоке содержимого.

## Опциональный Шаг 6: Применение пользовательского графического состояния к операции рисования

Если хотите увидеть эффект сразу, добавьте простой прямоугольник, использующий новое состояние.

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

**Объяснение:** `SetExtGraphicsState` вставляет оператор `gs` с именем `GS0`. Последующий прямоугольник заполняется с 50 % непрозрачностью благодаря заданному значению `ca`.

## Шаг 7: Сохранение изменённого PDF

Наконец, запишите обновлённый документ в новый файл.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Когда вы откроете `output.pdf` в просмотрщике PDF, любой контент, нарисованный с `GS0`, будет отображён с указанной прозрачностью и режимом наложения.

### Ожидаемый результат

* Файл `output.pdf` содержит оригинальные страницы и, если вы выполнили опциональный шаг, красный прямоугольник, отрисованный с 50 % прозрачностью.
* Словарь ресурсов страницы теперь включает запись, похожую на:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Это подтверждает, что **пользовательское графическое состояние** успешно добавлено.

## Часто задаваемые вопросы и особые случаи

| Вопрос | Ответ |
|----------|--------|
| **Что делать, если у страницы нет записи ExtGState?** | `DictionaryEditor["ExtGState"]` автоматически создаёт пустой словарь, поэтому вы можете безопасно добавлять записи без предварительной проверки. |
| **Можно ли переиспользовать одно и то же графическое состояние на нескольких страницах?** | Да. Создайте словарь один раз и добавьте ссылку в `/ExtGState` каждой страницы, либо добавьте одну и ту же запись в ресурсы каждой страницы. |
| **Нужно ли закрывать документ вручную?** | Оператор `using` освобождает объект `Document`, который сбрасывает все изменения и освобождает файловые дескрипторы. |
| **Какие режимы наложения поддерживаются?** | PDF 1.4+ определяет `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` и `Luminosity`. Любое из этих имён можно использовать в качестве значения ключа `BM`. |
| **Чем это отличается от использования высокоуровневого API?** | Высокоуровневое API (например, `PdfPage.AddImage`) скрывает графическое состояние. Редактирование COS‑словаря даёт тонкий контроль над параметрами отрисовки, которые недоступны через высокоуровневый API. |

## Итоги

Теперь вы знаете, как **создать пользовательское графическое состояние** в PDF с помощью Aspose.Pdf, редактировать словарь ExtGState, задавать параметры непрозрачности и режима наложения и сохранять изменения. Эта техника позволяет реализовать продвинутые эффекты рендеринга, такие как прозрачные наложения, пользовательские операции наложения и управление графикой на уровне отдельных объектов.

## Следующие шаги

* Исследуйте другие ключи графического состояния, такие как `LW` (толщина линии) или `LC` (окончание линии), чтобы дальше настраивать обводку. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Комбинируйте несколько пользовательских состояний для создания библиотеки переиспользуемых профилей рендеринга. *(secondary keyword: PDF graphics state dictionary)*
* Используйте оператор `SetExtGraphicsState` совместно с отрисовкой текста, чтобы создавать водяные знаки с контролируемой непрозрачностью. *(secondary keyword: PDF transparency settings)*
* Ознакомьтесь с документацией Aspose.Pdf по **low‑level COS manipulation** для более глубокого понимания внутренностей PDF. *(secondary keyword: modify PDF resources dictionary)*

Не стесняйтесь адаптировать код для многостраничных документов, разных значений непрозрачности или альтернативных режимов наложения. Эксперименты раскроют весь потенциал пользовательских графических состояний в ваших PDF‑рабочих процессах.

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы реализации в собственных проектах.

- [Как добавить графическое состояние в PDF и управлять прозрачностью с Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Добавить графическое состояние в PDF с Aspose.Pdf – пошаговое руководство](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [Как создать пустое графическое состояние в PDF с C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}