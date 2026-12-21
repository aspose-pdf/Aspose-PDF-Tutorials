---
category: general
date: 2026-12-20
description: draw rectangle on pdf and add transparency using Aspose.Pdf for .NET.
  Learn the exact steps, code and tips to render a semi‑transparent yellow rectangle.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: pl
lastmod: 2026-12-20
og_description: Rysuj prostokąt w pliku PDF z 50 % przezroczystością przy użyciu Aspose.Pdf
  dla .NET. Ten samouczek pokazuje dokładny kod i wyjaśnia, dlaczego każde wywołanie
  ma znaczenie.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: rysuj prostokąt w PDF i dodaj przezroczystość – przewodnik krok po kroku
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
url: /pl/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# rysowanie prostokąta w pdf i dodawanie przezroczystości – kompletny przewodnik

Jeśli potrzebujesz **draw rectangle on pdf** oraz **add transparency to pdf**, ten przewodnik zapewnia gotowe rozwiązanie do uruchomienia. Dowiesz się, jak wczytać istniejący PDF, utworzyć obiekt `ExtGState` definiujący krycie oraz wyrenderować żółty prostokąt z 50 % przezroczystością wypełnienia przy użyciu Aspose.Pdf for .NET.

Samouczek obejmuje wszystko, czego potrzebujesz: wymagane pakiety NuGet, każdy wiersz kodu, dlaczego stan graficzny ma znaczenie oraz jak unikać typowych pułapek, takich jak brakujące wpisy zasobów czy nieprawidłowe wartości krycia. Po zakończeniu będziesz mieć samodzielny przykład, który możesz wkleić do dowolnego projektu C#.

## Wymagania wstępne

* .NET 6.0 SDK lub nowszy (kod działa również z .NET Framework 4.7+).  
* Visual Studio 2022 lub dowolne IDE obsługujące C#.  
* Licencja Aspose.Pdf for .NET (darmowa wersja ewaluacyjna działa do testów).  
* Plik PDF o nazwie `input.pdf` umieszczony w folderze, do którego możesz odwołać się w kodzie.

Nie są wymagane dodatkowe biblioteki firm trzecich.

## Rysowanie prostokąta w pdf – wczytanie dokumentu

Pierwszym krokiem jest otwarcie źródłowego PDF. Użycie instrukcji `using` zapewnia prawidłowe zwolnienie dokumentu, zapobiegając blokadom pliku.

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

*Dlaczego to ważne*: `Document` reprezentuje cały plik PDF w pamięci. Otwieranie go w bloku `using` zapewnia zwolnienie uchwytu pliku natychmiast po zapisaniu zmian.

## Dodawanie przezroczystości do pdf – utworzenie wpisu ExtGState

Grafika PDF używa słownika **ExtGState** do przechowywania parametrów stanu graficznego, takich jak krycie. Aspose.Pdf udostępnia to za pośrednictwem klasy `ExtGState`, którą dodajesz do zasobów strony.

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

*Dlaczego to ważne*: Właściwość `FillOpacity` kontroluje, jak przezroczyste staje się wnętrze kształtu. Ustawienie jej na 0.5 sprawia, że wypełnienie prostokąta jest w 50 % przezroczyste, co jest sednem **add transparency to pdf**.

### Praktyczna wskazówka

Jeśli potrzebujesz takiego samego krycia na wielu obiektach, użyj ponownie tego samego wpisu `GS0` zamiast tworzyć nowy `ExtGState`. To zmniejsza rozmiar pliku i utrzymuje słownik zasobów w porządku.

## Utworzenie grafiki prostokąta

Teraz możemy narysować kształt. Łączymy prostokąt ze stanem graficznym, który właśnie zdefiniowaliśmy, ustawiając jego właściwość `GraphicsState`.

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

*Dlaczego to ważne*: Ustawiając `GraphicsState = "GS0"` informujemy renderer PDF, aby użył wcześniej zdefiniowanych wartości krycia. Prostokąt jest żółty, ale wypełnienie zachowuje 50 % przezroczystość.

### Przypadek brzegowy

Jeśli prostokąt jest całkowicie nieprzezroczysty, sprawdź, czy wpis `ExtGState` został poprawnie dodany do `page.Resources.ExtGState`. Niektóre PDF-y zawierają wiele słowników zasobów (np. dla XObjectów); upewnij się, że edytujesz słownik należący do docelowej strony.

## Zapis zmodyfikowanego PDF

Na koniec zapisz zaktualizowany dokument na dysk.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Po uruchomieniu programu otwórz `output.pdf`. Powinieneś zobaczyć żółty prostokąt, którego wnętrze jest półprzezroczyste, co pozwala na wyświetlenie znajdującej się pod nim treści.

## Pełny, gotowy do uruchomienia przykład

Łącząc wszystko razem, oto pojedynczy plik, który możesz skompilować i uruchomić.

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

**Oczekiwany wynik**

Uruchomienie programu tworzy `output.pdf`. Otwórz go w dowolnym przeglądarce PDF i zobaczysz żółty prostokąt, którego wnętrze jest w 50 % przezroczyste, odsłaniając wszelki tekst lub obrazy pod spodem.

## Zakończenie

Teraz wiesz, jak **draw rectangle on pdf** i **add transparency to pdf** przy użyciu Aspose.Pdf for .NET. Kluczowe kroki to:

1. Wczytaj dokument.  
2. Dodaj `ExtGState` z żądanym kryciem.  
3. Utwórz kształt `Rectangle`, przypisz stan graficzny i dodaj go do strony.  
4. Zapisz dokument.

Od tego momentu możesz eksperymentować z różnymi kolorami, poziomami krycia lub innymi kształtami (elipsy, wielokąty). Możesz także zbadać łączenie wielu stanów graficznych w celu uzyskania złożonych efektów warstwowania. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Rysowanie prostokąta w PDF przy użyciu Aspose.Pdf API w C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Tworzenie dokumentu PDF w C# – Dodaj stronę do PDF i rysuj prostokąt](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Rysowanie linii ukośnych w PDF przy użyciu Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}