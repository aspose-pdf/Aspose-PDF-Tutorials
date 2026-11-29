---
category: general
date: 2026-11-28
description: Zmień przezroczystość PDF przy użyciu Aspose.PDF w C# i dowiedz się,
  jak efektywnie zapisywać zmodyfikowane pliki PDF.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change PDF transparency
- save modified PDF
language: pl
lastmod: 2026-11-28
og_description: Zmieniaj przezroczystość PDF przy użyciu Aspose.PDF w C#. Skorzystaj
  z tego pełnego przewodnika, aby edytować stany graficzne i zapisywać zmodyfikowane
  pliki PDF.
og_image_alt: Screenshot of C# code editing PDF transparency with Aspose.PDF
og_title: Zmiana przezroczystości PDF za pomocą Aspose.PDF – samouczek C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  headline: How to change PDF transparency with Aspose.PDF in C#
  type: TechArticle
- description: Change PDF transparency using Aspose.PDF in C# and learn how to save
    modified PDF files efficiently.
  name: How to change PDF transparency with Aspose.PDF in C#
  steps:
  - name: Load the PDF document
    text: '```csharp using Aspose.Pdf; using Aspose.Pdf.Operators; using Aspose.Pdf.XObjects;'
  - name: Access the first page’s resources
    text: '```csharp // Get the first page (pages are 1‑based) Page firstPage = pdfDocument.Pages[1];'
  - name: Retrieve or create the ExtGState dictionary
    text: '```csharp // Try to get the existing ExtGState dictionary; create it if
      missing CosPdfDictionary extGStateDict; if (resourcesEditor.ContainsKey("ExtGState"))
      { extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary(); } else
      { extGStateDict = new CosPdfDictionary(pdfDocument); resourcesEdit'
  - name: Build a new graphics state with opacity values
    text: '```csharp // Create an empty dictionary for the new graphics state CosPdfDictionary
      newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);'
  - name: Insert the graphics state into ExtGState
    text: '```csharp // Use a unique key (e.g., GS0) to store the new state extGStateDict.Add("GS0",
      newGraphicsState); ```'
  - name: Apply the graphics state to page content (optional)
    text: If you want to apply the new state to existing page elements, you must modify
      the page’s content stream. Below is a minimal example that draws a semi‑transparent
      rectangle using the newly created graphics state.
  - name: Save the modified PDF
    text: '```csharp // Persist the changes to a new file pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
      ```'
  - name: Next steps
    text: '- Experiment with different opacity values (`ca` and `CA`) to achieve the
      desired visual effect. - Apply the graphics state to multiple pages by iterating
      over `pdfDocument.Pages`. - Combine transparency changes with other graphic
      operations such as image overlay or text watermarking.'
  type: HowTo
tags:
- PDF
- C#
- Aspose.PDF
- graphics state
title: Jak zmienić przezroczystość PDF przy użyciu Aspose.PDF w C#
url: /pl/net/images-graphics/how-to-change-pdf-transparency-with-aspose-pdf-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak zmienić przezroczystość PDF przy użyciu Aspose.PDF w C#

Jeśli potrzebujesz **zmienić przezroczystość PDF** w dokumencie, ten przewodnik pokaże Ci dokładnie, jak to zrobić przy użyciu Aspose.PDF dla .NET. Dowiesz się także, jak prawidłowo **zapisować zmodyfikowane pliki PDF**, aby zmiany zostały zachowane.

Zmiana przezroczystości PDF jest częstym wymogiem, gdy chcesz nakładać znaki wodne, tworzyć półprzezroczyste adnotacje lub mieszać obrazy z zawartością leżącą pod spodem. Ten tutorial przeprowadzi Cię przez cały proces — od wczytania źródłowego PDF, przez aktualizację jego stanu graficznego, aż po zapisanie zmienionego pliku.

## Wymagania wstępne

- .NET 6.0 lub nowszy zainstalowany  
- Licencja Aspose.PDF for .NET (lub darmowy klucz ewaluacyjny)  
- Plik PDF o nazwie `input.pdf` znajdujący się w folderze, do którego możesz odwołać się (zamień `YOUR_DIRECTORY` na rzeczywistą ścieżkę)  

Żadne dodatkowe pakiety NuGet nie są wymagane poza `Aspose.Pdf`.

## Zmiana przezroczystości PDF – przewodnik krok po kroku

Podstawą zmiany przezroczystości PDF jest edycja słownika *ExtGState* w słowniku zasobów strony. Każdy wpis w tym słowniku definiuje stan graficzny, który obejmuje ustawienia przezroczystości i trybu mieszania.

### Krok 1: Załaduj dokument PDF

```csharp
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;

