---
category: general
date: 2026-02-12
description: Оптимизируйте изображения PDF, чтобы быстро уменьшить размер PDF‑файла.
  Узнайте, как сохранить оптимизированный PDF и сжать изображения PDF с помощью Aspose.Pdf
  в C#.
draft: false
keywords:
- optimize pdf images
- reduce pdf file size
- save optimized pdf
- how to reduce pdf size
- how to compress pdf images
language: ru
og_description: Оптимизируйте изображения PDF, чтобы уменьшить размер файла. Это руководство
  показывает, как сохранять оптимизированный PDF и эффективно сжимать изображения
  PDF.
og_title: Оптимизировать изображения PDF – уменьшить размер PDF‑файла с помощью C#
tags:
- pdf
- csharp
- aspose
- image-compression
title: Оптимизировать изображения PDF – уменьшить размер PDF‑файла с помощью C#
url: /ru/net/performance-optimization/optimize-pdf-images-reduce-pdf-file-size-with-c/
---

# Оптимизация изображений PDF – уменьшение размера PDF‑файла с помощью C#

Когда‑то вам нужно **оптимизировать изображения PDF**, но документы всё равно тяжёлые? Оптимизация изображений PDF может убрать мегабайты из файла, сохраняя ожидаемое визуальное качество. В этом руководстве вы узнаете простой способ **уменьшить размер PDF‑файла**, **сохранить оптимизированный PDF** и получить ответ на часто задаваемый вопрос «**как сжать изображения PDF**», который интересует многих разработчиков.

Мы пройдём через полностью готовый пример, использующий библиотеку Aspose.Pdf. К концу вы сможете вставить код в любой .NET‑проект, запустить его и увидеть заметно меньший PDF — без внешних инструментов.

## Что вы узнаете

* Как загрузить существующий PDF с помощью Aspose.Pdf.  
* Какие параметры оптимизации дают без потерь сжатие JPEG.  
* Точные шаги для **сохранения оптимизированного PDF** в новое место.  
* Советы по проверке сохранения качества изображения после сжатия.

### Предварительные требования

* .NET 6.0 или новее (API также работает с .NET Framework 4.6+).  
* Действительная лицензия Aspose.Pdf for .NET или бесплатный оценочный ключ.  
* Исходный PDF, содержащий растровые изображения (техника особенно полезна для сканированных документов или отчётов с большим количеством изображений).

Если чего‑то не хватает, установите пакет NuGet прямо сейчас:

```bash
dotnet add package Aspose.Pdf
```

> **Pro tip:** Бесплатная пробная версия добавляет небольшую водяную метку; лицензированная версия полностью её убирает.

---

## Оптимизация изображений PDF с Aspose.Pdf  

Ниже полный код программы, который можно скопировать и вставить в консольное приложение. Он делает всё: от загрузки исходного файла до записи сжатой версии.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Optimization;

