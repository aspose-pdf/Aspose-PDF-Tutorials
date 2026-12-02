---
category: general
date: 2026-12-02
description: Buat klien OpenAI dalam C# dan rangkum PDF dengan AI menggunakan Aspose.Pdf.AI.
  Pelajari cara menghasilkan ringkasan PDF dan mengonversi PDF menjadi ringkasan dalam
  hitungan menit.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: id
lastmod: 2026-12-02
og_description: Buat klien OpenAI dalam C# dan rangkum PDF dengan AI. Tutorial ini
  menunjukkan cara menghasilkan ringkasan PDF dan mengonversi PDF menjadi ringkasan
  menggunakan Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Buat klien OpenAI dan rangkum PDF dengan AI – panduan lengkap C#
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Create OpenAI client in C# and summarize PDF with AI using Aspose.Pdf.AI.
    Learn to generate PDF summary and convert PDF to summary in minutes.
  headline: How to create OpenAI client and summarize PDF with AI
  type: TechArticle
tags:
- OpenAI
- PDF
- C#
- Aspose.Pdf.AI
title: Cara membuat klien OpenAI dan merangkum PDF dengan AI
url: /id/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat klien OpenAI dan meringkas PDF dengan AI

Jika Anda perlu **membuat klien OpenAI** dalam proyek .NET, panduan ini menunjukkan secara tepat cara melakukannya dan kemudian menggunakan klien untuk **meringkas PDF dengan AI**. Anda akan mendapatkan dokumen ringkasan yang singkat dan versi teks biasa yang dapat Anda sematkan di mana saja.

Tutorial ini mencakup setiap langkah yang diperlukan, mulai dari menginstal paket Aspose.Pdf.AI hingga menyimpan PDF ringkasan yang dihasilkan. Tidak diperlukan referensi eksternal; contoh kode lengkap dan siap dijalankan.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

