---
category: general
date: 2026-12-20
description: Gambar persegi panjang pada PDF dan tambahkan transparansi menggunakan
  Aspose.Pdf untuk .NET. Pelajari langkah‑langkah tepat, kode, dan tip untuk menampilkan
  persegi panjang kuning semi‑transparan.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: id
lastmod: 2026-12-20
og_description: Gambar persegi panjang pada PDF dengan opasitas 50 % menggunakan Aspose.Pdf
  untuk .NET. Tutorial ini menampilkan kode yang tepat dan menjelaskan mengapa setiap
  pemanggilan penting.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: gambar persegi panjang pada PDF dan tambahkan transparansi – panduan langkah
  demi langkah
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
title: draw rectangle on pdf and add transparency – complete guide
url: /id/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# draw rectangle on pdf and add transparency – complete guide

Jika Anda perlu **draw rectangle on pdf** sambil **add transparency to pdf**, panduan ini menyediakan solusi siap‑jalankan. Anda akan belajar cara memuat PDF yang ada, membuat objek `ExtGState` yang menentukan opacity, dan merender persegi panjang kuning dengan transparansi isi 50 % menggunakan Aspose.Pdf for .NET.

Tutorial ini mencakup semua yang Anda butuhkan: paket NuGet yang diperlukan, setiap baris kode, mengapa graphics state penting, dan cara menghindari jebakan umum seperti entri sumber daya yang hilang atau nilai opacity yang tidak valid. Pada akhir, Anda akan memiliki contoh mandiri yang dapat Anda masukkan ke proyek C# mana pun.

## Prasyarat

* .NET 6.0 SDK atau yang lebih baru (kode juga berfungsi dengan .NET Framework 4.7+).  
* Visual Studio 2022 atau IDE apa pun yang mendukung C#.  
* Lisensi Aspose.Pdf for .NET (evaluasi gratis dapat digunakan untuk pengujian).  
* File PDF bernama `input.pdf` yang ditempatkan di folder yang dapat Anda referensikan dari kode Anda.

Tidak ada perpustakaan pihak ketiga tambahan yang diperlukan.

## Draw rectangle on pdf – memuat dokumen

Langkah pertama adalah membuka PDF sumber. Menggunakan pernyataan `using` menjamin bahwa dokumen dibuang dengan benar, mencegah penguncian file.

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

*Why this matters*: `Document` mewakili seluruh file PDF dalam memori. Membukanya dengan blok `using` memastikan handle file dilepaskan segera setelah kita selesai menyimpan perubahan.

## Add transparency to pdf – membuat entri ExtGState

Grafik PDF menggunakan kamus **ExtGState** untuk menyimpan parameter graphics‑state seperti opacity. Aspose.Pdf mengekspos ini melalui kelas `ExtGState`, yang Anda tambahkan ke sumber daya halaman.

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

*Why this matters*: Properti `FillOpacity` mengontrol seberapa transparan bagian dalam sebuah bentuk. Menetapkannya ke 0.5 membuat isi persegi panjang 50 % transparan, yang merupakan inti dari **add transparency to pdf**.

### Tips praktis

Jika Anda memerlukan opacity yang sama pada beberapa objek, gunakan kembali entri `GS0` yang sama alih-alih membuat `ExtGState` baru. Ini mengurangi ukuran file dan menjaga kamus sumber daya tetap rapi.

## Membuat grafik persegi panjang

Sekarang kita dapat menggambar bentuk tersebut. Kami mengaitkan persegi panjang dengan graphics state yang baru saja kami definisikan dengan mengatur properti `GraphicsState`-nya.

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

*Why this matters*: Dengan mengatur `GraphicsState = "GS0"` kami memberi tahu renderer PDF untuk menggunakan nilai opacity yang telah didefinisikan sebelumnya. Persegi panjang muncul berwarna kuning, tetapi isi menghormati transparansi 50 %.

### Kasus tepi

Jika persegi panjang muncul sepenuhnya tidak transparan, pastikan entri `ExtGState` telah ditambahkan dengan benar ke `page.Resources.ExtGState`. Beberapa PDF memiliki beberapa kamus sumber daya (mis., untuk XObjects); pastikan Anda mengedit kamus yang milik halaman target.

## Menyimpan PDF yang dimodifikasi

Akhirnya, tulis dokumen yang telah diperbarui kembali ke disk.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Setelah menjalankan program, buka `output.pdf`. Anda akan melihat persegi panjang kuning dengan interior semi‑transparan, memungkinkan konten di bawahnya terlihat.

## Contoh lengkap yang dapat dijalankan

Menggabungkan semuanya, berikut adalah satu file yang dapat Anda kompilasi dan jalankan.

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

**Output yang diharapkan**

Menjalankan program akan membuat `output.pdf`. Buka file tersebut di penampil PDF apa pun dan Anda akan melihat persegi panjang kuning dengan interior 50 % transparan, memperlihatkan teks atau gambar di bawahnya.

## Kesimpulan

Anda sekarang tahu cara **draw rectangle on pdf** dan **add transparency to pdf** menggunakan Aspose.Pdf for .NET. Langkah-langkah kunci adalah:

1. Memuat dokumen.  
2. Menambahkan `ExtGState` dengan opacity yang diinginkan.  
3. Membuat bentuk `Rectangle`, menetapkan graphics state, dan menambahkannya ke halaman.  
4. Menyimpan dokumen.

Dari sini Anda dapat bereksperimen dengan warna berbeda, tingkat opacity, atau bentuk lain (elips, poligon). Anda juga dapat menjelajahi penggabungan beberapa graphics state untuk efek lapisan yang kompleks. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Menggambar persegi panjang pada PDF menggunakan Aspose.Pdf API di C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Buat Dokumen PDF di C# – Tambahkan Halaman ke PDF & Gambar Persegi Panjang](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Gambar Garis Diagonal di PDF Menggunakan Aspose.PDF untuk .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}