---
category: document-processing
date: 2026-12-28
description: Poznaj, jak zmienić krycie wypełnienia w pliku PDF przy użyciu Aspose.PDF,
  zapisać zmodyfikowane pliki PDF i zastosować tryb mieszania dla niestandardowej
  przezroczystości.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: pl
lastmod: 2026-12-28
og_description: Zmień krycie wypełnienia w pliku PDF, zapisz zmodyfikowany PDF i zastosuj
  tryb mieszania przy użyciu Aspose.PDF. Skorzystaj z tego pełnego przykładu, aby
  kontrolować przezroczystość w PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Zmień przezroczystość wypełnienia w pliku PDF za pomocą Aspose.PDF – przewodnik
  krok po kroku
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
title: Jak zmienić przezroczystość wypełnienia w pliku PDF przy użyciu Aspose.PDF
url: /pl/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak zmienić krycie wypełnienia w PDF przy użyciu Aspose.PDF

Jeśli potrzebujesz **zmienić krycie wypełnienia** w istniejącym pliku PDF, ten przewodnik zapewnia kompletną, gotową do uruchomienia rozwiązanie. Dowiesz się, jak dostosować krycie wypełnienia, zastosować tryb mieszania oraz **zapisac zmodyfikowane pliki PDF** przy użyciu biblioteki Aspose.PDF dla .NET.

Zmiana krycia wypełnienia jest częstym wymogiem, gdy chcesz tworzyć znaki wodne, nakładać grafiki lub dodać subtelną cieniowanie. Poniższe kroki obejmują wszystko, od konfiguracji projektu po weryfikację powstałego pliku PDF.

## Wymagania wstępne

