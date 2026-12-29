---
category: document-processing
date: 2026-12-28
description: Tanulja meg, hogyan változtathatja meg a kitöltés átlátszatlanságát egy
  PDF-ben az Aspose.PDF használatával, mentse el a módosított PDF-fájlokat, és alkalmazzon
  keverési módot az egyéni átlátszósághoz.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: hu
lastmod: 2026-12-28
og_description: Módosítsa a kitöltés átlátszóságát egy PDF-ben, mentse a módosított
  PDF-et, és alkalmazzon keverési módot az Aspose.PDF segítségével. Kövesse ezt a
  teljes példát a PDF átlátszóságának vezérléséhez.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Az Aspose.PDF használatával a kitöltés átlátszóságának módosítása PDF-ben
  – lépésről lépésre útmutató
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
title: Hogyan változtassuk meg a kitöltés átlátszóságát egy PDF-ben az Aspose.PDF
  segítségével
url: /hu/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan változtassuk meg a kitöltés átlátszóságát PDF-ben az Aspose.PDF segítségével

Ha egy meglévő PDF-ben **meg kell változtatni a kitöltés átlátszóságát**, ez az útmutató egy teljes, futtatható megoldást nyújt. Megtanulod, hogyan állítsd be a kitöltés átlátszóságát, alkalmazz keverési módot, és **mentsd el a módosított PDF** fájlokat az Aspose.PDF .NET könyvtár segítségével.

A kitöltés átlátszóságának módosítása gyakori igény, ha vízjelet, átfedő grafikát szeretnél létrehozni, vagy finom árnyékolást hozzáadni. Az alábbi lépések mindent lefednek a projekt beállításától a létrejött PDF ellenőrzéséig.

## Előfeltételek

Mielőtt elkezdenéd, győződj meg róla, hogy rendelkezel:

