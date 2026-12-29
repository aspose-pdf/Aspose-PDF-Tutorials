---
category: document-processing
date: 2026-12-28
description: Erfahren Sie, wie Sie die Füll‑Opazität in einem PDF mit Aspose.PDF ändern,
  modifizierte PDF‑Dateien speichern und den Mischmodus für benutzerdefinierte Transparenz
  anwenden.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: de
lastmod: 2026-12-28
og_description: Ändern Sie die Füll‑Opazität in einem PDF, speichern Sie das modifizierte
  PDF und wenden Sie den Mischmodus mit Aspose.PDF an. Folgen Sie diesem vollständigen
  Beispiel, um die PDF‑Transparenz zu steuern.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Füll‑Opazität in einem PDF mit Aspose.PDF ändern – Schritt‑für‑Schritt‑Anleitung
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
title: Wie man die Füll‑Deckkraft in einem PDF mit Aspose.PDF ändert
url: /de/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man die Füll‑Opazität in einem PDF mit Aspose.PDF ändert

Wenn Sie die **Füll‑Opazität** in einem bestehenden PDF ändern müssen, bietet dieser Leitfaden eine vollständige, ausführbare Lösung. Sie lernen, wie Sie die Füll‑Opazität anpassen, einen Mischmodus anwenden und **geänderte PDF**‑Dateien mit der Aspose.PDF‑Bibliothek für .NET **speichern**.

