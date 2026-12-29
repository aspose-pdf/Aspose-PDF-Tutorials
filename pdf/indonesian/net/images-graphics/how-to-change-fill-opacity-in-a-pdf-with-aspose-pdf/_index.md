---
category: document-processing
date: 2026-12-28
description: Pelajari cara mengubah opasitas isi dalam PDF menggunakan Aspose.PDF,
  menyimpan file PDF yang telah dimodifikasi, dan menerapkan mode perpaduan untuk
  transparansi khusus.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: id
lastmod: 2026-12-28
og_description: Ubah opasitas isi dalam PDF, simpan PDF yang dimodifikasi, dan terapkan
  mode campuran menggunakan Aspose.PDF. Ikuti contoh lengkap ini untuk mengontrol
  transparansi PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Ubah opasitas isi dalam PDF dengan Aspose.PDF – panduan langkah demi langkah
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
title: Cara mengubah opacity isi pada PDF dengan Aspose.PDF
url: /id/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengubah opacity isi pada PDF dengan Aspose.PDF

Jika Anda perlu **mengubah opacity isi** pada PDF yang sudah ada, panduan ini menyediakan solusi lengkap yang dapat dijalankan. Anda akan belajar cara menyesuaikan opacity isi, menerapkan mode blend, dan **menyimpan PDF yang dimodifikasi** menggunakan pustaka Aspose.PDF untuk .NET.

Mengubah opacity isi merupakan kebutuhan umum ketika Anda ingin membuat watermark, menambahkan grafik overlay, atau menambahkan bayangan halus. Langkah‑langkah di bawah ini mencakup semuanya mulai dari penyiapan proyek hingga verifikasi PDF yang dihasilkan.

