---
category: general
date: 2027-01-01
description: Создайте цифровую подпись PDF с помощью Aspose.Pdf на C#. Добавьте поле
  подписи, подпишите документ и настройте алгоритм хеширования за считанные минуты.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create digital signature pdf
- sign pdf document
- add signature field pdf
- how to sign pdf
- how to add signature
language: ru
lastmod: 2027-01-01
og_description: Создайте цифровую подпись PDF в C#. Этот учебник показывает, как добавить
  поле подписи, подписать PDF и реализовать пользовательский алгоритм хеширования.
og_image_alt: Screenshot showing a PDF page with a created digital signature field
  in the bottom‑right corner
og_title: Создание цифровой подписи PDF с Aspose.Pdf – пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Create digital signature PDF using Aspose.Pdf in C#. Add a signature
    field, sign the document, and customize the hash algorithm in minutes.
  headline: How to create digital signature PDF with Aspose.Pdf in C#
  type: TechArticle
- description: Create digital signature PDF using Aspose.Pdf in C#. Add a signature
    field, sign the document, and customize the hash algorithm in minutes.
  name: How to create digital signature PDF with Aspose.Pdf in C#
  steps:
  - name: Load the PDF document you want to sign
    text: '```csharp using Aspose.Pdf; using Aspose.Pdf.Signature;'
  - name: Add a signature field to a page
    text: '```csharp // Define the rectangle where the visual appearance of the signature
      will be placed. // Parameters are (lower‑left X, lower‑left Y, upper‑right X,
      upper‑right Y) in points. Rectangle signatureRect = new Rectangle(100, 100,
      200, 150);'
  - name: Attach a custom hash calculation handler (optional but recommended)
    text: If you need to enforce a specific hashing algorithm—e.g., SHA‑256 with a
      pre‑processing step—you can supply your own logic via the `CustomSignHash` event.
  - name: Sign the PDF document
    text: 'Replace the placeholder parameters with your actual signing credentials.
      Aspose.Pdf supports several signing mechanisms: a PFX file, a certificate from
      the Windows store, or a PKCS#7 container.'
  - name: Save the signed PDF
    text: '```csharp // Save the signed PDF to a new file doc.Save(@"YOUR_DIRECTORY\output.pdf");
      ```'
  - name: Full working example
    text: Below is the complete program you can copy into a console‑application project.
      It includes all necessary `using` directives and basic error handling.
  type: HowTo
tags:
- digital signature
- PDF
- C#
- Aspose.Pdf
- document security
title: Как создать цифровую подпись PDF с помощью Aspose.Pdf на C#
url: /ru/net/programming-with-security-and-signatures/how-to-create-digital-signature-pdf-with-aspose-pdf-in-c/
---

# Как создать PDF с цифровой подписью с помощью Aspose.Pdf на C#

Если вам нужно **программно создавать PDF‑файлы с цифровой подписью**, это руководство покажет, как это сделать. Вы научитесь добавлять поле подписи, подписывать PDF‑документ и при желании подключать собственный расчёт хеша, чтобы подпись соответствовала вашим политикам безопасности.

Подписание PDF‑файлов — распространённая потребность для систем выставления счетов, платформ управления контрактами и любых рабочих процессов, требующих необратимости. К концу этого урока у вас будет полностью готовый, исполняемый проект на C#, генерирующий подписанный PDF, готовый к распространению.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 SDK или более новая версия  
* Visual Studio 2022 (подойдёт Community) или любая другая IDE по вашему выбору  
* Действующая лицензия Aspose.Pdf for .NET (бесплатная пробная версия подходит для тестов)  
* PDF‑файл `input.pdf`, размещённый в папке, к которой вы сможете обратиться из кода  

Если вы не знакомы с Aspose.Pdf, см. официальное [Aspose.Pdf for .NET Руководство по началу работы] для получения деталей установки.

## Создание PDF с цифровой подписью — пошагово

Процесс состоит из пяти логических шагов:

1. Загрузить PDF, который нужно подписать.  
2. Добавить поле подписи на нужную страницу.  
3. (Опционально) Подключить обработчик пользовательского расчёта хеша.  
4. Подписать PDF‑документ.  
5. Сохранить подписанный PDF.

Каждый шаг подробно объясняется ниже, вместе с точным кодом, который вам понадобится.

### Шаг 1: Загрузить PDF‑документ, который нужно подписать

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Signature;

// Load the existing PDF file
Document doc = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**Почему это важно:** `Document` — точка входа для любой операции Aspose.Pdf. Загрузка файла в первую очередь даёт доступ к его страницам, ресурсам и метаданным, которые позже будет «запирать» механизм подписи.

### Шаг 2: Добавить поле подписи на страницу

```csharp
// Define the rectangle where the visual appearance of the signature will be placed.
// Parameters are (lower‑left X, lower‑left Y, upper‑right X, upper‑right Y) in points.
Rectangle signatureRect = new Rectangle(100, 100, 200, 150);

