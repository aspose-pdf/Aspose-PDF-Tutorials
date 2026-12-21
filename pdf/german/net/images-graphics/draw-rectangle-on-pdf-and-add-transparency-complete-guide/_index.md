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
language: de
lastmod: 2026-12-20
og_description: Rechteck mit 50 %iger Transparenz in ein PDF zeichnen mit Aspose.Pdf
  für .NET. Dieses Tutorial zeigt den genauen Code und erklärt, warum jeder Aufruf
  wichtig ist.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: Rechteck in PDF zeichnen und Transparenz hinzufügen – Schritt‑für‑Schritt‑Anleitung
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
url: /de/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Rechteck auf PDF zeichnen und Transparenz hinzufügen – vollständige Anleitung

Wenn Sie ein **Rechteck auf PDF** zeichnen und **Transparenz zu PDF hinzufügen** möchten, bietet Ihnen diese Anleitung eine sofort einsatzbereite Lösung. Sie lernen, wie Sie ein vorhandenes PDF laden, ein `ExtGState`‑Objekt erstellen, das die Opazität definiert, und ein gelbes Rechteck mit 50 % Fülltransparenz mit Aspose.Pdf für .NET rendern.

Das Tutorial deckt alles ab, was Sie benötigen: erforderliche NuGet‑Pakete, jede Codezeile, warum der Grafik‑State wichtig ist und wie Sie häufige Fallstricke wie fehlende Ressourceneinträge oder ungültige Opazitätswerte vermeiden. Am Ende haben Sie ein eigenständiges Beispiel, das Sie in jedes C#‑Projekt einbinden können.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 SDK oder neuer (der Code funktioniert auch mit .NET Framework 4.7+).  
* Visual Studio 2022 oder eine beliebige IDE, die C# unterstützt.  
* Eine Aspose.Pdf für .NET‑Lizenz (die kostenlose Evaluierung reicht für Tests).  
* Eine PDF‑Datei namens `input.pdf`, die in einem Ordner liegt, den Sie aus Ihrem Code referenzieren können.

Weitere Drittanbieter‑Bibliotheken sind nicht erforderlich.

## Rechteck auf PDF zeichnen – Dokument laden

Der erste Schritt besteht darin, das Quell‑PDF zu öffnen. Die Verwendung einer `using`‑Anweisung garantiert, dass das Dokument korrekt freigegeben wird und Datei‑Locks vermieden werden.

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

*Warum das wichtig ist*: `Document` repräsentiert die gesamte PDF‑Datei im Speicher. Das Öffnen mit einem `using`‑Block sorgt dafür, dass das Dateihandle sofort freigegeben wird, sobald wir die Änderungen gespeichert haben.

## Transparenz zu PDF hinzufügen – ExtGState‑Eintrag erstellen

PDF‑Grafiken verwenden ein **ExtGState**‑Dictionary, um Grafik‑State‑Parameter wie Opazität zu speichern. Aspose.Pdf stellt dies über die Klasse `ExtGState` bereit, die Sie zu den Ressourcen der Seite hinzufügen.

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

*Warum das wichtig ist*: Die Eigenschaft `FillOpacity` steuert, wie transparent das Innere einer Form wird. Wird sie auf 0.5 gesetzt, ist die Füllung des Rechtecks zu 50 % transparent – das Kernstück von **Transparenz zu PDF hinzufügen**.

### Praktischer Hinweis

Wenn Sie dieselbe Opazität für mehrere Objekte benötigen, verwenden Sie denselben `GS0`‑Eintrag statt jedes Mal ein neues `ExtGState` zu erzeugen. Das reduziert die Dateigröße und hält das Ressourcen‑Dictionary übersichtlich.

## Das Rechteck‑Grafikobjekt erstellen

Jetzt können wir die Form zeichnen. Wir verknüpfen das Rechteck mit dem gerade definierten Grafik‑State, indem wir dessen `GraphicsState`‑Eigenschaft setzen.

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

*Warum das wichtig ist*: Durch `GraphicsState = "GS0"` teilen wir dem PDF‑Renderer mit, die zuvor definierten Opazitätswerte zu verwenden. Das Rechteck erscheint gelb, aber die Füllung respektiert die 50 % Transparenz.

### Randfall

Falls das Rechteck vollständig undurchsichtig erscheint, prüfen Sie, ob der `ExtGState`‑Eintrag korrekt zu `page.Resources.ExtGState` hinzugefügt wurde. Einige PDFs enthalten mehrere Ressourcen‑Dictionaries (z. B. für XObjects); stellen Sie sicher, dass Sie das Dictionary der Ziel‑Seite bearbeiten.

## Modifiziertes PDF speichern

Zum Schluss schreiben wir das aktualisierte Dokument zurück auf die Festplatte.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Nach dem Ausführen des Programms öffnen Sie `output.pdf`. Sie sollten ein gelbes Rechteck sehen, dessen Innenbereich halbtransparent ist, sodass darunterliegende Inhalte sichtbar werden.

## Vollständiges, ausführbares Beispiel

Alle Schritte zusammengeführt, hier eine einzelne Datei, die Sie kompilieren und ausführen können.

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

**Erwartete Ausgabe**

Das Ausführen des Programms erzeugt `output.pdf`. Öffnen Sie die Datei in einem beliebigen PDF‑Viewer und Sie sehen ein gelbes Rechteck, dessen Innenbereich zu 50 % transparent ist und darunterliegenden Text oder Bilder durchscheinen lässt.

## Fazit

Sie wissen jetzt, wie Sie **Rechteck auf PDF zeichnen** und **Transparenz zu PDF hinzufügen** mit Aspose.Pdf für .NET. Die wichtigsten Schritte sind:

1. Dokument laden.  
2. Ein `ExtGState` mit der gewünschten Opazität hinzufügen.  
3. Ein `Rectangle`‑Objekt erstellen, den Grafik‑State zuweisen und zur Seite hinzufügen.  
4. Dokument speichern.

Ab hier können Sie mit verschiedenen Farben, Opazitätsstufen oder anderen Formen (Ellipsen, Polygone) experimentieren. Sie können auch mehrere Grafik‑States kombinieren, um komplexe Ebeneneffekte zu erzielen. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}