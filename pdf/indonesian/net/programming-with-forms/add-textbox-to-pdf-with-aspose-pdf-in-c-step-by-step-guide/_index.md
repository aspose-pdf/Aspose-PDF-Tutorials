---
category: document-processing
date: 2027-01-01
description: Tambahkan kotak teks ke PDF menggunakan Aspose.PDF untuk .NET. Pelajari
  cara memuat PDF yang ada, membuat bidang formulir PDF, dan menyimpan dokumen yang
  diperbarui.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add textbox to pdf
- create pdf form field
- load existing pdf
- save updated pdf
- how to add textbox
language: id
lastmod: 2027-01-01
og_description: Tambahkan kotak teks ke PDF menggunakan Aspose.PDF untuk .NET. Panduan
  ini menunjukkan cara memuat PDF yang ada, membuat bidang formulir, dan menyimpan
  file yang diperbarui.
og_image_alt: Screenshot of a textbox added to a PDF form using Aspose.PDF
og_title: Tambahkan kotak teks ke PDF dengan Aspose.PDF – tutorial lengkap C#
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
title: Menambahkan kotak teks ke PDF dengan Aspose.PDF di C# – panduan langkah demi
  langkah
url: /id/net/programming-with-forms/add-textbox-to-pdf-with-aspose-pdf-in-c-step-by-step-guide/
---

# Tambahkan textbox ke PDF dengan Aspose.PDF di C#

Jika Anda perlu **menambahkan textbox ke PDF** secara programatik, panduan ini akan membawa Anda melalui proses lengkap menggunakan Aspose.PDF untuk .NET. Anda akan belajar cara **memuat PDF yang ada**, membuat **field formulir PDF**, dan **menyimpan PDF yang diperbarui** dengan hanya beberapa panggilan API.

Anda akan melihat contoh yang dapat dijalankan sepenuhnya, memahami mengapa setiap panggilan penting, dan mendapatkan tip untuk menangani banyak widget, halaman yang berbeda, serta jebakan umum. Tidak diperlukan dokumentasi eksternal—semua yang Anda butuhkan ada di sini.

## Apa yang akan Anda pelajari

- Cara **memuat PDF yang ada** dengan aman.  
- Cara **membuat field formulir PDF** (`TextBoxField`).  
- Cara menambahkan anotasi widget tambahan sehingga textbox yang sama muncul di beberapa lokasi.  
- Cara yang tepat untuk **menyimpan PDF yang diperbarui** tanpa merusak dokumen.  
- Tip praktis untuk kinerja, keamanan, dan styling.

**Prasyarat**: Visual Studio 2022 (atau lebih baru), .NET 6 atau yang lebih baru, dan lisensi Aspose.PDF untuk .NET (versi percobaan gratis cukup untuk belajar).

---

## Tambahkan textbox ke PDF – langkah 1: muat dokumen yang ada

Operasi pertama membuka file sumber. Aspose.PDF membaca PDF ke memori sehingga Anda dapat memanipulasi objek-objeknya.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

 // Load an existing PDF (or create a new one if the file does not exist)
