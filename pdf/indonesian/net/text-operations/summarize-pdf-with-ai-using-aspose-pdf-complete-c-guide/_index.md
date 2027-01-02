---
category: document-processing
date: 2027-01-01
description: Ringkas PDF dengan AI di C#. Panduan langkah demi langkah ini menunjukkan
  cara mengekstrak ringkasan dari PDF dan menyimpannya sebagai file PDF baru.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: id
lastmod: 2027-01-01
og_description: Ringkas PDF dengan AI di C#. Pelajari cara mengekstrak ringkasan dari
  PDF menggunakan Aspose.PDF AI dan OpenAI, kemudian simpan hasilnya sebagai PDF baru.
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: Ringkas PDF dengan AI – panduan lengkap C#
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
title: Ringkas PDF dengan AI menggunakan Aspose.PDF – panduan lengkap C#
url: /id/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# Ringkas PDF dengan AI menggunakan Aspose.PDF – panduan lengkap C#

Jika Anda perlu **meringkas PDF dengan AI**, tutorial ini memberi Anda solusi siap‑jalankan. Menggunakan Aspose.PDF AI bersama OpenAI, Anda dapat **mengekstrak ringkasan dari PDF** hanya dengan beberapa baris kode C#.

Anda akan melihat cara mengkonfigurasi klien OpenAI, menghasilkan ringkasan teks biasa, membuat versi PDF dari ringkasan tersebut, dan menulis hasilnya ke disk—tanpa perlu menyalin‑tempel secara manual.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* .NET 6.0 atau yang lebih baru terpasang (contoh ini menargetkan .NET 6)
* Lisensi Aspose.PDF AI (versi percobaan gratis cukup untuk pengembangan)
* Kunci API OpenAI (dapatkan dari portal OpenAI)
* Visual Studio 2022 atau IDE apa pun yang mendukung .NET 6

## Ringkas PDF dengan AI – implementasi langkah‑demi‑langkah

### Langkah 1: Buat proyek konsol .NET baru

Buka terminal dan jalankan:

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

Tambahkan paket NuGet yang diperlukan:

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

Paket-paket ini memberi Anda akses ke namespace `Aspose.Pdf.AI` dan klien resmi OpenAI .NET.

### Langkah 2: Tambahkan kode sumber lengkap

Ganti isi `Program.cs` dengan kode berikut. Kode ini mengikuti alur kerja yang tepat untuk **mengekstrak ringkasan dari PDF** dan secara opsional menulis ringkasan kembali ke file PDF.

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

#### Mengapa setiap bagian penting

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` membuat klien yang sepenuhnya terautentikasi. Membungkusnya dalam blok `using` akan membuang sumber daya HTTP yang mendasarinya.
* **Temperature** – `0.5` memberikan campuran seimbang antara akurasi faktual dan sedikit kreativitas, yang cocok untuk ringkasan dokumen.
* **`WithDocument`** – Menerima jalur file, `Stream`, atau teks mentah. Menyediakan jalur file adalah cara paling sederhana untuk **mengekstrak ringkasan dari PDF**.
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – Yang pertama mengembalikan teks biasa, yang kedua mengembalikan `Aspose.Pdf.Document` yang siap disimpan. Gunakan yang sesuai dengan alur kerja Anda.
* **`SaveSummaryAsync`** – Menulis ringkasan PDF ke disk secara asynchronous, menjaga UI tetap responsif pada aplikasi yang lebih besar.

### Langkah 3: Jalankan program

1. Buat folder bernama `Data` di dalam direktori proyek (kode juga akan membuatnya secara otomatis).  
2. Salin PDF yang ingin Anda ringkas ke dalam `Data/input.pdf`.  
3. Jalankan aplikasi:

```bash
dotnet run
```

Anda akan melihat ringkasan teks biasa dicetak ke konsol dan file `Summary_out.pdf` baru di folder yang sama.

#### Output konsol yang diharapkan

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

Membuka `Summary_out.pdf` menampilkan ringkasan yang sama dalam format dokumen PDF.

## Variasi umum dan kasus tepi

| Situasi | Cara menyesuaikan kode |
|-----------|-----------------------|
| **Large PDFs (>10 MB)** | Buka `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) dan berikan stream ke `WithDocument(stream)` untuk menghindari memuat seluruh file ke memori. |
| **Custom prompt** | Tambahkan `.WithPrompt("Summarize the executive highlights only:")` ke opsi untuk mengarahkan AI ke gaya tertentu. |
| **Different model** | Tambahkan `.WithModel("gpt-4o-mini")` jika Anda membutuhkan model yang lebih murah atau lebih cepat. |
| **No PDF output needed** | Hilangkan `GetSummaryDocumentAsync` dan `SaveSummaryAsync`; hasil teks biasa biasanya cukup untuk pencatatan atau pemrosesan lebih lanjut. |

## Tips profesional

* **Reuse the OpenAI client** – Jika Anda perlu merangkum banyak PDF dalam satu run, buat klien sekali di luar 

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara menginisialisasi klien OpenAI API di C# dengan Aspose.Pdf.AI dan merangkum PDF dengan AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Cara Mengekstrak & Menyimpan Halaman PDF Spesifik Menggunakan Aspose.PDF untuk .NET - Panduan Komprehensif](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)
- [Mengekstrak Nilai Field PDF Menggunakan Aspose.PDF untuk .NET: Panduan Langkah-demi-Langkah](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)