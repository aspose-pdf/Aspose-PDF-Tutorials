---
category: general
date: 2026-12-02
description: Dowiedz się, jak utworzyć niestandardowy stan graficzny w pliku PDF za
  pomocą Aspose.Pdf. Poradnik obejmuje edycję ExtGState, ustawienia przezroczystości
  oraz zapisywanie zmodyfikowanego dokumentu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: pl
lastmod: 2026-12-02
og_description: Utwórz niestandardowy stan graficzny w pliku PDF za pomocą Aspose.Pdf.
  Ten samouczek pokazuje, jak edytować słownik ExtGState, ustawić przezroczystość
  i zapisać wynik.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Utwórz niestandardowy stan graficzny w PDF – krok po kroku przewodnik Aspose.Pdf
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
title: Jak utworzyć niestandardowy stan graficzny w PDF przy użyciu Aspose.Pdf
url: /pl/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć niestandardowy stan graficzny w PDF przy użyciu Aspose.Pdf

Jeśli potrzebujesz **utworzyć niestandardowy stan graficzny** w PDF, ten samouczek pokazuje kompletny proces z Aspose.Pdf dla .NET. Zobaczysz, jak edytować słownik zasobów strony, zdefiniować parametry przezroczystości i trybu mieszania oraz zapisać zaktualizowany plik na dysku.

Praca ze stanem graficznym pozwala kontrolować krycie linii, krycie wypełnienia oraz operacje mieszania na poziomie pojedynczych obiektów. Poniższy przykład modyfikuje pierwszą stronę istniejącego PDF, dodaje nowy wpis ExtGState o nazwie `GS0` i zapisuje wynik jako `output.pdf`. Nie są wymagane żadne zewnętrzne narzędzia poza biblioteką Aspose.Pdf.

Nauczysz się także, jak:

* Uzyskać dostęp do **słownika ExtGState** zasobów strony.
* Zbudować **słownik stanu graficznego PDF** z kluczami `CA`, `ca` i `BM`.
* Zastosować niestandardowy stan później w strumieniu zawartości (opcjonalny krok pokazany dla pełności).

Samouczek zakłada, że masz podstawowe środowisko programistyczne .NET oraz odwołanie do pakietu NuGet Aspose.Pdf.

## Wymagania wstępne

* .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.6+).
* Aspose.Pdf for .NET (instalacja za pomocą `dotnet add package Aspose.Pdf`).
* Plik PDF wejściowy znajdujący się w `YOUR_DIRECTORY/input.pdf`.

## Krok 1: Załaduj dokument PDF

Pierwsza operacja otwiera źródłowy PDF wewnątrz bloku `using`, dzięki czemu uchwyt pliku jest zwalniany automatycznie.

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

**Dlaczego to ważne:** Ładowanie dokumentu tworzy reprezentację w pamięci, która udostępnia strony, zasoby i niskopoziomowe obiekty COS niezbędne do edycji stanu graficznego.

## Krok 2: Pobierz pierwszą stronę i jej słownik zasobów

Strona PDF przechowuje swoje zasoby (czcionki, obrazy, stany graficzne itp.) w słowniku dołączonym do obiektu strony.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Wyjaśnienie:** `DictionaryEditor` zapewnia wygodny dostęp indeksowy do leżącego pod spodem słownika COS. Właściwość `Resources` zawiera wpisy takie jak `Font`, `XObject` i `ExtGState`.

## Krok 3: Uzyskaj (lub utwórz) wpis ExtGState

Klucz `ExtGState` może już istnieć. Jeśli nie, Aspose.Pdf tworzy dla Ciebie pusty słownik.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Dlaczego ten krok jest wymagany:** **Słownik ExtGState** to miejsce, w którym znajdują się niestandardowe obiekty stanu graficznego. Każdy wpis jest później odwoływany po nazwie (np. `GS0`) wewnątrz strumieni zawartości.

## Krok 4: Zbuduj nowy słownik stanu graficznego

Słownik stanu graficznego zawiera parametry wpływające na renderowanie. W tym przykładzie ustawiamy:

* `CA` – krycie linii (1 = w pełni nieprzezroczyste).
* `ca` – krycie wypełnienia (0.5 = 50 % przezroczyste).
* `BM` – tryb mieszania (`Normal`).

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

**Wgląd:** Klucze pochodzą ze specyfikacji PDF (§8.4.5). `CA` i `ca` kontrolują stałą alfa dla operacji rysowania linii i wypełniania odpowiednio. `BM` wybiera tryb mieszania używany podczas rysowania.