* .NET 6.0 SDK vagy újabb telepítve  
* Visual Studio 2022 (vagy bármely C# IDE)  
* Aspose.PDF for .NET licenc vagy egy ingyenes értékelő kulcs  
* Egy `input.pdf` nevű PDF fájl, amely egy olyan mappában van, amelyre a kódból hivatkozhatsz  

Ezek az előfeltételek minimálisak; a kód Windows, macOS és Linux rendszereken is működik, mivel az Aspose.PDF platform‑független.

## 1. lépés: Új C# konzolprojekt létrehozása

Nyiss egy terminált vagy a Visual Studio parancssort, és futtasd:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

`dotnet add package` parancs letölti a legújabb stabil Aspose.PDF verziót, amely támogatja a grafikai állapot szótárát, amely a **PDF átlátszóság módosításához** szükséges.

## 2. lépés: PDF dokumentum betöltése

Cseréld le a `YOUR_DIRECTORY/`-t a `input.pdf`-t tartalmazó abszolút vagy relatív útvonalra.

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

A dokumentum betöltése egy `using` blokkban garantálja, hogy a művelet befejezése után minden fájlkezelő automatikusan felszabadul.

## 3. lépés: Grafikai állapot objektum létrehozása a kívánt átlátszósággal

Aspose.PDF a `GraphicsState` osztályt teszi elérhetővé, amely közvetlenül a PDF **ExtGState** szótárához térképezi. Ezen az objektumon beállíthatod a kitöltés átlátszóságát (`FillOpacity`), a körvonal átlátszóságát (`StrokeOpacity`) és a keverési módot (`BlendMode`).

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

* `FillOpacity` szabályozza a kitöltött útvonalak átlátszóságát – ez a **kitöltés átlátszóságának módosítása**, amit kértél.  
* `StrokeOpacity` szabályozza a körvonalazott útvonalak átlátszóságát.  
* `BlendMode` lehetővé teszi egy egyéni keverési mód alkalmazását; az alapértelmezett a `Normal`, de helyettesítheted bármely PDF‑standard névvel, például `Multiply` vagy `Overlay`.

### Profi tipp
Ha több átlátszósági beállításra van szükséged, hozz létre további bejegyzéseket (`GS1`, `GS2`, …) és hivatkozz a megfelelő kulcsra a tartalmi áramlásban.

## 4. lépés: Grafikai állapot használata egy tartalmi áramlásban (opcionális)

A hatás azonnali megtekintéséhez rajzolhatsz egy félig átlátszó téglalapot, amely az új grafikai állapotot használja. A `ContentStream` osztály lehetővé teszi alacsony szintű PDF operátorok építését.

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

Ha csak meglévő objektumokat kell módosítanod, szerkesztheted az eredeti tartalmi áramlást az új hozzáadása helyett. Ez a megközelítés fejlettebb, és az alább található **Aspose PDF példa** szekcióban van bemutatva.

## 5. lépés: Módosított PDF mentése

Végül írd az frissített dokumentumot egy új fájlba:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

A `Save` metódus felülírja a ugyanazzal a névvel már létező fájlt, így ha szeretnéd helyettesíteni a forrást, használhatod az eredeti fájlnevet is.

### Várt kimenet

A program futtatása egy megerősítő sort ír ki:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

A `output.pdf` megnyitása az eredeti oldalt mutatja, plusz egy félig átlátszó kék téglalapot (ha hozzáadtad az opcionális tartalmi áramlást). A téglalap kitöltésének átlátszósága 50 %, ami bizonyítja, hogy a **kitöltés átlátszóságának módosítása** sikeres volt.

## Teljes forráskód – egy teljes **Aspose PDF példa**

Másold a következő kódot a `Program.cs` fájlodba, állítsd be a `pdfDir` útvonalat, és futtasd további módosítások nélkül.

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

Ennek a programnak a futtatása egy `output.pdf`-t hoz létre, amely ugyanazokat az oldalakat tartalmazza, mint az `input.pdf`, plusz a definiált átlátszóság változtatásokat.

## Gyakori kérdések és szélhelyzetek kezelése

### Miben különbözik a `PdfCanvas` használatától?

A `PdfCanvas` magas szintű rajzoló metódusokat kínál, de elrejti az alacsony szintű grafikai állapot szótárát. Az `ExtGState` közvetlen szerkesztése (ahogy itt látható) finomhangolt vezérlést ad a **PDF átlátszóság módosítása** felett bármilyen meglévő tartalomhoz, nem csak az újonnan rajzolt objektumokhoz.

### Mi van, ha a PDF már tartalmaz egy `ExtGState` bejegyzést `GS0` néven?

Egy új bejegyzés ugyanazzal a kulccsal felülírja az előző definíciót. Ha meg akarod őrizni az eredetit, válassz másik kulcsot (pl. `GS1`), és hivatkozz arra a kulcsra a tartalmi áramlásban.

### Módosíthatom-e csak az oldal egy részhalmazának objektumai átlátszóságát?

Igen. Helyezz be egy `q` (grafikai állapot mentése) parancsot a módosítani kívánt objektumok elé, alkalmazd a `GS0 gs`-t, rajzold meg az objektumokat, majd `Q` (grafikai állapot visszaállítása). Ez az átlátszóság változtatást csak a kiválasztott rajzolási parancsokra korlátozza.

### Elérhető a `GraphicsState` osztály minden Aspose.PDF verzióban?

A `GraphicsState` az Aspose.PDF for .NET része a 21.12-es verzió óta. Ha régebbi verziót használsz, frissíts a legújabb csomagra a fent bemutatott tulajdonságok eléréséhez.

## Következtetés

Most már tudod, hogyan **változtasd meg a kitöltés átlátszóságát** egy PDF-ben az Aspose.PDF segítségével, hogyan **alkalmazz keverési módot**, és hogyan **mentsd el biztonságosan a módosított PDF** fájlokat. A példa bemutatja a grafikai állapot szótár alacsony szintű manipulációját és egy opcionális tartalmi áramlás hozzáadását a hatás vizualizálásához.

Ezután fedezd fel a kapcsolódó témákat, mint a **körvonal átlátszóságának módosítása**, **kép vízjelek hozzáadása átlátszósággal**, vagy **tömeges PDF-feldolgozás**. Mindegyik a most elsajátított `GraphicsState` alapokra épül. Boldog kódolást!

## Mit érdemes következőként megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [PDF átlátszóság módosítása Aspose.PDF‑vel – Teljes C# útmutató](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Hogyan változtassuk meg a PDF átlátszóságát C#‑ban az Aspose.Pdf használatával](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Hogyan változtassuk meg a bélyegző pozíciókat PDF-ekben az Aspose.PDF .NET használatával | Űrlapok és megjegyzések](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}