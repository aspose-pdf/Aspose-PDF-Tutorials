---
category: document-processing
date: 2027-01-01
description: Добавьте текстовое поле в PDF с помощью Aspose.PDF для .NET. Узнайте,
  как загрузить существующий PDF, создать поле формы PDF и сохранить обновлённый документ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add textbox to pdf
- create pdf form field
- load existing pdf
- save updated pdf
- how to add textbox
language: ru
lastmod: 2027-01-01
og_description: Добавьте текстовое поле в PDF с помощью Aspose.PDF для .NET. Это руководство
  показывает, как загрузить существующий PDF, создать поле формы и сохранить обновлённый
  файл.
og_image_alt: Screenshot of a textbox added to a PDF form using Aspose.PDF
og_title: Добавить текстовое поле в PDF с Aspose.PDF – полный учебник C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Add textbox to PDF using Aspose.PDF for .NET. Learn how to load an
    existing PDF, create a PDF form field, and save the updated document.
  headline: Add textbox to PDF with Aspose.PDF in C# – step‑by‑step guide
  type: TechArticle
tags:
- PDF
- Aspose.PDF
- C#
- FormField
title: Добавить текстовое поле в PDF с помощью Aspose.PDF на C# – пошаговое руководство
url: /ru/net/programming-with-forms/add-textbox-to-pdf-with-aspose-pdf-in-c-step-by-step-guide/
---

# Добавить текстовое поле в PDF с помощью Aspose.PDF на C#

Если вам нужно **добавить текстовое поле в PDF** программно, это руководство проведёт вас через весь процесс с использованием Aspose.PDF для .NET. Вы узнаете, как **загрузить существующий PDF**, создать **поле формы PDF**, и **сохранить обновлённый PDF** всего несколькими вызовами API.

Вы увидите полностью рабочий пример, поймёте, почему каждый вызов важен, и получите советы по работе с несколькими виджетами, разными страницами и типичными подводными камнями. Внешняя документация не требуется — всё, что нужно, находится здесь.

## Чего вы научитесь

- Как **безопасно загрузить существующий PDF**.  
- Как **создать поле формы PDF** (`TextBoxField`).  
- Как добавить дополнительные аннотации‑виджеты, чтобы одно и то же текстовое поле отображалось в нескольких местах.  
- Правильный способ **сохранить обновлённый PDF** без повреждения документа.  
- Практические советы по производительности, безопасности и стилизации.

**Требования**: Visual Studio 2022 (или новее), .NET 6 или новее, и лицензия Aspose.PDF for .NET (бесплатная trial‑версия подходит для обучения).

---

## Добавить текстовое поле в PDF – шаг 1: загрузить существующий документ

Первая операция открывает исходный файл. Aspose.PDF считывает PDF в память, чтобы вы могли манипулировать его объектами.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

 // Load an existing PDF (or create a new one if the file does not exist)
Document document = new Document(@"C:\PDFs\input.pdf");
```

**Почему это важно** – Загрузка файла создаёт объект `Document`, содержащий страницы, ресурсы и внутреннюю коллекцию форм. Если файл отсутствует, Aspose.PDF бросит `FileNotFoundException`, поэтому проверьте путь.

### Визуальная проверка

Ниже показан скриншот PDF после загрузки, но до внесения изменений.

![Пример добавления текстового поля в PDF](add-textbox-to-pdf.png "Пример добавления текстового поля в PDF")

*Alt text: “Пример добавления текстового поля в PDF” усиливает основной ключевой запрос для доступности и SEO.*

---

## Создать поле формы PDF – шаг 2: определить текстовое поле

Текстовое поле в PDF представлено классом `TextBoxField`. Необходимо указать его расположение, размер и уникальное частичное имя.

```csharp
// Create a TextBoxField with its primary widget (first appearance)
TextBoxField textBox = new TextBoxField(
    document.Pages[1],                     // 1‑based page index
    new Rectangle(100, 700, 300, 720))    // lower‑left (x,y) – upper‑right (x,y)
{
    PartialName = "myTextBox"
};
```

**Почему мы задаём эти свойства**

* `document.Pages[1]` – размещает поле на первой странице.  
* `Rectangle` – определяет координаты нижнего‑левого и верхнего‑правого углов; изменяйте их для позиционирования поля.  
* `PartialName` – идентификатор, используемый при отправке данных формы; должен быть уникальным в документе.

Если требуется разместить поле на другой странице, замените `Pages[1]` на соответствующий индекс.

---

## Добавить дополнительные аннотации‑виджеты (необязательно) – шаг 3

Одно поле формы может иметь несколько визуальных представлений, называемых **виджетами**. Добавление виджетов позволяет одному и тому же текстовому полю появляться в разных местах без дублирования данных.

```csharp
// Widget 1 – second appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 650, 300, 670)));