Das Ändern der Füll‑Opazität ist ein häufiges Bedürfnis, wenn Sie Wasserzeichen erstellen, Grafiken überlagern oder subtile Schattierungen hinzufügen möchten. Die nachfolgenden Schritte decken alles ab, von der Projekt‑Einrichtung bis zur Überprüfung des resultierenden PDFs.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 SDK oder später installiert  
* Visual Studio 2022 (oder jede C#‑IDE)  
* Eine Aspose.PDF für .NET‑Lizenz oder einen kostenlosen Evaluierungsschlüssel  
* Eine PDF‑Datei namens `input.pdf`, die in einem Ordner liegt, den Sie im Code referenzieren können  

Diese Anforderungen sind minimal; der Code funktioniert unter Windows, macOS und Linux, da Aspose.PDF plattformunabhängig ist.

## Schritt 1: Erstellen Sie ein neues C#‑Konsolenprojekt

Öffnen Sie ein Terminal oder die Visual‑Studio‑Eingabeaufforderung und führen Sie aus:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Der Befehl `dotnet add package` holt die neueste stabile Aspose.PDF‑Version, die das Graphics‑State‑Dictionary unterstützt, das zum **Ändern der PDF‑Transparenz** benötigt wird.

## Schritt 2: Laden Sie das PDF‑Dokument

Ersetzen Sie `YOUR_DIRECTORY/` durch den absoluten oder relativen Pfad, der `input.pdf` enthält.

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

Das Laden des Dokuments innerhalb eines `using`‑Blocks garantiert, dass alle Dateihandles nach Abschluss der Operation automatisch freigegeben werden.

## Schritt 3: Erstellen Sie ein Graphics‑State‑Objekt mit der gewünschten Opazität

Aspose.PDF stellt die Klasse `GraphicsState` bereit, die direkt auf das PDF‑**ExtGState**‑Dictionary abbildet. Sie können die Füll‑Opazität (`FillOpacity`), die Strich‑Opazität (`StrokeOpacity`) und den Mischmodus (`BlendMode`) auf diesem Objekt setzen.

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

* `FillOpacity` steuert die Opazität gefüllter Pfade – das ist die **Füll‑Opazität ändern**, nach der Sie gefragt haben.  
* `StrokeOpacity` steuert die Opazität von Strich‑Pfaden.  
* `BlendMode` ermöglicht das Anwenden eines benutzerdefinierten Mischmodus; `Normal` ist der Standard, Sie können ihn jedoch durch jeden PDF‑Standardnamen wie `Multiply` oder `Overlay` ersetzen.

### Profi‑Tipp
Wenn Sie mehrere Opazitätseinstellungen benötigen, erstellen Sie zusätzliche Einträge (`GS1`, `GS2`, …) und referenzieren Sie den entsprechenden Schlüssel im Content‑Stream.

## Schritt 4: Verwenden Sie den Graphics‑State in einem Content‑Stream (optional)

Um den Effekt sofort zu sehen, können Sie ein halbtransparentes Rechteck zeichnen, das den neuen Graphics‑State verwendet. Die Klasse `ContentStream` ermöglicht das Erstellen von Low‑Level‑PDF‑Operatoren.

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

Wenn Sie nur vorhandene Objekte ändern müssen, können Sie den ursprünglichen Content‑Stream bearbeiten, anstatt einen neuen hinzuzufügen. Dieser Ansatz ist fortgeschrittener und wird im Abschnitt **Aspose PDF example** weiter unten behandelt.

## Schritt 5: Speichern Sie das geänderte PDF

Schreiben Sie schließlich das aktualisierte Dokument in eine neue Datei:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Die Methode `Save` überschreibt jede vorhandene Datei mit demselben Namen, sodass Sie bei Bedarf auch den Originaldateinamen verwenden können, um die Quelle zu ersetzen.

### Erwartete Ausgabe

Das Ausführen des Programms gibt eine Bestätigungszeile aus:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Das Öffnen von `output.pdf` zeigt die Originalseite plus ein halbtransparentes blaues Rechteck (wenn Sie den optionalen Content‑Stream hinzugefügt haben). Die Füll‑Opazität des Rechtecks beträgt 50 %, was demonstriert, dass die **Füll‑Opazität ändern**‑Operation erfolgreich war.

## Vollständiger Quellcode – ein komplettes **Aspose PDF Beispiel**

Kopieren Sie den folgenden Code in Ihre `Program.cs`‑Datei, passen Sie den Pfad `pdfDir` an und führen Sie ihn ohne weitere Änderungen aus.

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

Das Ausführen dieses Programms erzeugt ein `output.pdf`, das dieselben Seiten wie `input.pdf` enthält, plus die von Ihnen definierten Transparenz‑Änderungen.

## Häufige Fragen und Edge‑Case‑Behandlung

### Wie unterscheidet sich das von der Verwendung von `PdfCanvas`?

`PdfCanvas` bietet High‑Level‑Zeichenmethoden, abstrahiert jedoch das Low‑Level‑Graphics‑State‑Dictionary. Das direkte Bearbeiten von `ExtGState` (wie gezeigt) gibt Ihnen eine feinkörnige Kontrolle über das **Ändern der PDF‑Transparenz** für beliebige vorhandene Inhalte, nicht nur für neu gezeichnete Objekte.

### Was ist, wenn das PDF bereits einen `ExtGState`‑Eintrag mit dem Namen `GS0` enthält?

Das Zuweisen eines neuen Eintrags mit demselben Schlüssel überschreibt die vorherige Definition. Wenn Sie das Original erhalten möchten, wählen Sie einen anderen Schlüssel (z. B. `GS1`) und referenzieren Sie diesen Schlüssel in Ihrem Content‑Stream.

### Kann ich die Opazität nur für einen Teil der Objekte auf der Seite ändern?

Ja. Fügen Sie `q` (Grafik‑Zustand speichern) vor den Objekten ein, die Sie beeinflussen möchten, wenden Sie `GS0 gs` an, zeichnen Sie die Objekte und schließen Sie mit `Q` (Grafik‑Zustand wiederherstellen) ab. Dadurch wird die Opazitätsänderung nur auf die ausgewählten Zeichenbefehle beschränkt.

### Ist die Klasse `GraphicsState` in allen Aspose.PDF‑Versionen verfügbar?

`GraphicsState` ist seit Version 21.12 Teil von Aspose.PDF für .NET. Wenn Sie eine ältere Version verwenden, aktualisieren Sie bitte auf das neueste Paket, um auf die oben gezeigten Eigenschaften zugreifen zu können.

## Fazit

Sie wissen jetzt, wie Sie **die Füll‑Opazität** in einem PDF mit Aspose.PDF **ändern**, wie Sie **einen Mischmodus anwenden** und **geänderte PDF**‑Dateien sicher **speichern**. Das Beispiel demonstriert sowohl die Low‑Level‑Manipulation des Graphics‑State‑Dictionaries als auch das optionale Hinzufügen eines Content‑Streams, um den Effekt zu visualisieren.

Als Nächstes können Sie verwandte Themen wie **Strich‑Opazität ändern**, **Bildwasserzeichen mit Transparenz hinzufügen** oder **Batch‑Verarbeitung mehrerer PDFs** erkunden. All diese bauen auf denselben `GraphicsState`‑Grundlagen auf, die Sie gerade gemeistert haben. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [PDF-Opazität mit Aspose.PDF ändern – Vollständige C#‑Anleitung](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Wie man PDF‑Transparenz in C# mit Aspose.Pdf ändert](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Wie man Stempelpositionen in PDFs mit Aspose.PDF .NET ändert | Formulare & Anmerkungen](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}