## Krok 5: Wstaw niestandardowy stan graficzny pod unikalną nazwą

Możesz wybrać dowolną nazwę, która nie koliduje z istniejącymi wpisami. Tutaj używamy `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Rezultat:** Słownik zasobów strony zawiera teraz wpis `/GS0`, który można odwołać operatorem `gs` w dowolnym strumieniu zawartości.

## Opcjonalny krok 6: Zastosuj niestandardowy stan graficzny do operacji rysowania

Jeśli chcesz od razu zobaczyć efekt, dodaj prostokąt wykorzystujący nowy stan.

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

**Wyjaśnienie:** `SetExtGraphicsState` wstawia operator `gs` z nazwą `GS0`. Następny prostokąt jest wypełniony z 50 % przezroczystością ze względu na zdefiniowaną wartość `ca`.

## Krok 7: Zapisz zmodyfikowany PDF

Na koniec zapisz zaktualizowany dokument do nowego pliku.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Gdy otworzysz `output.pdf` w przeglądarce PDF, wszelka zawartość narysowana przy użyciu `GS0` pojawi się z określoną przezroczystością i trybem mieszania.

### Oczekiwany wynik

* Plik `output.pdf` zawiera oryginalne strony oraz, jeśli wykonałeś opcjonalny krok, czerwony prostokąt renderowany z 50 % przezroczystością.
* Słownik zasobów strony zawiera teraz wpis podobny do:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Potwierdza to, że **niestandardowy stan graficzny** został pomyślnie dodany.

## Częste pytania i przypadki brzegowe

| Pytanie | Odpowiedź |
|----------|--------|
| **Co zrobić, jeśli strona nie ma wpisu ExtGState?** | `DictionaryEditor["ExtGState"]` automatycznie tworzy pusty słownik, więc możesz bezpiecznie dodawać wpisy bez wcześniejszego sprawdzania. |
| **Czy mogę ponownie używać tego samego stanu graficznego na wielu stronach?** | Tak. Utwórz słownik raz i dodaj odwołanie do słownika `/ExtGState` każdej strony, lub dodaj ten sam wpis do zasobów każdej strony. |
| **Czy muszę ręcznie zamykać dokument?** | Instrukcja `using` zwalnia obiekt `Document`, co powoduje zapis wszystkich zmian i zwolnienie uchwytów plików. |
| **Jakie tryby mieszania są obsługiwane?** | PDF 1.4+ definiuje `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` i `Luminosity`. Użyj dowolnej z tych nazw jako wartości klucza `BM`. |
| **Czym różni się to od użycia wysokopoziomowego API?** | Wysokopoziomowe API (np. `PdfPage.AddImage`) ukrywa stan graficzny. Edycja słownika COS daje precyzyjną kontrolę nad parametrami renderowania, które nie są dostępne w wysokopoziomowym API. |

## Podsumowanie

Wiesz już, jak **utworzyć niestandardowy stan graficzny** w PDF przy użyciu Aspose.Pdf, edytować słownik ExtGState, definiować parametry przezroczystości i trybu mieszania oraz zachować zmiany. Technika ta umożliwia zaawansowane efekty renderowania, takie jak przezroczyste nakładki, niestandardowe operacje mieszania i kontrolę stanu graficznego na poziomie pojedynczych obiektów.

## Kolejne kroki

* Zbadaj inne klucze stanu graficznego, takie jak `LW` (grubość linii) czy `LC` (kapitalizacja linii), aby dalej dostosowywać kreski. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Połącz wiele niestandardowych stanów, aby zbudować bibliotekę wielokrotnego użytku profili renderowania. *(secondary keyword: PDF graphics state dictionary)*
* Użyj operatora `SetExtGraphicsState` w połączeniu z renderowaniem tekstu, aby uzyskać efekty znaków wodnych z kontrolowaną przezroczystością. *(secondary keyword: PDF transparency settings)*
* Przejrzyj dokumentację Aspose.Pdf dotyczącą **low‑level COS manipulation**, aby uzyskać głębszy wgląd w wewnętrzne struktury PDF. *(secondary keyword: modify PDF resources dictionary)*

Śmiało dostosowuj kod do dokumentów wielostronicowych, innych wartości przezroczystości lub alternatywnych trybów mieszania. Eksperymentowanie odsłoni pełny potencjał niestandardowych stanów graficznych w Twoich przepływach pracy z PDF.

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}