// Load the existing PDF
var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");
```

**Dlaczego ten krok jest ważny:**  
Otwarcie dokumentu tworzy reprezentację w pamięci, którą Aspose.PDF może modyfikować. Wszystkie kolejne zmiany są stosowane do tego obiektu przed jego zapisaniem.

### Krok 2: Uzyskaj dostęp do zasobów pierwszej strony

```csharp
// Get the first page (pages are 1‑based)
Page firstPage = pdfDocument.Pages[1];

// Create an editor for the page’s resource dictionary
var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Wyjaśnienie:**  
Słownik zasobów przechowuje obiekty takie jak czcionki, obrazy i wpisy *ExtGState*. Edycja go pozwala wstrzyknąć nowy stan graficzny kontrolujący przezroczystość.

### Krok 3: Pobierz lub utwórz słownik ExtGState

```csharp
// Try to get the existing ExtGState dictionary; create it if missing
CosPdfDictionary extGStateDict;
if (resourcesEditor.ContainsKey("ExtGState"))
{
    extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
}
else
{
    extGStateDict = new CosPdfDictionary(pdfDocument);
    resourcesEditor.Add("ExtGState", extGStateDict);
}
```

**Dlaczego to jest istotne:**  
Jeśli PDF już definiuje słownik *ExtGState*, musisz go ponownie użyć; w przeciwnym razie tworzysz nowy. To zapewnia, że PDF pozostaje prawidłowy.

### Krok 4: Zbuduj nowy stan graficzny z wartościami przezroczystości

```csharp
// Create an empty dictionary for the new graphics state
CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);

// Define the desired parameters
var graphicsStateEntries = new[]
{
    // CA – stroke opacity (1 = fully opaque)
    new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
    // ca – fill opacity (0.5 = 50 % transparent)
    new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
    // BM – blend mode (Normal is the default)
    new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
};

foreach (var entry in graphicsStateEntries)
{
    newGraphicsState.Add(entry);
}
```

**Wyjaśnienie:**  
- `CA` kontroluje przezroczystość operacji kreskowania (kontury).  
- `ca` kontroluje przezroczystość operacji wypełniania (kształty stałe).  
- `BM` określa, jak nowa zawartość miesza się z istniejącą. Ustawienie na **Normal** zachowuje standardowe zachowanie kompozycji.

### Krok 5: Wstaw stan graficzny do ExtGState

```csharp
// Use a unique key (e.g., GS0) to store the new state
extGStateDict.Add("GS0", newGraphicsState);
```

**Dlaczego to jest istotne:**  
Klucz (`GS0`) staje się odwołaniem, którego możesz użyć później w strumieniach zawartości, aby zastosować ustawienia przezroczystości.

### Krok 6: Zastosuj stan graficzny do zawartości strony (opcjonalnie)

Jeśli chcesz zastosować nowy stan do istniejących elementów strony, musisz zmodyfikować strumień zawartości strony. Poniżej znajduje się minimalny przykład rysujący półprzezroczysty prostokąt przy użyciu nowo utworzonego stanu graficznego.

```csharp
// Create a content stream operator to set the graphics state
var content = firstPage.Contents[1];
content.Operators.Insert(0, new SetGraphicsState("GS0"));

// Add a rectangle with the new state
content.Operators.Add(new Rectangle(100, 500, 200, 600));
content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
content.Operators.Add(new FillPath());
```

**Uwaga:**  
Jeśli potrzebujesz jedynie zmienić przezroczystość istniejących obiektów (np. znaków wodnych dodanych w innym miejscu), może być konieczne zlokalizowanie i zamiana ich odwołań do stanu graficznego. Ten scenariusz jest bardziej zaawansowany i wykracza poza zakres tego podstawowego tutorialu.

### Krok 7: Zapisz zmodyfikowany PDF

```csharp
// Persist the changes to a new file
pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");
```

**Dlaczego to jest istotne:**  
Wywołanie `Save` zapisuje zaktualizowany dokument na dysk. Plik zawiera teraz nowy stan graficzny (`GS0`) oraz wszelką dodatkową zawartość, którą dodałeś.

## Zapis zmodyfikowanego PDF – najlepsze praktyki

- **Nadpisywanie vs. nowy plik:** Nadpisywanie oryginału może być ryzykowne; zapis do nowej lokalizacji (`output.pdf`) zachowuje źródło.  
- **Wskazówka dotycząca wydajności:** Jeśli przetwarzasz wiele stron, grupuj modyfikacje przed wywołaniem `Save`, aby uniknąć powtarzających się operacji I/O.  
- **Sprawdzenie licencji:** Upewnij się, że licencja Aspose.PDF jest zastosowana (`License license = new License(); license.SetLicense("Aspose.Pdf.lic");`) przed zapisem, w przeciwnym razie zostanie dodany znak wodny wersji próbnej.

## Typowe pułapki i jak ich unikać