// Widget 2 – third appearance
textBox.Widgets.Add(
    new WidgetAnnotation(document.Pages[1],
        new Rectangle(100, 600, 300, 620)));
```

**Когда использовать виджеты**

* **Повторяющиеся поля** – контракты, где одна и та же информация появляется на нескольких страницах.  
* **Разные визуальные стили** – можно изменить цвет границы или фон у каждого виджета, не затрагивая базовые данные.

Если нужен только один текстовый блок, этот шаг можно пропустить.

---

## Сохранить обновлённый PDF – шаг 4: записать изменения на диск

После настройки поля (и при необходимости виджетов) добавьте поле в коллекцию форм документа и сохраните файл.

```csharp
// Register the textbox with the document’s AcroForm
document.Form.Add(textBox);

// Save the updated PDF
document.Save(@"C:\PDFs\output.pdf");
```

**Почему мы вызываем `Form.Add` перед `Save`** – Коллекция `Form` хранит все интерактивные элементы. Добавление поля регистрирует его в словаре AcroForm документа. Если вызвать `Save` без добавления поля, PDF будет записан без изменений.

---

## Полный, исполняемый пример

Скопируйте, вставьте и запустите код ниже, чтобы увидеть полностью рабочий процесс в действии.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

class Program
{
    static void Main()
    {
        // 1. Load the source PDF
        Document document = new Document(@"C:\PDFs\input.pdf");

        // 2. Create a textbox field with its primary widget
        TextBoxField textBox = new TextBoxField(
            document.Pages[1],
            new Rectangle(100, 700, 300, 720))
        {
            PartialName = "myTextBox"
        };

        // 3. (Optional) Add extra widget annotations for additional appearances
        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 650, 300, 670)));

        textBox.Widgets.Add(
            new WidgetAnnotation(document.Pages[1],
                new Rectangle(100, 600, 300, 620)));

        // 4. Register the textbox with the form collection
        document.Form.Add(textBox);

        // 5. Save the updated PDF
        document.Save(@"C:\PDFs\output.pdf");

        Console.WriteLine("Textbox added and PDF saved successfully.");
    }
}
```

**Ожидаемый результат** – После выполнения программы `output.pdf` содержит три одинаковых текстовых поля с именем `myTextBox`. Открытие файла в Adobe Acrobat Reader показывает, что ввод текста в любой из экземпляров обновляет все остальные, подтверждая, что виджеты используют одно и то же значение.

---

## Часто задаваемые вопросы и особые случаи

| Вопрос | Ответ |
|----------|--------|
| *Можно ли добавить текстовое поле в PDF, в котором нет существующей формы?* | Да. Добавление первого поля автоматически создаёт словарь AcroForm. |
| *Что делать, если PDF содержит несколько страниц?* | Используйте `document.Pages[n]`, где `n` — номер целевой страницы. Один и тот же `TextBoxField` можно переиспользовать на разных страницах, добавляя виджеты к каждой из них. |
| *Как задать значение по умолчанию?* | Присвойте `textBox.Value = "Default text";` перед вызовом `document.Form.Add`. |
| *Нужна ли лицензия для работы этого кода?* | trial‑лицензия подходит для разработки и тестирования. Для продакшн‑использования требуется покупка лицензии, чтобы убрать водяной знак оценки. |
| *Что насчёт соответствия PDF/A?* | После добавления полей вызовите `document.Convert(new PdfAConversionOptions(PdfAStandard.PdfA1b));` перед сохранением. |

---

## Профессиональные советы

- **Performance** – При обработке большого количества PDF повторно используйте один `

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Add Textbox Field Aspose Pdf Net](/pdf/spanish/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/german/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/french/net/forms-annotations/add-textbox-field-aspose-pdf-net/)