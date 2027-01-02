---
category: document-processing
date: 2027-01-01
description: Сводка PDF с ИИ на C#. Это пошаговое руководство показывает, как извлечь
  резюме из PDF и сохранить его как новый PDF‑файл.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: ru
lastmod: 2027-01-01
og_description: Сводка PDF с помощью ИИ на C#. Узнайте, как извлечь краткое содержание
  из PDF с использованием Aspose.PDF AI и OpenAI, а затем сохранить результат в новый
  PDF.
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: Сводка PDF с ИИ – полное руководство по C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  headline: Summarize PDF with AI using Aspose.PDF – complete C# guide
  type: TechArticle
- description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  name: Summarize PDF with AI using Aspose.PDF – complete C# guide
  steps:
  - name: Create a new .NET console project
    text: 'Open a terminal and run:'
  - name: Add the complete source code
    text: Replace the content of `Program.cs` with the following code. It follows
      the exact workflow needed to **extract summary from PDF** and optionally write
      the summary back to a PDF file.
  - name: Run the program
    text: '1. Create a folder named `Data` inside the project directory (the code
      will also create it automatically). 2. Copy the PDF you want to summarize into
      `Data/input.pdf`. 3. Execute the application:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- OpenAI
- AI
title: Резюмирование PDF с помощью ИИ и Aspose.PDF – полное руководство по C#
url: /ru/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# Сводка PDF с помощью ИИ с использованием Aspose.PDF – полное руководство на C#

Если вам нужно **свести PDF с помощью ИИ**, этот учебник предоставляет готовое к запуску решение. Используя Aspose.PDF AI совместно с OpenAI, вы можете **извлечь резюме из PDF** всего в несколько строк кода на C#.

Вы увидите, как настроить клиент OpenAI, сгенерировать текстовое резюме, создать PDF‑версию этого резюме и записать результат на диск — без ручного копирования‑вставки.

## Необходимые условия

* .NET 6.0 или новее установлен (пример ориентирован на .NET 6)  
* Лицензия Aspose.PDF AI (бесплатная пробная версия подходит для разработки)  
* Ключ API OpenAI (получите его в портале OpenAI)  
* Visual Studio 2022 или любая IDE, поддерживающая .NET 6  

## Сводка PDF с помощью ИИ – пошаговая реализация

### Шаг 1: Создайте новый консольный проект .NET

Откройте терминал и выполните:

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

Добавьте необходимые пакеты NuGet:

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

Эти пакеты предоставляют доступ к пространству имён `Aspose.Pdf.AI` и официальному клиенту OpenAI для .NET.

### Шаг 2: Добавьте полный исходный код

Замените содержимое `Program.cs` следующим кодом. Он реализует точный рабочий процесс, необходимый для **извлечения резюме из PDF**, и при желании записывает резюме обратно в файл PDF.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.AI;
using OpenAI;
using OpenAI.Authentication;
using System;
using System.IO;
using System.Threading.Tasks;

namespace PdfSummarizer
{
    class Program
    {
        // Replace this with your actual OpenAI key.
        private const string ApiKey = "YOUR_OPENAI_API_KEY";