class Program
{
    static void Main()
    {
        // 👉 Step 1: Load the PDF document you want to optimize
        // Replace YOUR_DIRECTORY with the actual folder path on your machine.
        using (var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf"))
        {
            // 👉 Step 2: Create optimization options and choose lossless JPEG compression for images
            var optimizationOptions = new PdfOptimizationOptions
            {
                // Lossless JPEG keeps visual fidelity while still shrinking the file.
                ImageCompression = ImageCompressionMode.JpegLossless
            };

            // 👉 Step 3: Apply the optimization settings to the document
            pdfDocument.Optimize(optimizationOptions);

            // 👉 Step 4: Save the optimized PDF to a new file
            pdfDocument.Save(@"YOUR_DIRECTORY\optimized.pdf");
        }

        Console.WriteLine("✅ PDF images optimized! Check YOUR_DIRECTORY for optimized.pdf");
    }
}
```

### Почему без потерь JPEG?

* **Сохранение качества** — В отличие от агрессивных lossy‑режимов, вариант без потерь сохраняет каждый пиксель, поэтому ваши сканированные счета остаются чёткими.  
* **Сокращение размера** — Даже без удаления данных, энтропийное кодирование JPEG обычно уменьшает потоки изображений на 30‑50 %. Это идеальный компромисс, когда нужно **уменьшить размер PDF‑файла** без потери читаемости.

---

## Уменьшение размера PDF‑файла за счёт сжатия изображений  

Если хотите проверить, дают ли другие режимы сжатия больший эффект, Aspose.Pdf поддерживает несколько альтернатив:

| Режим | Типичное уменьшение размера | Визуальное влияние |
|------|----------------------------|--------------------|
| **JpegLossy** | 50‑70 % | Заметные артефакты на изображениях низкого разрешения |
| **Flate** | 20‑40 % | Без потерь, но менее эффективно для фотографий |
| **CCITT** | До 80 % (только чёрно‑белые) | Только для монохромных сканов |

Вы можете заменить `ImageCompressionMode.JpegLossless` на любой из перечисленных, но помните о компромиссе: **как ещё уменьшить размер PDF** часто означает принятие некоторой потери качества.

```csharp
optimizationOptions.ImageCompression = ImageCompressionMode.JpegLossy; // for aggressive reduction
```

---

## Сохранение оптимизированного PDF на диск  

Метод `PdfDocument.Save` перезаписывает файл или создаёт новый. Если хотите оставить оригинал нетронутым (рекомендованная практика при **сохранении оптимизированного PDF**), всегда сохраняйте в другой путь — как показано в примере.

> **Note:** Оператор `using` гарантирует корректное освобождение ресурсов документа, мгновенно освобождая файловые дескрипторы. Пропуск этого шага может заблокировать исходный файл и вызвать загадочные ошибки «file in use».

---

## Проверка результата  

После выполнения программы у вас будет два файла:

* `input.pdf` — оригинал, возможно, несколько мегабайт.  
* `optimized.pdf` — уменьшенная версия.

Быстро проверить разницу в размере можно однострочником в PowerShell:

```powershell
Get-Item "YOUR_DIRECTORY\*.pdf" | Select-Object Name, Length
```

Если сокращение не соответствует ожиданиям, рассмотрите следующие **крайние случаи**:

1. **Векторная графика** — На неё не влияет сжатие изображений. Используйте `Optimize` с `RemoveUnusedObjects = true`, чтобы убрать скрытые элементы.  
2. **Уже сжатые изображения** — JPEG, уже находящиеся на максимальном уровне сжатия, мало уменьшаются. Преобразование их в PNG, а затем применение безпотерьного JPEG может помочь.  
3. **Сканы высокого разрешения** — Понижение DPI перед сжатием может дать значительные экономии. Aspose позволяет задать `Resolution` в `PdfOptimizationOptions`.

```csharp
optimizationOptions.ImageResolution = 150; // downsample to 150 DPI
```

---

## Полный рабочий пример (все шаги в одном файле)

Для тех, кто любит видеть всё в одном файле, представляем полную программу ещё раз, на этот раз с закомментированными опциональными настройками:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Optimization;

class OptimizePdfImagesDemo
{
    static void Main()
    {
        // Path variables – adjust to your environment
        string inputPath  = @"C:\Temp\input.pdf";
        string outputPath = @"C:\Temp\optimized.pdf";

        // Load the PDF
        using (var doc = new Document(inputPath))
        {
            // Set up optimization options
            var opts = new PdfOptimizationOptions
            {
                ImageCompression   = ImageCompressionMode.JpegLossless,
                // Uncomment to try a more aggressive mode:
                // ImageCompression = ImageCompressionMode.JpegLossy,
                // Uncomment to downsample images (helps with huge scans):
                // ImageResolution = 150,
                RemoveUnusedObjects = true   // cleans up hidden streams
            };

            // Apply options
            doc.Optimize(opts);

            // Save the new file
            doc.Save(outputPath);
        }

        Console.WriteLine($"✅ Optimized PDF saved to: {outputPath}");
    }
}
```

Запустите приложение, откройте оба PDF‑файла рядом и увидите одинаковую раскладку страниц — только размер файла уменьшился.

---

## 🎉 Заключение  

Теперь вы знаете, как **оптимизировать изображения PDF** с помощью Aspose.Pdf, что напрямую помогает **уменьшить размер PDF‑файла**, **сохранить оптимизированный PDF** и ответить на классический вопрос «**как сжать изображения PDF**». Суть проста: выбрать правильный `ImageCompressionMode`, при необходимости выполнить downsampling и позволить Aspose выполнить тяжёлую работу.

Готовы к следующему шагу? Попробуйте сочетать этот подход с:

* **Извлечением текста из PDF** — для создания поисковых архивов.  
* **Пакетной обработкой** — цикл по папке PDF‑файлов для автоматической массовой оптимизации.  
* **Облачным хранилищем** — загрузка оптимизированных файлов в Azure Blob или AWS S3 для экономии места.

Попробуйте, поиграйте с параметрами и наблюдайте, как ваши PDF‑файлы уменьшаются без потери качества. Приятного кодинга!  

![Скриншот, показывающий размеры файлов до и после оптимизации изображений PDF](/images/optimize-pdf-images-example.png)