Document document = new Document(@"C:\PDFs\input.pdf");
```

**Mengapa ini penting** – Memuat file membuat objek `Document` yang berisi halaman, sumber daya, dan koleksi formulir internal. Jika file tidak ditemukan, Aspose.PDF akan melempar `FileNotFoundException`, jadi pastikan jalurnya benar.

### Pemeriksaan visual

Di bawah ini adalah tangkapan layar PDF setelah dimuat tetapi sebelum ada modifikasi.

![Add textbox to PDF example](add-textbox-to-pdf.png "Add textbox to PDF example")

*Alt text: “Add textbox to PDF example” memperkuat kata kunci utama untuk aksesibilitas dan SEO.*

---

## Buat field formulir PDF – langkah 2: definisikan textbox

Textbox dalam PDF direpresentasikan oleh `TextBoxField`. Anda harus menentukan lokasinya, ukuran, dan nama parsial yang unik.

```csharp
// Create a TextBoxField with its primary widget (first appearance)
TextBoxField textBox = new TextBoxField(
    document.Pages[1],                     // 1‑based page index
    new Rectangle(100, 700, 300, 720))    // lower‑left (x,y) – upper‑right (x,y)
{
    PartialName = "myTextBox"
};
```

**Mengapa kami mengatur properti ini**

* `document.Pages[1]` – menempatkan field pada halaman pertama.  
* `Rectangle` – mendefinisikan koordinat kiri‑bawah dan kanan‑atas; sesuaikan untuk memposisikan textbox.  
* `PartialName` – pengidentifikasi yang digunakan saat data formulir dikirim; harus unik dalam dokumen.

Jika Anda memerlukan textbox pada halaman yang berbeda, ganti `Pages[1]` dengan indeks yang sesuai.

---

## Tambahkan anotasi widget tambahan (opsional) – langkah 3

Satu field formulir dapat memiliki beberapa representasi visual, yang disebut **widget**. Menambahkan widget memungkinkan textbox yang sama muncul di beberapa lokasi tanpa menduplikasi data.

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

**Kapan menggunakan widget**

* **Field berulang** – kontrak di mana informasi yang sama muncul pada banyak halaman.  
* **Gaya visual berbeda** – Anda dapat mengubah warna border atau latar belakang per widget tanpa memengaruhi data yang mendasarinya.

Jika Anda hanya memerlukan satu textbox, Anda dapat melewatkan langkah ini.

---

## Simpan PDF yang diperbarui – langkah 4: tulis perubahan ke disk

Setelah mengonfigurasi field (dan widget apa pun), tambahkan field ke koleksi formulir dokumen dan persistenkan file.

```csharp
// Register the textbox with the document’s AcroForm
document.Form.Add(textBox);

// Save the updated PDF
document.Save(@"C:\PDFs\output.pdf");
```

**Mengapa kami memanggil `Form.Add` sebelum `Save`** – Koleksi `Form` menyimpan semua elemen interaktif. Menambahkan field mendaftarkannya ke kamus AcroForm dokumen. Jika Anda memanggil `Save` tanpa menambahkan field, PDF akan ditulis tanpa perubahan.

---

## Contoh lengkap yang dapat dijalankan

Salin, tempel, dan jalankan kode di bawah ini untuk melihat alur kerja lengkap secara langsung.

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

**Hasil yang diharapkan** – Setelah menjalankan program, `output.pdf` berisi tiga textbox identik bernama `myTextBox`. Membuka file di Adobe Acrobat Reader menunjukkan bahwa memasukkan teks pada salah satu instance memperbarui semua yang lain, menegaskan bahwa widget berbagi nilai yang sama.

---

## Pertanyaan umum dan kasus tepi

| Pertanyaan | Jawaban |
|----------|--------|
| *Bisakah saya menambahkan textbox ke PDF yang tidak memiliki formulir sebelumnya?* | Ya. Menambahkan field pertama secara otomatis membuat kamus AcroForm. |
| *Bagaimana jika PDF memiliki banyak halaman?* | Gunakan `document.Pages[n]` dimana `n` adalah nomor halaman target. `TextBoxField` yang sama dapat dipakai kembali di beberapa halaman dengan menambahkan widget ke masing‑masing halaman. |
| *Bagaimana cara menetapkan nilai default?* | Tetapkan `textBox.Value = "Default text";` sebelum memanggil `document.Form.Add`. |
| *Apakah saya memerlukan lisensi agar kode ini berfungsi?* | Lisensi percobaan cukup untuk pengembangan dan pengujian. Penggunaan produksi memerlukan lisensi berbayar untuk menghilangkan watermark evaluasi. |
| *Bagaimana dengan kepatuhan PDF/A?* | Setelah menambahkan field, panggil `document.Convert(new PdfAConversionOptions(PdfAStandard.PdfA1b));` sebelum menyimpan. |

---

## Pro tip

- **Performance** – When processing many PDFs, reuse a single 

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Add Textbox Field Aspose Pdf Net](/pdf/spanish/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/german/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/french/net/forms-annotations/add-textbox-field-aspose-pdf-net/)