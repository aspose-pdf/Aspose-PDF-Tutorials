---
category: general
date: 2026-12-02
description: Pelajari cara membuat custom graphics state dalam PDF dengan Aspose.Pdf.
  Panduan ini mencakup pengeditan ExtGState, pengaturan transparansi, dan penyimpanan
  dokumen yang telah dimodifikasi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: id
lastmod: 2026-12-02
og_description: Buat keadaan grafik khusus dalam PDF dengan Aspose.Pdf. Tutorial ini
  menunjukkan cara mengedit kamus ExtGState, mengatur transparansi, dan menyimpan
  hasilnya.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Buat keadaan grafik khusus dalam PDF – panduan Aspose.Pdf langkah demi langkah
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
title: Cara membuat state grafis kustom dalam PDF menggunakan Aspose.Pdf
url: /id/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat custom graphics state dalam PDF menggunakan Aspose.Pdf

Jika Anda perlu **membuat custom graphics state** dalam PDF, tutorial ini menunjukkan proses lengkap dengan Aspose.Pdf untuk .NET. Anda akan melihat cara mengedit kamus sumber daya halaman, mendefinisikan parameter transparansi dan mode pencampuran, serta menulis file yang diperbarui kembali ke disk.

Bekerja dengan graphics state memungkinkan Anda mengontrol opacity stroke, opacity isi, dan operasi pencampuran per‑objek. Contoh di bawah memodifikasi halaman pertama dari PDF yang ada, menambahkan entri ExtGState baru bernama `GS0`, dan menyimpan hasilnya sebagai `output.pdf`. Tidak diperlukan alat eksternal selain pustaka Aspose.Pdf.

Anda juga akan belajar cara:

* Mengakses **ExtGState dictionary** dari sumber daya halaman.
* Membuat **PDF graphics state dictionary** dengan kunci `CA`, `ca`, dan `BM`.
* Menerapkan custom state nanti dalam aliran konten (langkah opsional ditampilkan untuk melengkapi).

Tutorial ini mengasumsikan Anda memiliki lingkungan pengembangan .NET dasar dan referensi ke paket NuGet Aspose.Pdf.

## Prasyarat

* .NET 6.0 atau lebih baru (kode juga berfungsi dengan .NET Framework 4.6+).
* Aspose.Pdf untuk .NET (pasang via `dotnet add package Aspose.Pdf`).
* File PDF input yang terletak di `YOUR_DIRECTORY/input.pdf`.

## Langkah 1: Muat dokumen PDF

Operasi pertama membuka PDF sumber di dalam blok `using` sehingga handle file dilepaskan secara otomatis.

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

**Mengapa ini penting:** Memuat dokumen membuat representasi dalam memori yang menampilkan halaman, sumber daya, dan objek COS tingkat rendah yang diperlukan untuk penyuntingan graphics state.

## Langkah 2: Dapatkan halaman pertama dan kamus sumber dayanya

Sebuah halaman PDF menyimpan sumber dayanya (font, gambar, graphics state, dll.) dalam sebuah kamus yang terlampir pada objek halaman.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Penjelasan:** `DictionaryEditor` menyediakan akses berbasis indeks yang nyaman ke kamus COS yang mendasarinya. Properti `Resources` menyimpan entri seperti `Font`, `XObject`, dan `ExtGState`.

## Langkah 3: Akses (atau buat) entri ExtGState

Kunci `ExtGState` mungkin sudah ada. Jika tidak, Aspose.Pdf akan membuat kamus kosong untuk Anda.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Mengapa langkah ini diperlukan:** **ExtGState dictionary** adalah tempat objek custom graphics state berada. Setiap entri akan dirujuk nanti dengan nama (mis., `GS0`) di dalam aliran konten.

## Langkah 4: Bangun kamus graphics state baru

Kamus graphics state berisi parameter yang memengaruhi rendering. Pada contoh ini kami mengatur:

* `CA` – opacity stroke (1 = sepenuhnya opaque).
* `ca` – opacity isi (0.5 = 50 % transparan).
* `BM` – mode pencampuran (`Normal`).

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

**Wawasan:** Kunci-kunci mengikuti spesifikasi PDF (§8.4.5). `CA` dan `ca` mengontrol konstanta alfa untuk operasi stroking dan non‑stroking, masing‑masing. `BM` memilih mode pencampuran yang digunakan saat menggambar.

## Langkah 5: Sisipkan custom graphics state dengan nama unik

