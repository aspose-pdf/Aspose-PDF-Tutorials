---
category: general
date: 2026-12-02
description: Erfahren Sie, wie Sie einen benutzerdefinierten Grafikstatus in einem
  PDF mit Aspose.Pdf erstellen. Der Leitfaden behandelt die Bearbeitung von ExtGState,
  Transparenzeinstellungen und das Speichern des modifizierten Dokuments.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: de
lastmod: 2026-12-02
og_description: Erstellen Sie einen benutzerdefinierten Grafikstatus in einem PDF
  mit Aspose.Pdf. Dieses Tutorial zeigt, wie man das ExtGState‑Wörterbuch bearbeitet,
  Transparenz einstellt und das Ergebnis speichert.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Erstellen Sie einen benutzerdefinierten Grafikzustand in PDF – Schritt‑für‑Schritt
  Aspose.Pdf‑Anleitung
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
title: Wie man einen benutzerdefinierten Grafikzustand in einem PDF mit Aspose.Pdf
  erstellt
url: /de/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man benutzerdefinierten Grafikzustand in einem PDF mit Aspose.Pdf erstellt

Wenn Sie **benutzerdefinierten Grafikzustand** in einem PDF erstellen müssen, zeigt dieses Tutorial den vollständigen Prozess mit Aspose.Pdf für .NET. Sie sehen, wie man das Ressourcen‑Dictionary einer Seite bearbeitet, Transparenz‑ und Mischmodus‑Parameter definiert und die aktualisierte Datei wieder auf die Festplatte schreibt.

Die Arbeit mit Grafikzuständen ermöglicht die Steuerung von Strich‑Deckkraft, Füll‑Deckkraft und Misch‑Operationen auf Objekt‑Basis. Das nachstehende Beispiel modifiziert die erste Seite eines bestehenden PDFs, fügt einen neuen ExtGState‑Eintrag namens `GS0` hinzu und speichert das Ergebnis als `output.pdf`. Keine externen Werkzeuge sind über die Aspose.Pdf‑Bibliothek hinaus erforderlich.

Sie lernen außerdem:

* Den **ExtGState‑Dictionary** der Ressourcen einer Seite zuzugreifen.
* Ein **PDF‑Grafikzustands‑Dictionary** mit den Schlüsseln `CA`, `ca` und `BM` zu erstellen.
* Den benutzerdefinierten Zustand später in einem Inhaltsstrom anzuwenden (optional, zur Vollständigkeit gezeigt).

Das Tutorial geht davon aus, dass Sie eine grundlegende .NET‑Entwicklungsumgebung und einen Verweis auf das Aspose.Pdf‑NuGet‑Paket haben.

## Voraussetzungen

* .NET 6.0 oder höher (der Code funktioniert auch mit .NET Framework 4.6+).
* Aspose.Pdf für .NET (Installation via `dotnet add package Aspose.Pdf`).
* Eine Eingabe‑PDF‑Datei unter `YOUR_DIRECTORY/input.pdf`.

## Schritt 1: PDF‑Dokument laden

Der erste Vorgang öffnet das Quell‑PDF innerhalb eines `using`‑Blocks, sodass das Dateihandle automatisch freigegeben wird.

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

**Warum das wichtig ist:** Das Laden des Dokuments erzeugt eine In‑Memory‑Repräsentation, die Seiten, Ressourcen und Low‑Level‑COS‑Objekte bereitstellt, die für die Bearbeitung des Grafikzustands erforderlich sind.

## Schritt 2: Erste Seite und ihr Ressourcen‑Dictionary abrufen

Eine PDF‑Seite speichert ihre Ressourcen (Schriften, Bilder, Grafikzustände usw.) in einem Dictionary, das dem Seitenobjekt zugeordnet ist.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Erläuterung:** `DictionaryEditor` bietet bequemen indexbasierten Zugriff auf das zugrunde liegende COS‑Dictionary. Die Eigenschaft `Resources` enthält Einträge wie `Font`, `XObject` und `ExtGState`.

## Schritt 3: Zugriff (oder Erstellung) des ExtGState‑Eintrags

Der Schlüssel `ExtGState` kann bereits existieren. Falls nicht, erstellt Aspose.Pdf für Sie ein leeres Dictionary.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Warum dieser Schritt erforderlich ist:** Das **ExtGState‑Dictionary** ist der Ort, an dem benutzerdefinierte Grafikzustands‑Objekte leben. Jeder Eintrag wird später im Inhaltsstrom über seinen Namen (z. B. `GS0`) referenziert.

## Schritt 4: Neues Grafikzustands‑Dictionary erstellen

Ein Grafikzustands‑Dictionary enthält Parameter, die das Rendering beeinflussen. In diesem Beispiel setzen wir:

* `CA` – Strich‑Deckkraft (1 = vollständig undurchsichtig).
* `ca` – Füll‑Deckkraft (0,5 = 50 % transparent).
* `BM` – Mischmodus (`Normal`).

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

**Einblick:** Die Schlüssel folgen der PDF‑Spezifikation (§ 8.4.5). `CA` und `ca` steuern die Alpha‑Konstante für Strich‑ bzw. Nicht‑Strich‑Operationen. `BM` wählt den beim Zeichnen zu verwendenden Mischmodus.