// Create a signature field on the first page (page numbers are 1‑based)
SignatureField signatureField = new SignatureField(doc, signatureRect)
{
    // Optional: give the field a name for later reference
    Name = "DigitalSignature1"
};

// Add the field to the document’s form collection
doc.Form.Add(signatureField, 1);
```

**Почему это важно:** Добавление поля подписи определяет, где будет отображаться видимая подпись. Координаты прямоугольника используют систему координат PDF (начало в левом нижнем углу). Скорректируйте значения под ваш макет.

### Шаг 3: Подключить обработчик пользовательского расчёта хеша (опционально, но рекомендуется)

Если необходимо принудительно использовать определённый алгоритм хеширования — например, SHA‑256 с предварительной обработкой — вы можете предоставить свою логику через событие `CustomSignHash`.

```csharp
signatureField.CustomSignHash += (sender, args) =>
{
    // Compute the hash over the entire document byte array
    using var ms = new MemoryStream();
    doc.Save(ms);
    byte[] documentBytes = ms.ToArray();

    using var sha256 = System.Security.Cryptography.SHA256.Create();
    args.Hash = sha256.ComputeHash(documentBytes);
};
```

**Почему это важно:** По умолчанию Aspose.Pdf использует встроенный алгоритм хеширования. Переопределив его, вы сможете соответствовать нормативным требованиям или интегрировать внешнее решение HSM (Hardware Security Module). Это часть **how to sign pdf**, которую многие разработчики упускают из виду.

### Шаг 4: Подписать PDF‑документ

Замените параметры‑заполнители вашими реальными учётными данными для подписи. Aspose.Pdf поддерживает несколько механизмов подписи: файл PFX, сертификат из хранилища Windows или контейнер PKCS#7.

```csharp
// Path to the signing certificate (PFX) and its password
string certPath = @"YOUR_DIRECTORY\mycert.pfx";
string certPassword = "yourPassword";

// Sign the field using the certificate
signatureField.Sign(certPath, certPassword);
```

**Почему это важно:** Вызов **sign pdf document** завершает процесс создания цифровой подписи. Aspose.Pdf записывает словарь криптографической подписи, фиксирует подписанные байты и внедряет визуальное представление, определённое ранее.

### Шаг 5: Сохранить подписанный PDF

```csharp
// Save the signed PDF to a new file
doc.Save(@"YOUR_DIRECTORY\output.pdf");
```

**Почему это важно:** Сохранение создаёт новый файл, содержащий цифровую подпись, при этом оригинальный `input.pdf` остаётся нетронутым — это удобно для аудита.

### Полный рабочий пример

Ниже приведена полная программа, которую можно скопировать в проект консольного приложения. В ней включены все необходимые директивы `using` и базовая обработка ошибок.



## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Создать и подписать PDF с пользовательской цифровой подписью в C# с использованием Aspose.PDF](/pdf/english/net/programming-with-security-and-signatures/save-signed-pdf-with-a-custom-digital-signature-in-c/)
- [Добавить цифровую подпись в PDF на C# — Полное руководство](/pdf/english/net/digital-signatures/add-digital-signature-pdf-in-c-complete-guide/)
- [Как проверить цифровую подпись PDF в C# — Полное руководство](/pdf/english/net/programming-with-security-and-signatures/how-to-check-pdf-digital-signature-in-c-complete-guide/)