        static async Task Main(string[] args)
        {
            try
            {
                await SummarizeDocumentAsync();
                Console.WriteLine("\nSummarization completed successfully.");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Demonstrates how to summarize a PDF with AI and optionally save the summary as a PDF.
        /// </summary>
        private static async Task SummarizeDocumentAsync()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Prepare input and output folders
            // -----------------------------------------------------------------
            string dataDir = Path.Combine(Directory.GetCurrentDirectory(), "Data");
            Directory.CreateDirectory(dataDir); // Ensure the folder exists.

            // The PDF you want to summarize.
            string inputPdfPath = Path.Combine(dataDir, "input.pdf");

            if (!File.Exists(inputPdfPath))
                throw new FileNotFoundException($"Input file not found: {inputPdfPath}");

            // -----------------------------------------------------------------
            // 2️⃣ Initialise the OpenAI client (real API call)
            // -----------------------------------------------------------------
            using var openAiClient = new OpenAIClient(new OpenAIAuthentication(ApiKey));

            // -----------------------------------------------------------------
            // 3️⃣ Configure the summary copilot options
            // -----------------------------------------------------------------
            var options = OpenAISummaryCopilotOptions.Create()
                .WithTemperature(0.5)          // 0 = deterministic, 1 = very creative
                .WithDocument(inputPdfPath);   // Pass the PDF file path

            // -----------------------------------------------------------------
            // 4️⃣ Create the summary copilot instance
            // -----------------------------------------------------------------
            ISummaryCopilot summaryCopilot = AICopilotFactory.CreateSummaryCopilot(openAiClient, options);

            // -----------------------------------------------------------------
            // 5️⃣ Retrieve the plain‑text summary
            // -----------------------------------------------------------------
            string summaryText = await summaryCopilot.GetSummaryAsync();
            Console.WriteLine("=== Text Summary ===");
            Console.WriteLine(summaryText);

            // -----------------------------------------------------------------
            // 6️⃣ (Optional) Get the summary as a PDF document
            // -----------------------------------------------------------------
            Document summaryPdf = await summaryCopilot.GetSummaryDocumentAsync();

            // -----------------------------------------------------------------
            // 7️⃣ Save the PDF summary
            // -----------------------------------------------------------------
            string outputPdfPath = Path.Combine(dataDir, "Summary_out.pdf");
            await summaryCopilot.SaveSummaryAsync(outputPdfPath);
            Console.WriteLine($"\nPDF summary saved to: {outputPdfPath}");
        }
    }
}
```

#### Почему каждый элемент важен

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` создаёт полностью аутентифицированный клиент. Оборачивание его в блок `using` освобождает связанные HTTP‑ресурсы.  
* **Temperature** – `0.5` обеспечивает сбалансированное сочетание точности фактов и небольшого креативного отклонения, что хорошо подходит для суммирования документов.  
* **`WithDocument`** – Принимает путь к файлу, `Stream` или необработанный текст. Передача пути — самый простой способ **извлечь резюме из PDF**.  
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – Первый возвращает обычный текст, второй — готовый к сохранению объект `Aspose.Pdf.Document`. Используйте тот, который лучше вписывается в ваш процесс.  
* **`SaveSummaryAsync`** – Асинхронно записывает PDF‑резюме на диск, сохраняя отзывчивость UI в более крупных приложениях.  

### Шаг 3: Запустите программу

1. Создайте папку `Data` внутри каталога проекта (код также создаст её автоматически).  
2. Скопируйте PDF, который нужно суммировать, в `Data/input.pdf`.  
3. Выполните приложение:

```bash
dotnet run
```

Вы должны увидеть текстовое резюме, выведенное в консоль, и новый файл `Summary_out.pdf` в той же папке.

#### Ожидаемый вывод в консоли

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

Открытие `Summary_out.pdf` отображает то же резюме, отформатированное как PDF‑документ.

## Распространённые варианты и крайние случаи

| Ситуация | Как адаптировать код |
|-----------|-----------------------|
| **Большие PDF (>10 МБ)** | Откройте `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) и передайте поток в `WithDocument(stream)`, чтобы избежать загрузки всего файла в память. |
| **Пользовательский запрос** | Добавьте `.WithPrompt("Summarize the executive highlights only:")` к параметрам, чтобы направить ИИ к определённому стилю. |
| **Другая модель** | Добавьте `.WithModel("gpt-4o-mini")`, если нужна более дешёвая или быстрая модель. |
| **PDF‑вывод не требуется** | Опустите `GetSummaryDocumentAsync` и `SaveSummaryAsync`; часто достаточно текстового результата для логирования или дальнейшей обработки. |

## Профессиональные советы

* **Повторное использование клиента OpenAI** – Если нужно суммировать множество PDF за один запуск, создайте клиент один раз вне ...

## Что стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как инициализировать клиент OpenAI API в C# с Aspose.Pdf.AI и суммировать PDF с помощью ИИ](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Как извлечь и сохранить определённые страницы PDF с помощью Aspose.PDF для .NET — Полное руководство](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [Извлечение значений полей PDF с помощью Aspose.PDF для .NET: пошаговое руководство](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)