## Schritt 5: Benutzerdefinierten Grafikzustand unter einem eindeutigen Namen einfügen

Sie können jeden Namen wählen, der nicht mit bestehenden Einträgen kollidiert. Hier verwenden wir `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Ergebnis:** Das Ressourcen‑Dictionary der Seite enthält nun einen Eintrag `/GS0`, der über den Operator `gs` in jedem Inhaltsstrom referenziert werden kann.

## Optionaler Schritt 6: Benutzerdefinierten Grafikzustand auf eine Zeichenoperation anwenden

Wenn Sie den Effekt sofort sehen möchten, fügen Sie ein einfaches Rechteck hinzu, das den neuen Zustand verwendet.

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

**Erläuterung:** `SetExtGraphicsState` fügt den `gs`‑Operator mit dem Namen `GS0` ein. Das nachfolgende Rechteck wird mit 50 % Deckkraft gefüllt, weil wir den `ca`‑Wert definiert haben.

## Schritt 7: Modifiziertes PDF speichern

Schließlich schreiben wir das aktualisierte Dokument in eine neue Datei.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Wenn Sie `output.pdf` in einem PDF‑Betrachter öffnen, wird jeder mit `GS0` gezeichnete Inhalt mit der angegebenen Transparenz und dem Mischmodus dargestellt.

### Erwartete Ausgabe

* Die Datei `output.pdf` enthält die ursprünglichen Seiten plus, falls Sie den optionalen Schritt ausgeführt haben, ein rotes Rechteck, das mit 50 % Deckkraft gerendert wird.
* Das Ressourcen‑Dictionary der Seite enthält nun einen Eintrag ähnlich wie:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Damit wird bestätigt, dass der **benutzerdefinierte Grafikzustand** erfolgreich hinzugefügt wurde.

## Häufige Fragen und Randfälle

| Frage | Antwort |
|----------|--------|
| **Was ist, wenn die Seite keinen ExtGState‑Eintrag hat?** | `DictionaryEditor["ExtGState"]` erstellt automatisch ein leeres Dictionary, sodass Sie Einträge ohne vorherige Prüfung sicher hinzufügen können. |
| **Kann ich denselben Grafikzustand auf mehreren Seiten wiederverwenden?** | Ja. Erstellen Sie das Dictionary einmal und fügen Sie einen Verweis zu jedem `/ExtGState`‑Dictionary der Seite hinzu, oder fügen Sie denselben Eintrag zu den Ressourcen jeder Seite hinzu. |
| **Muss ich das Dokument manuell schließen?** | Die `using`‑Anweisung disposiert das `Document`‑Objekt, das alle Änderungen flush‑t und Dateihandles freigibt. |
| **Welche Mischmodi werden unterstützt?** | PDF 1.4+ definiert `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` und `Luminosity`. Verwenden Sie einen dieser Namen als Wert für den Schlüssel `BM`. |
| **Wie unterscheidet sich das von der Verwendung der High‑Level‑API?** | Die High‑Level‑API (z. B. `PdfPage.AddImage`) abstrahiert den Grafikzustand. Das Bearbeiten des COS‑Dictionaries gibt Ihnen eine feinkörnige Kontrolle über Rendering‑Parameter, die die High‑Level‑API nicht bereitstellt. |

## Zusammenfassung

Sie wissen jetzt, wie man **benutzerdefinierten Grafikzustand** in einem PDF mit Aspose.Pdf erstellt, das ExtGState‑Dictionary bearbeitet, Deckkraft‑ und Mischmodus‑Parameter definiert und die Änderungen persistiert. Diese Technik ermöglicht fortgeschrittene Rendering‑Effekte wie transparente Overlays, benutzerdefinierte Misch‑Operationen und pro‑Objekt‑Grafiksteuerung.

## Nächste Schritte

* Erkunden Sie weitere Grafikzustands‑Schlüssel wie `LW` (Linienstärke) oder `LC` (Linienende), um Striche weiter zu individualisieren. *(secondary keyword: Aspose.Pdf ExtGState editing)*
* Kombinieren Sie mehrere benutzerdefinierte Zustände, um eine Bibliothek wiederverwendbarer Rendering‑Profile aufzubauen. *(secondary keyword: PDF graphics state dictionary)*
* Verwenden Sie den `SetExtGraphicsState`‑Operator zusammen mit Text‑Rendering, um Wasserzeichen‑Effekte mit kontrollierter Deckkraft zu erzielen. *(secondary keyword: PDF transparency settings)*
* Lesen Sie die Aspose.Pdf‑Dokumentation zu **Low‑Level‑COS‑Manipulation** für tiefere Einblicke in die PDF‑Interna. *(secondary keyword: modify PDF resources dictionary)*

Passen Sie den Code gern für mehrseitige Dokumente, andere Deckkraft‑Werte oder alternative Mischmodi an. Durch Experimentieren entdecken Sie das volle Potenzial benutzerdefinierter Grafikzustände in Ihren PDF‑Workflows.

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man Grafikzustand zu PDF hinzufügt und Transparenz mit Aspose.PDF steuert](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Grafikzustand zu PDF mit Aspose.Pdf hinzufügen – Schritt‑für‑Schritt‑Anleitung](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [Wie man leeren Grafikzustand in einem PDF mit C# erstellt](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}