* .NET 6.0 SDK lub nowszy zainstalowany  
* Visual Studio 2022 (lub dowolne IDE C#)  
* Licencja Aspose.PDF dla .NET lub darmowy klucz ewaluacyjny  
* Plik PDF o nazwie `input.pdf` umieszczony w folderze, do którego możesz odwołać się w kodzie  

Te wymagania są minimalne; kod działa na Windows, macOS i Linux, ponieważ Aspose.PDF jest niezależny od platformy.

## Krok 1: Utwórz nowy projekt konsolowy C#

Otwórz terminal lub wiersz poleceń Visual Studio i uruchom:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Polecenie `dotnet add package` pobiera najnowszą stabilną wersję Aspose.PDF, która obsługuje słownik stanu graficznego potrzebny do **zmiany przezroczystości PDF**.

## Krok 2: Załaduj dokument PDF

Zastąp `YOUR_DIRECTORY/` ścieżką bezwzględną lub względną, w której znajduje się `input.pdf`.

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

Ładowanie dokumentu wewnątrz bloku `using` zapewnia, że wszystkie uchwyty plików zostaną automatycznie zwolnione po zakończeniu operacji.

## Krok 3: Utwórz obiekt stanu graficznego z żądanym kryciem

Aspose.PDF udostępnia klasę `GraphicsState`, która mapuje się bezpośrednio na słownik PDF **ExtGState**. Możesz ustawić krycie wypełnienia (`FillOpacity`), krycie obrysu (`StrokeOpacity`) oraz tryb mieszania (`BlendMode`) w tym obiekcie.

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

* `FillOpacity` kontroluje krycie wypełnionych ścieżek – to jest **zmiana krycia wypełnienia**, o którą prosiłeś.  
* `StrokeOpacity` kontroluje krycie ścieżek z obrysem.  
* `BlendMode` pozwala zastosować niestandardowy tryb mieszania; `Normal` jest domyślny, ale możesz go zamienić na dowolną nazwę standardową PDF, taką jak `Multiply` lub `Overlay`.

### Porada
Jeśli potrzebujesz wielu ustawień krycia, utwórz dodatkowe wpisy (`GS1`, `GS2`, …) i odwołaj się do odpowiedniego klucza w strumieniu zawartości.

## Krok 4: Użyj stanu graficznego w strumieniu zawartości (opcjonalnie)

Aby od razu zobaczyć efekt, możesz narysować półprzezroczysty prostokąt wykorzystujący nowy stan graficzny. Klasa `ContentStream` pozwala budować niskopoziomowe operatory PDF.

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

Jeśli potrzebujesz jedynie zmodyfikować istniejące obiekty, możesz edytować oryginalny strumień zawartości zamiast dodawać nowy. To podejście jest bardziej zaawansowane i jest opisane w sekcji **przykład Aspose PDF** poniżej.

## Krok 5: Zapisz zmodyfikowany PDF

Na koniec zapisz zaktualizowany dokument do nowego pliku:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Metoda `Save` nadpisuje każdy istniejący plik o tej samej nazwie, więc możesz również użyć oryginalnej nazwy pliku, jeśli chcesz zastąpić źródło.

### Oczekiwany wynik

Uruchomienie programu wypisuje linię potwierdzającą:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Otworzenie `output.pdf` pokazuje oryginalną stronę plus półprzezroczysty niebieski prostokąt (jeśli dodałeś opcjonalny strumień zawartości). Krycie wypełnienia prostokąta wynosi 50 %, co dowodzi, że operacja **zmiany krycia wypełnienia** zakończyła się sukcesem.

## Pełny kod źródłowy – kompletny **przykład Aspose PDF**

Skopiuj poniższy kod do pliku `Program.cs`, dostosuj ścieżkę `pdfDir` i uruchom go bez dalszych zmian.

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

Uruchomienie tego programu tworzy `output.pdf`, który zawiera te same strony co `input.pdf` plus zmiany przezroczystości, które zdefiniowałeś.

## Częste pytania i obsługa przypadków brzegowych

### Jak to się różni od użycia `PdfCanvas`?

`PdfCanvas` oferuje wysokopoziomowe metody rysowania, ale ukrywa niskopoziomowy słownik stanu graficznego. Edytowanie `ExtGState` bezpośrednio (jak pokazano) daje precyzyjną kontrolę nad **zmianą przezroczystości PDF** dla dowolnej istniejącej zawartości, nie tylko nowo rysowanych obiektów.

### Co jeśli PDF już zawiera wpis `ExtGState` o nazwie `GS0`?

Przypisanie nowego wpisu z tym samym kluczem nadpisuje poprzednią definicję. Jeśli chcesz zachować oryginał, wybierz inny klucz (np. `GS1`) i odwołaj się do tego klucza w swoim strumieniu zawartości.

### Czy mogę zmienić krycie tylko dla części obiektów na stronie?

Tak. Wstaw `q` (zapisz stan graficzny) przed obiektami, które chcesz zmodyfikować, zastosuj `GS0 gs`, narysuj obiekty, a następnie `Q` (przywróć stan graficzny). To izoluje zmianę krycia do wybranych poleceń rysowania.

### Czy klasa `GraphicsState` jest dostępna we wszystkich wersjach Aspose.PDF?

`GraphicsState` jest częścią Aspose.PDF dla .NET od wersji 21.12. Jeśli używasz starszej wersji, zaktualizuj pakiet do najnowszego, aby uzyskać dostęp do pokazanych powyżej właściwości.

## Podsumowanie

Teraz wiesz, jak **zmienić krycie wypełnienia** w PDF przy użyciu Aspose.PDF, jak **zastosować tryb mieszania** oraz jak **bezpiecznie zapisać zmodyfikowane pliki PDF**. Przykład demonstruje zarówno niskopoziomową manipulację słownikiem stanu graficznego, jak i opcjonalne dodanie strumienia zawartości w celu wizualizacji efektu.

Następnie, zapoznaj się z powiązanymi tematami, takimi jak **zmiana krycia obrysu**, **dodawanie znaków wodnych obrazu z przezroczystością** lub **przetwarzanie wsadowe wielu plików PDF**. Każdy z nich opiera się na tych samych podstawach `GraphicsState`, które właśnie opanowałeś. Powodzenia w kodowaniu!

## Co powinieneś się nauczyć dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Zmień krycie PDF za pomocą Aspose.PDF – Kompletny przewodnik C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Jak zmienić przezroczystość PDF w C# przy użyciu Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Jak zmienić pozycje pieczątek w PDF przy użyciu Aspose.PDF .NET | Formularze i adnotacje](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}