| Objaw | Przyczyna | Rozwiązanie |
|---------|-------|-----|
| `KeyNotFoundException` przy dostępie do `"ExtGState"` | Strona nie posiada słownika ExtGState. | Użyj logiki tworzenia z **Kroku 3**, aby dodać go w razie braku. |
| Przezroczystość niewidoczna w przeglądarce PDF | Przeglądarka buforuje starą zawartość lub stan graficzny nie został zastosowany do żadnych obiektów. | Upewnij się, że odwołujesz się do nowego stanu (`GS0`) w strumieniu zawartości, jak pokazano w **Kroku 6**. |
| Plik wyjściowy jest uszkodzony | Niepasująca wersja PDF lub brak wymaganych obiektów. | Zawsze pozwól Aspose.PDF zarządzać odwołaniami do obiektów; unikaj ręcznej manipulacji niskopoziomowymi obiektami COS poza pokazanymi krokami. |

## Pełny działający przykład

Poniżej znajduje się kompletny, gotowy do uruchomienia program konsolowy, który zawiera wszystkie kroki:

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Operators;
using Aspose.Pdf.XObjects;
using Aspose.Pdf;
using Aspose.Pdf.Text;

class Program
{
    static void Main()
    {
        // Optional: apply your license here
        // var license = new License();
        // license.SetLicense("Aspose.Pdf.lic");

        // 1. Load the PDF
        var pdfDocument = new Document(@"YOUR_DIRECTORY\input.pdf");

        // 2. Get first page and its resources
        Page firstPage = pdfDocument.Pages[1];
        var resourcesEditor = new DictionaryEditor(firstPage.Resources);

        // 3. Retrieve or create ExtGState dictionary
        CosPdfDictionary extGStateDict;
        if (resourcesEditor.ContainsKey("ExtGState"))
            extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
        else
        {
            extGStateDict = new CosPdfDictionary(pdfDocument);
            resourcesEditor.Add("ExtGState", extGStateDict);
        }

        // 4. Create new graphics state (50 % fill opacity)
        CosPdfDictionary newGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
        var entries = new[]
        {
            new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
            new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
            new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
        };
        foreach (var e in entries) newGraphicsState.Add(e);

        // 5. Add graphics state to ExtGState dictionary
        extGStateDict.Add("GS0", newGraphicsState);

        // 6. (Optional) Apply the state to draw a semi‑transparent rectangle
        var content = firstPage.Contents[1];
        content.Operators.Insert(0, new SetGraphicsState("GS0"));
        content.Operators.Add(new Rectangle(100, 500, 200, 600));
        content.Operators.Add(new SetFillColor(Color.FromRgb(255, 0, 0)));
        content.Operators.Add(new FillPath());

        // 7. Save the modified PDF
        pdfDocument.Save(@"YOUR_DIRECTORY\output.pdf");

        Console.WriteLine("PDF transparency changed and saved as output.pdf");
    }
}
```

**Oczekiwany rezultat:**  
Uruchomienie programu tworzy `output.pdf` w tym samym katalogu. Otwarcie pliku w dowolnej przeglądarce PDF pokazuje półprzezroczysty czerwony prostokąt (50 % przezroczystość wypełnienia) na pierwszej stronie. Zawartość leżąca pod spodem pozostaje w pełni widoczna, ponieważ przezroczystość wypełnienia została zmniejszona.

## Podsumowanie

Teraz wiesz, jak **zmienić przezroczystość PDF** przy użyciu Aspose.PDF dla .NET oraz jak prawidłowo **zapisować zmodyfikowane pliki PDF**. Tutorial obejmował wczytywanie dokumentu, edycję słownika *ExtGState*, tworzenie własnego stanu graficznego, opcjonalne zastosowanie go do zawartości strony oraz utrwalenie zmian.

### Kolejne kroki

- Eksperymentuj z różnymi wartościami przezroczystości (`ca` i `CA`), aby uzyskać pożądany efekt wizualny.  
- Zastosuj stan graficzny do wielu stron, iterując po `pdfDocument.Pages`.  
- Połącz zmiany przezroczystości z innymi operacjami graficznymi, takimi jak nakładanie obrazów czy znakowanie tekstem.  

Opanowując te techniki, możesz budować zaawansowane potoki przetwarzania PDF, które programowo obsługują przezroczystość, mieszanie i stylizację wizualną. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Zapisz zmodyfikowany PDF przy użyciu Aspose.PDF – Kompletny przewodnik C#](/pdf/english/net/document-manipulation/save-modified-pdf-with-aspose-pdf-complete-c-guide/)
- [Dodaj przezroczystość do PDF przy użyciu Aspose.PDF – Kompletny przewodnik C#](/pdf/english/net/programming-with-stamps-and-watermarks/add-transparency-to-pdf-with-aspose-pdf-complete-c-guide/)
- [Zmień nieprzezroczystość PDF przy użyciu Aspose.PDF – Kompletny przewodnik C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}