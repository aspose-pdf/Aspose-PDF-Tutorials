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
language: hu
lastmod: 2026-12-20
og_description: Téglalap rajzolása PDF-re 50 % átlátszósággal az Aspose.Pdf for .NET
  használatával. Ez az útmutató bemutatja a pontos kódot, és elmagyarázza, miért számít
  minden hívás.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: Téglalap rajzolása PDF-re és átlátszóság hozzáadása – lépésről lépésre útmutató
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
title: Téglalap rajzolása PDF-re és átlátszóság hozzáadása – teljes útmutató
url: /hu/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# draw rectangle on pdf and add transparency – complete guide

Ha **draw rectangle on pdf**-t szeretnél **add transparency to pdf**-vel kombinálni, ez az útmutató egy kész, futtatható megoldást nyújt. Megtanulod, hogyan tölts be egy meglévő PDF‑et, hozd létre az `ExtGState` objektumot, amely az átlátszóságot definiálja, és hogyan jeleníts meg egy sárga téglalapot 50 % kitöltési átlátszósággal az Aspose.Pdf for .NET segítségével.

A tutorial mindent lefed, amire szükséged lehet: a szükséges NuGet csomagok, minden kódsor, a grafikai állapot jelentősége, valamint a gyakori hibák elkerülése, mint a hiányzó erőforrás-bejegyzések vagy érvénytelen átlátszósági értékek. A végére egy önálló példát kapsz, amelyet bármely C# projektbe beilleszthetsz.

## Prerequisites

Mielőtt elkezdenéd, győződj meg róla, hogy a következők rendelkezésedre állnak:

* .NET 6.0 SDK vagy újabb (a kód .NET Framework 4.7+‑vel is működik).  
* Visual Studio 2022 vagy bármely, C#‑t támogató IDE.  
* Aspose.Pdf for .NET licenc (az ingyenes értékelő verzió teszteléshez elegendő).  
* Egy `input.pdf` nevű PDF‑fájl, amelyet a kódból elérhető mappában helyeztél el.

További harmadik féltől származó könyvtárak nem szükségesek.

## Draw rectangle on pdf – load the document

Az első lépés a forrás‑PDF megnyitása. A `using` utasítás használata garantálja, hogy a dokumentum megfelelően felszabadul, elkerülve a fájlzárolásokat.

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

*Miért fontos*: A `Document` az egész PDF‑fájlt memóriában képviseli. `using` blokkban nyitva tartva a fájlt, a kezelő azonnal felszabadul, amint befejezzük a módosítások mentését.

## Add transparency to pdf – create an ExtGState entry

A PDF‑grafika egy **ExtGState** szótárat használ a grafikai állapot paramétereinek, például az átlátszóságnak a tárolására. Az Aspose.Pdf ezt a `ExtGState` osztályon keresztül teszi elérhetővé, amelyet a lap erőforrásaihoz adunk hozzá.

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

*Miért fontos*: A `FillOpacity` tulajdonság szabályozza, mennyire lesz átlátszó egy alakzat belseje. 0,5‑re állítva a téglalap kitöltése 50 % átlátszó lesz, ez a **add transparency to pdf** lényege.

### Practical tip

Ha több objektumnál is ugyanazt az átlátszóságot szeretnéd, használd újra ugyanazt a `GS0` bejegyzést az új `ExtGState` létrehozása helyett. Ez csökkenti a fájlméretet és rendezetten tartja az erőforrás‑szótárat.

## Create the rectangle graphic

Most már megrajzolhatjuk az alakzatot. A téglalapot a korábban definiált grafikai állapottal kapcsoljuk össze a `GraphicsState` tulajdonság beállításával.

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

*Miért fontos*: A `GraphicsState = "GS0"` beállítással azt mondjuk a PDF‑renderelőnek, hogy használja a korábban definiált átlátszósági értékeket. A téglalap sárga lesz, de a kitöltés tiszteletben tartja a 50 % átlátszóságot.

### Edge case

Ha a téglalap teljesen átlátszatlanul jelenik meg, ellenőrizd, hogy az `ExtGState` bejegyzés valóban hozzá lett-e adva a `page.Resources.ExtGState`‑hez. Egyes PDF‑ek több erőforrás‑szótárral rendelkeznek (pl. XObject‑ekhez); győződj meg róla, hogy a céloldalhoz tartozó szótárat módosítod.

## Save the modified PDF

Végül írjuk vissza a módosított dokumentumot a lemezre.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

A program futtatása után nyisd meg a `output.pdf`‑t. Egy sárga téglalapot kell látnod, amelynek belseje félig átlátszó, így az alatta lévő tartalom is látható lesz.

## Complete, runnable example

Mindent egy helyen, egyetlen fájlban összegezve, amelyet lefordíthatsz és futtathatsz.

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

**Expected output**

A program futtatása létrehozza az `output.pdf`‑t. Nyisd meg bármely PDF‑olvasóval, és egy sárga téglalapot látsz, amelynek belseje 50 % átlátszó, így a mögötte lévő szöveg vagy kép láthatóvá válik.

## Conclusion

Most már tudod, hogyan **draw rectangle on pdf**‑t és **add transparency to pdf**‑t használj az Aspose.Pdf for .NET‑tel. A kulcsfontosságú lépések:

1. Töltsd be a dokumentumot.  
2. Adj hozzá egy `ExtGState`‑t a kívánt átlátszósággal.  
3. Hozz létre egy `Rectangle` alakzatot, rendeld hozzá a grafikai állapotot, és add hozzá a laphoz.  
4. Mentsd el a dokumentumot.

Innen tovább kísérletezhetsz különböző színekkel, átlátszósági szintekkel vagy más alakzatokkal (ellipszisek, sokszögek). Érdemes lehet több grafikai állapot kombinálása is, hogy összetett rétegezési hatásokat érj el. Boldog kódolást!

## What Should You Learn Next?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás komplett, működő kódrészleteket és lépésről‑lépésre magyarázatokat tartalmaz, hogy segítsenek az API további funkcióinak elsajátításában és alternatív megvalósítási módok felfedezésében saját projektjeidben.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}