Anda dapat memilih nama apa saja yang tidak bentrok dengan entri yang ada. Di sini kami menggunakan `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Hasil:** Kamus sumber daya halaman kini berisi entri `/GS0` yang dapat dirujuk dengan operator `gs` di dalam aliran konten apa pun.

## Langkah Opsional 6: Terapkan custom graphics state pada operasi menggambar

Jika Anda ingin melihat efeknya segera, tambahkan persegi panjang sederhana yang menggunakan state baru.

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

**Penjelasan:** `SetExtGraphicsState` menyisipkan operator `gs` dengan nama `GS0`. Persegi panjang berikutnya diisi dengan opacity 50 % karena nilai `ca` yang kami definisikan.

## Langkah 7: Simpan PDF yang telah dimodifikasi

Akhirnya, tulis dokumen yang diperbarui ke file baru.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Saat Anda membuka `output.pdf` di penampil PDF, konten apa pun yang digambar dengan `GS0` akan muncul dengan transparansi dan mode pencampuran yang ditentukan.

### Output yang diharapkan

* File `output.pdf` berisi halaman asli ditambah, jika Anda menjalankan langkah opsional, sebuah persegi panjang merah yang dirender dengan opacity 50 %.
* Kamus sumber daya halaman kini mencakup entri serupa dengan:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Ini mengkonfirmasi bahwa **custom graphics state** telah berhasil ditambahkan.

## Pertanyaan umum dan kasus tepi

| Pertanyaan | Jawaban |
|----------|--------|
| **Bagaimana jika halaman tidak memiliki entri ExtGState?** | `DictionaryEditor["ExtGState"]` secara otomatis membuat kamus kosong, sehingga Anda dapat menambahkan entri dengan aman tanpa pemeriksaan sebelumnya. |
| **Apakah saya dapat menggunakan kembali graphics state yang sama pada beberapa halaman?** | Ya. Buat kamus sekali dan tambahkan referensi ke kamus `/ExtGState` setiap halaman, atau tambahkan entri yang sama ke sumber daya setiap halaman. |
| **Apakah saya perlu menutup dokumen secara manual?** | Pernyataan `using` membuang objek `Document`, yang menuliskan semua perubahan dan melepaskan handle file. |
| **Mode pencampuran mana yang didukung?** | PDF 1.4+ mendefinisikan `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, dan `Luminosity`. Gunakan salah satu nama ini sebagai nilai untuk kunci `BM`. |
| **Bagaimana ini berbeda dari penggunaan API tingkat tinggi?** | API tingkat tinggi (mis., `PdfPage.AddImage`) menyembunyikan graphics state. Mengedit kamus COS memberi Anda kontrol detail atas parameter rendering yang tidak diungkapkan oleh API tingkat tinggi. |

## Ringkasan

Anda sekarang tahu cara **membuat custom graphics state** dalam PDF dengan Aspose.Pdf, mengedit kamus ExtGState, mendefinisikan parameter opacity dan mode pencampuran, serta menyimpan perubahan. Teknik ini memungkinkan efek rendering lanjutan seperti overlay transparan, operasi pencampuran khusus, dan kontrol graphics per‑objek.

## Langkah selanjutnya

* Jelajahi kunci graphics state lain seperti `LW` (lebar garis) atau `LC` (cap garis) untuk menyesuaikan stroke lebih lanjut. *(kata kunci sekunder: Aspose.Pdf ExtGState editing)*
* Gabungkan beberapa custom state untuk membangun perpustakaan profil rendering yang dapat digunakan kembali. *(kata kunci sekunder: PDF graphics state dictionary)*
* Gunakan operator `SetExtGraphicsState` bersama dengan rendering teks untuk mencapai efek watermark dengan opacity terkontrol. *(kata kunci sekunder: PDF transparency settings)*
* Tinjau dokumentasi Aspose.Pdf tentang **low‑level COS manipulation** untuk wawasan lebih dalam tentang internal PDF. *(kata kunci sekunder: modify PDF resources dictionary)*

Silakan sesuaikan kode untuk dokumen multi‑halaman, nilai opacity yang berbeda, atau mode pencampuran alternatif. Eksperimen akan mengungkap potensi penuh custom graphics state dalam alur kerja PDF Anda.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara menambahkan graphics state pdf dan mengontrol transparansi dengan Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Menambahkan graphics state pdf dengan Aspose.Pdf – panduan langkah demi langkah](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [Cara membuat empty graphics state dalam PDF dengan C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}