## Prerequisites

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 SDK atau yang lebih baru terpasang  
* Visual Studio 2022 (atau IDE C# apa pun)  
* Lisensi Aspose.PDF untuk .NET atau kunci evaluasi gratis  
* File PDF bernama `input.pdf` ditempatkan di folder yang dapat Anda referensikan dari kode  

Persyaratan ini minimal; kode ini bekerja di Windows, macOS, dan Linux karena Aspose.PDF bersifat platform‑independen.

## Langkah 1: Buat proyek konsol C# baru

Buka terminal atau command prompt Visual Studio dan jalankan:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Perintah `dotnet add package` mengambil versi stabil terbaru Aspose.PDF, yang mendukung kamus graphics‑state yang diperlukan untuk **mengubah transparansi PDF**.

## Langkah 2: Muat dokumen PDF

Ganti `YOUR_DIRECTORY/` dengan jalur absolut atau relatif yang berisi `input.pdf`.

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

Memuat dokumen di dalam blok `using` menjamin semua handle file dilepaskan secara otomatis setelah operasi selesai.

## Langkah 3: Buat objek graphics‑state dengan opacity yang diinginkan

Aspose.PDF mengekspos kelas `GraphicsState`, yang langsung memetakan ke kamus PDF **ExtGState**. Anda dapat mengatur fill opacity (`FillOpacity`), stroke opacity (`StrokeOpacity`), dan blend mode (`BlendMode`) pada objek ini.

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

* `FillOpacity` mengontrol opacity jalur yang diisi – ini adalah **mengubah opacity isi** yang Anda minta.  
* `StrokeOpacity` mengontrol opacity jalur yang digambar.  
* `BlendMode` memungkinkan Anda menerapkan mode blend khusus; `Normal` adalah default, tetapi Anda dapat menggantinya dengan nama standar PDF apa pun seperti `Multiply` atau `Overlay`.

### Pro tip
Jika Anda memerlukan beberapa pengaturan opacity, buat entri tambahan (`GS1`, `GS2`, …) dan referensikan kunci yang sesuai dalam content stream.

## Langkah 4: Gunakan graphics state dalam content stream (opsional)

Untuk melihat efeknya secara langsung, Anda dapat menggambar persegi panjang semi‑transparent yang menggunakan graphics state baru. Kelas `ContentStream` memungkinkan Anda membangun operator PDF tingkat rendah.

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

Jika Anda hanya perlu memodifikasi objek yang sudah ada, Anda dapat mengedit content stream asli alih‑alih menambahkan yang baru. Pendekatan itu lebih lanjutan dan dibahas di bagian **contoh Aspose PDF** di bawah.

## Langkah 5: Simpan PDF yang dimodifikasi

Akhirnya, tulis dokumen yang telah diperbarui ke file baru:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Metode `Save` menimpa file yang ada dengan nama yang sama, jadi Anda juga dapat menggunakan nama file asli jika ingin mengganti sumbernya.

### Expected output

Menjalankan program mencetak baris konfirmasi:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Membuka `output.pdf` menampilkan halaman asli ditambah persegi panjang biru semi‑transparent (jika Anda menambahkan content stream opsional). Opacity isi persegi panjang tersebut adalah 50 %, menunjukkan bahwa operasi **mengubah opacity isi** berhasil.

## Full source code – a complete **Aspose PDF example**

Salin kode berikut ke file `Program.cs` Anda, sesuaikan jalur `pdfDir`, dan jalankan tanpa perubahan lebih lanjut.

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

Menjalankan program ini menghasilkan `output.pdf` yang berisi halaman yang sama dengan `input.pdf` ditambah perubahan transparansi yang Anda definisikan.

## Common questions and edge‑case handling

### How does this differ from using `PdfCanvas`?

`PdfCanvas` menawarkan metode menggambar tingkat tinggi tetapi menyembunyikan kamus graphics‑state tingkat rendah. Mengedit `ExtGState` secara langsung (seperti yang ditunjukkan) memberi Anda kontrol detail atas **mengubah transparansi PDF** untuk konten yang ada, bukan hanya objek yang baru digambar.

### What if the PDF already contains an `ExtGState` entry named `GS0`?

Menetapkan entri baru dengan kunci yang sama akan menimpa definisi sebelumnya. Jika Anda ingin mempertahankan yang asli, pilih kunci lain (misalnya `GS1`) dan referensikan kunci tersebut dalam content stream Anda.

### Can I change opacity for only a subset of objects on the page?

Ya. Sisipkan `q` (save graphics state) sebelum objek yang ingin Anda ubah, terapkan `GS0 gs`, gambar objeknya, lalu `Q` (restore graphics state). Ini mengisolasi perubahan opacity hanya pada perintah menggambar yang dipilih.

### Is the `GraphicsState` class available in all Aspose.PDF versions?

`GraphicsState` telah menjadi bagian dari Aspose.PDF untuk .NET sejak versi 21.12. Jika Anda menggunakan versi yang lebih lama, tingkatkan ke paket terbaru untuk mengakses properti yang ditunjukkan di atas.

## Conclusion

Anda kini tahu cara **mengubah opacity isi** dalam PDF dengan Aspose.PDF, cara **menerapkan blend mode**, dan cara **menyimpan PDF yang dimodifikasi** dengan aman. Contoh ini memperlihatkan manipulasi tingkat rendah kamus graphics‑state serta penambahan content‑stream opsional untuk memvisualisasikan efeknya.

Selanjutnya, jelajahi topik terkait seperti **mengubah opacity stroke**, **menambahkan watermark gambar dengan transparansi**, atau **memproses batch banyak PDF**. Semua ini dibangun di atas dasar `GraphicsState` yang baru saja Anda kuasai. Selamat coding!

## What Should You Learn Next?

Tutorial berikut mencakup topik yang sangat terkait dan dibangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Ubah Opacity PDF dengan Aspose.PDF – Panduan C# Lengkap](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Cara mengubah transparansi PDF di C# menggunakan Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Cara Mengubah Posisi Stempel dalam PDF Menggunakan Aspose.PDF .NET | Forms & Annotations](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}