* .NET 6.0 atau lebih baru terinstal  
* Lisensi Aspose.Pdf.AI (atau percobaan gratis)  
* Kunci API OpenAI dengan akses ke endpoint chat/completion  
* Visual Studio 2022 (atau IDE apa pun yang mendukung C#)  

Item-item ini adalah satu-satunya dependensi untuk solusi yang disajikan di bawah.

## Langkah 1: Instal paket NuGet Aspose.Pdf.AI

Buka terminal di folder solusi Anda dan jalankan:

```bash
dotnet add package Aspose.Pdf.AI
```

Paket ini berisi `OpenAIClient`, pabrik copilot, dan kelas penanganan PDF yang akan Anda gunakan nanti.

## Langkah 2: Buat klien OpenAI

Baris kode pertama yang dapat dieksekusi membuat klien yang berkomunikasi dengan layanan OpenAI. Ganti `YOUR_API_KEY` dengan kunci yang Anda peroleh dari portal OpenAI.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Mengapa ini penting*: Objek `OpenAIClient` mempertahankan koneksi HTTP, header otentikasi, dan logika retry. Membuatnya satu kali dan menggunakan kembali pada panggilan lain mengurangi latensi dan menghindari pertukaran token yang berulang.

## Langkah 3: Konfigurasikan opsi copilot ringkasan

Anda harus memberi tahu copilot PDF mana yang akan dibaca dan seberapa deterministik output yang diinginkan. Temperatur mengontrol tingkat kebetulan; nilai `0.5` menyeimbangkan kreativitas dan reproduktifitas.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Mengapa ini penting*: Metode `WithDocument` mengunggah PDF sumber ke mesin AI, memungkinkan model mengekstrak konteks. Menyesuaikan temperatur memengaruhi cara penyusunan ringkasan yang dihasilkan.

## Langkah 4: Bangun copilot ringkasan

Objek copilot mengatur interaksi antara klien OpenAI dan mesin rangkuman.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Mengapa ini penting*: Pola pabrik mengenkapsulasi langkah inisialisasi yang kompleks, memastikan copilot terhubung dengan benar ke klien dan sumber PDF.

## Langkah 5: Hasilkan ringkasan teks biasa (cara meringkas PDF)

Pemanggilan asynchronous mengembalikan string yang berisi konten terkompresi dari PDF sumber.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Output yang diharapkan** – sebuah paragraf (atau beberapa) yang menangkap gagasan utama dari `SampleDocument.pdf`. Panjangnya tergantung pada dokumen asli dan pengaturan temperatur.

## Langkah 6: Dapatkan dokumen PDF yang berisi ringkasan (menghasilkan ringkasan PDF)

Jika Anda lebih suka representasi visual, minta versi PDF dari ringkasan. Metode ini mengembalikan objek `Aspose.Pdf.Document`.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Anda dapat memeriksa `summaryDoc` di memori, menambahkan halaman tambahan, atau menggabungkannya dengan PDF lain sebelum disimpan.

## Langkah 7: Simpan PDF ringkasan ke disk (mengonversi PDF menjadi ringkasan)

Akhirnya, tulis PDF ringkasan ke lokasi pilihan Anda.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

Metode `SaveSummaryAsync` menangani pembuatan file, kompresi, dan penyisipan metadata secara otomatis.

## Contoh lengkap yang dapat dijalankan

Berikut adalah aplikasi konsol mandiri yang melakukan semua langkah yang dijelaskan di atas. Salin kode ke proyek konsol .NET baru dan jalankan setelah mengganti nilai placeholder.

```csharp
using System;
using System.Threading.Tasks;
using Aspose.Pdf;
using Aspose.Pdf.AI;

class Program
{
    // Replace with your actual OpenAI API key
    private const string ApiKey = "YOUR_API_KEY";

    // Adjust paths to match your environment
    private const string SourcePdfPath = "YOUR_DIRECTORY/SampleDocument.pdf";
    private const string OutputPdfPath = "YOUR_DIRECTORY/Summary_out.pdf";

    static async Task Main()
    {
        // Step 1: Create OpenAI client
        using var openAiClient = OpenAIClient
            .CreateWithApiKey(ApiKey)
            .Build();

        // Step 2: Set up summary copilot options
        var summaryOptions = OpenAISummaryCopilotOptions
            .Create()
            .WithTemperature(0.5)
            .WithDocument(SourcePdfPath);

        // Step 3: Build the summary copilot
        ISummaryCopilot summaryCopilot =
            AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);

        // Step 4: Generate plain‑text summary
        string summaryText = await summaryCopilot.GetSummaryAsync();
        Console.WriteLine("=== Text Summary ===");
        Console.WriteLine(summaryText);
        Console.WriteLine();

        // Step 5: Get PDF version of the summary
        Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();

        // Step 6: Save the PDF summary to a file
        await summaryCopilot.SaveSummaryAsync(OutputPdfPath);
        Console.WriteLine($"=== PDF Summary saved to {OutputPdfPath} ===");
    }
}
```

### Apa yang dilakukan kode

| Langkah | Aksi | Alasan |
|------|--------|--------|
| 1 | Menginstansiasi `OpenAIClient` dengan kunci API Anda | Menyediakan akses terotentikasi ke layanan OpenAI |
| 2 | Mengonfigurasi temperatur dan PDF sumber | Mengontrol variasi output dan memberi tahu mesin file mana yang dibaca |
| 3 | Membuat `ISummaryCopilot` melalui pabrik | Menjamin penyambungan yang tepat antara klien dan opsi |
| 4 | Memanggil `GetSummaryAsync` | Mengambil ringkasan teks yang singkat |
| 5 | Memanggil `GetSummaryDocumentAsync` | Menghasilkan PDF yang berisi ringkasan yang sama |
| 6 | Memanggil `SaveSummaryAsync` | Menyimpan PDF ke disk untuk penggunaan selanjutnya |

## Variasi umum dan kasus tepi

* **Nilai temperatur yang berbeda** – Nilai lebih rendah (`0.0 – 0.3`) menghasilkan ringkasan yang lebih deterministik; nilai lebih tinggi (`0.7 – 1.0`) memperkenalkan frasa kreatif. Pilih berdasarkan nada yang Anda butuhkan.  
* **PDF besar** – Untuk dokumen lebih besar dari 10 MB, pertimbangkan untuk membaginya menjadi bagian‑bagian dan meringkas setiap bagian secara terpisah. API menerima satu file per permintaan, sehingga pemecahan menghindari batas ukuran.  
* **Prompt khusus** – Jika Anda memerlukan ringkasan dengan struktur tertentu (misalnya, poin‑poin), gunakan metode `WithPrompt(string)` pada `OpenAISummaryCopilotOptions` untuk menambahkan instruksi di depan.  
* **Penanganan error** – Bungkus panggilan asynchronous dalam blok `try … catch` untuk menangani timeout jaringan atau kegagalan otentikasi secara elegan.  

```csharp
try
{
    string summary = await summaryCopilot.GetSummaryAsync();
    // Process summary...
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Summarization failed: {ex.Message}");
}
```

## Tips profesional

* **Gunakan kembali klien OpenAI** pada beberapa rangkuman dalam aplikasi yang sama untuk mengurangi beban koneksi.  
* **Cache PDF yang dihasilkan** jika Anda memperkirakan permintaan berulang untuk dokumen sumber yang sama; ini menghindari panggilan API yang tidak perlu dan menghemat kredit.  
* **Periksa metadata PDF yang dihasilkan** (`summaryDoc.Info`) untuk menyematkan referensi file sumber, yang membantu jejak audit.  

## Kesimpulan

Anda kini tahu cara **membuat klien OpenAI**, mengonfigurasi opsi rangkuman, dan **menghasilkan file PDF ringkasan** menggunakan Aspose.Pdf.AI. Contoh lengkap menunjukkan baik ringkasan teks biasa maupun versi berbasis PDF, mencakup alur kerja lengkap dari dokumen sumber hingga output yang disimpan.

Dari sini Anda dapat menjelajahi fitur tambahan seperti prompt khusus, agregasi multi‑dokumen, atau integrasi dengan API web yang mengembalikan ringkasan sesuai permintaan. Bereksperimenlah dengan pengaturan temperatur dan teknik prompt untuk menyempurnakan gaya konten yang dihasilkan.

Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menginisialisasi klien API OpenAI di C# dengan Aspose.Pdf.AI dan meringkas PDF dengan AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Hasilkan ringkasan PDF dengan Aspose.Pdf.AI dan OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Cara mengonversi PDF menjadi ringkasan dengan Aspose.Pdf.AI di C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}