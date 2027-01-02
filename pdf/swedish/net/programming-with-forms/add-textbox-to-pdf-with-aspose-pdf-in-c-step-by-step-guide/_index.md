---
category: document-processing
date: 2027-01-01
description: Lägg till textruta i PDF med Aspose.PDF för .NET. Lär dig hur du laddar
  en befintlig PDF, skapar ett PDF‑formulärfält och sparar det uppdaterade dokumentet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- add textbox to pdf
- create pdf form field
- load existing pdf
- save updated pdf
- how to add textbox
language: sv
lastmod: 2027-01-01
og_description: Lägg till textruta i PDF med Aspose.PDF för .NET. Denna guide visar
  hur du laddar en befintlig PDF, skapar ett formulärfält och sparar den uppdaterade
  filen.
og_image_alt: Screenshot of a textbox added to a PDF form using Aspose.PDF
og_title: Lägg till textruta i PDF med Aspose.PDF – komplett C#‑handledning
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
title: Lägg till textruta i PDF med Aspose.PDF i C# – steg‑för‑steg‑guide
url: /sv/net/programming-with-forms/add-textbox-to-pdf-with-aspose-pdf-in-c-step-by-step-guide/
---

# Lägg till textruta i PDF med Aspose.PDF i C#

Om du behöver **lägga till en textruta i PDF** programatiskt, guidar den här artikeln dig genom hela processen med Aspose.PDF för .NET. Du får lära dig hur du **läser in en befintlig PDF**, skapar ett **PDF‑formulärfält**, och **sparar den uppdaterade PDF‑filen** med bara några API‑anrop.

Du får se ett fullt körbart exempel, förstå varför varje anrop är viktigt, och få tips för att hantera flera widgetar, olika sidor och vanliga fallgropar. Ingen extern dokumentation behövs – allt du behöver finns här.

## Vad du kommer att lära dig

- Hur du **laddar befintliga PDF**‑filer på ett säkert sätt.  
- Hur du **skapar ett PDF‑formulärfält** (`TextBoxField`).  
- Hur du lägger till extra widget‑annotationer så att samma textruta visas på flera ställen.  
- Det korrekta sättet att **spara uppdaterade PDF**‑filer utan att förstöra dokumentet.  
- Praktiska tips för prestanda, säkerhet och styling.

**Förutsättningar**: Visual Studio 2022 (eller senare), .NET 6 eller nyare, och en Aspose.PDF för .NET‑licens (gratis provversion fungerar för lärande).

---

## Lägg till textruta i PDF – steg 1: läs in befintligt dokument

Den första operationen öppnar källfilen. Aspose.PDF läser in PDF‑filen i minnet så att du kan manipulera dess objekt.

```csharp
using System;
using Aspose.Pdf;
using Aspose.Pdf.Forms;
using Aspose.Pdf.Annotations;

 // Load an existing PDF (or create a new one if the file does not exist)
Document document = new Document(@"C:\PDFs\input.pdf");
```

**Varför detta är viktigt** – När filen läses in skapas ett `Document`‑objekt som innehåller sidor, resurser och en intern formulärsamling. Om filen saknas kastar Aspose.PDF ett `FileNotFoundException`, så kontrollera sökvägen.

### Visuell kontroll

Nedan är en skärmdump av PDF‑filen efter att den har lästs in men innan några ändringar har gjorts.

![Add textbox to PDF example](add-textbox-to-pdf.png "Add textbox to PDF example")

*Alt‑text: “Add textbox to PDF example” förstärker huvudnyckelordet för tillgänglighet och SEO.*

---

## Skapa PDF‑formulärfältet – steg 2: definiera textrutan

En textruta i en PDF representeras av `TextBoxField`. Du måste ange dess placering, storlek och ett unikt partiellt namn.

```csharp
// Create a TextBoxField with its primary widget (first appearance)
TextBoxField textBox = new TextBoxField(
    document.Pages[1],                     // 1‑based page index
    new Rectangle(100, 700, 300, 720))    // lower‑left (x,y) – upper‑right (x,y)
{
    PartialName = "myTextBox"
};
```

**Varför vi sätter dessa egenskaper**

* `document.Pages[1]` – placerar fältet på den första sidan.  
* `Rectangle` – definierar koordinaterna för nedre vänstra och övre högra hörnet; justera för att placera textrutan.  
* `PartialName` – identifieraren som används när formulärdata skickas; den måste vara unik inom dokumentet.

Om du behöver textrutan på en annan sida, ersätt `Pages[1]` med rätt index.

---

## Lägg till extra widget‑annotationer (valfritt) – steg 3

Ett enda formulärfält kan ha flera visuella representationer, kallade **widgetar**. Genom att lägga till widgetar kan samma textruta visas på flera ställen utan att duplicera data.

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

**När du bör använda widgetar**

* **Upprepande fält** – kontrakt där samma information visas på flera sidor.  
* **Olika visuella stilar** – du kan ändra kantfärg eller bakgrund per widget utan att påverka den underliggande datan.

Om du bara behöver en enda textruta kan du hoppa över detta steg.

---

## Spara den uppdaterade PDF‑filen – steg 4: skriv ändringarna till disk

Efter att fältet (och eventuella widgetar) har konfigurerats, lägg till fältet i dokumentets formulärsamling och skriv filen.

```csharp
// Register the textbox with the document’s AcroForm
document.Form.Add(textBox);

// Save the updated PDF
document.Save(@"C:\PDFs\output.pdf");
```

**Varför vi anropar `Form.Add` innan `Save`** – `Form`‑samlingen innehåller alla interaktiva element. När fältet läggs till registreras det i dokumentets AcroForm‑dictionary. Om du anropar `Save` utan att ha lagt till fältet skrivs PDF‑filen utan förändringar.

---

## Fullt, körbart exempel

Kopiera, klistra in och kör koden nedan för att se hela arbetsflödet i aktion.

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

**Förväntat resultat** – Efter att programmet har körts innehåller `output.pdf` tre identiska textrutor med namnet `myTextBox`. När du öppnar filen i Adobe Acrobat Reader ser du att text som skrivs in i någon av dem uppdaterar alla andra, vilket bekräftar att widgetarna delar samma underliggande värde.

---

## Vanliga frågor och kantfall

| Fråga | Svar |
|----------|--------|
| *Kan jag lägga till en textruta i en PDF som saknar befintligt formulär?* | Ja. När du lägger till det första fältet skapas automatiskt en AcroForm‑dictionary. |
| *Vad händer om PDF‑filen har flera sidor?* | Använd `document.Pages[n]` där `n` är målsidans nummer. Samma `TextBoxField` kan återanvändas på flera sidor genom att lägga till widgetar på varje sida. |
| *Hur sätter jag ett standardvärde?* | Tilldela `textBox.Value = "Default text";` innan du anropar `document.Form.Add`. |
| *Behöver jag en licens för att den här koden ska fungera?* | En provlicens fungerar för utveckling och testning. Produktion kräver en köpt licens för att ta bort utvärderingsvattenstämpeln. |
| *Hur är det med PDF/A‑kompatibilitet?* | Efter att fält har lagts till, anropa `document.Convert(new PdfAConversionOptions(PdfAStandard.PdfA1b));` innan du sparar. |

---

## Pro‑tips

- **Prestanda** – När du bearbetar många PDF‑filer, återanvänd en enda `

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna i den här guiden. Varje resurs innehåller kompletta kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementeringssätt i dina egna projekt.

- [Add Textbox Field Aspose Pdf Net](/pdf/spanish/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/german/net/forms-annotations/add-textbox-field-aspose-pdf-net/)
- [Add Textbox Field Aspose Pdf Net](/pdf/french/net/forms-annotations/add-textbox-field-aspose-pdf-net/)