---
category: general
date: 2026-12-20
description: Σχεδιάστε ένα ορθογώνιο σε PDF και προσθέστε διαφάνεια χρησιμοποιώντας
  το Aspose.Pdf για .NET. Μάθετε τα ακριβή βήματα, τον κώδικα και τις συμβουλές για
  να αποδώσετε ένα ημιδιαφανές κίτρινο ορθογώνιο.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: el
lastmod: 2026-12-20
og_description: draw rectangle on pdf with 50 % opacity using Aspose.Pdf for .NET.
  This tutorial shows the exact code and explains why each call matters.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: Σχεδιάστε ορθογώνιο σε PDF και προσθέστε διαφάνεια – οδηγός βήμα‑προς‑βήμα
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
title: Σχεδίαση ορθογωνίου σε PDF και προσθήκη διαφάνειας – πλήρης οδηγός
url: /el/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Σχεδίαση ορθογωνίου σε PDF και προσθήκη διαφάνειας – πλήρης οδηγός

Αν χρειάζεστε **draw rectangle on pdf** ενώ **add transparency to pdf**, αυτός ο οδηγός παρέχει μια έτοιμη προς εκτέλεση λύση. Θα μάθετε πώς να φορτώσετε ένα υπάρχον PDF, να δημιουργήσετε ένα αντικείμενο `ExtGState` που ορίζει τη διαφάνεια, και να αποδώσετε ένα κίτρινο ορθογώνιο με 50 % διαφάνεια γεμίσματος χρησιμοποιώντας το Aspose.Pdf for .NET.

Το tutorial καλύπτει όλα όσα χρειάζεστε: τα απαιτούμενα πακέτα NuGet, κάθε γραμμή κώδικα, γιατί το graphics state είναι σημαντικό, και πώς να αποφύγετε κοινά προβλήματα όπως η έλλειψη καταχωρήσεων πόρων ή μη έγκυρες τιμές διαφάνειας. Στο τέλος θα έχετε ένα αυτόνομο παράδειγμα που μπορείτε να ενσωματώσετε σε οποιοδήποτε έργο C#.

## Προαπαιτούμενα

* .NET 6.0 SDK ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+).  
* Visual Studio 2022 ή οποιοδήποτε IDE που υποστηρίζει C#.  
* Άδεια Aspose.Pdf for .NET (η δωρεάν αξιολόγηση λειτουργεί για δοκιμές).  
* Αρχείο PDF με όνομα `input.pdf` τοποθετημένο σε φάκελο που μπορείτε να αναφέρετε από τον κώδικά σας.

Δεν απαιτούνται πρόσθετες βιβλιοθήκες τρίτων.

## Σχεδίαση ορθογωνίου σε PDF – φόρτωση του εγγράφου

Το πρώτο βήμα είναι να ανοίξετε το πηγαίο PDF. Η χρήση μιας δήλωσης `using` εγγυάται ότι το έγγραφο θα διαγραφεί σωστά, αποτρέποντας κλειδώματα αρχείων.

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

*Γιατί είναι σημαντικό*: `Document` αντιπροσωπεύει ολόκληρο το αρχείο PDF στη μνήμη. Το άνοιγμα του με ένα μπλοκ `using` εξασφαλίζει ότι ο χειριστής του αρχείου απελευθερώνεται μόλις ολοκληρώσουμε την αποθήκευση των αλλαγών.

## Προσθήκη διαφάνειας σε PDF – δημιουργία καταχώρησης ExtGState

Τα γραφικά PDF χρησιμοποιούν ένα λεξικό **ExtGState** για την αποθήκευση παραμέτρων graphics‑state όπως η διαφάνεια. Το Aspose.Pdf εκθέτει αυτό μέσω της κλάσης `ExtGState`, την οποία προσθέτετε στους πόρους της σελίδας.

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

*Γιατί είναι σημαντικό*: Η ιδιότητα `FillOpacity` ελέγχει πόσο διαφανές γίνεται το εσωτερικό ενός σχήματος. Ορίζοντάς την σε 0.5 κάνει το γέμισμα του ορθογωνίου 50 % διαφανές, που αποτελεί τον πυρήνα του **add transparency to pdf**.

### Πρακτική συμβουλή

Αν χρειάζεστε την ίδια διαφάνεια σε πολλαπλά αντικείμενα, χρησιμοποιήστε ξανά την ίδια καταχώρηση `GS0` αντί να δημιουργήσετε νέο `ExtGState`. Αυτό μειώνει το μέγεθος του αρχείου και διατηρεί το λεξικό πόρων τακτικό.

## Δημιουργία γραφικού ορθογωνίου

Τώρα μπορούμε να σχεδιάσουμε το σχήμα. Συνδέουμε το ορθογώνιο με το graphics state που μόλις ορίσαμε ορίζοντας την ιδιότητα `GraphicsState`.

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

*Γιατί είναι σημαντικό*: Ορίζοντας `GraphicsState = "GS0"` λέμε στον PDF renderer να χρησιμοποιήσει τις τιμές διαφάνειας που ορίστηκαν νωρίτερα. Το ορθογώνιο εμφανίζεται κίτρινο, αλλά το γέμισμα σέβεται τη διαφάνεια 50 %.

### Ακραία περίπτωση

Αν το ορθογώνιο εμφανίζεται πλήρως αδιαφανές, ελέγξτε ότι η καταχώρηση `ExtGState` προστέθηκε σωστά στο `page.Resources.ExtGState`. Ορισμένα PDF περιέχουν πολλαπλά λεξικά πόρων (π.χ., για XObjects); βεβαιωθείτε ότι επεξεργάζεστε το λεξικό που ανήκει στη σελίδα-στόχο.

## Αποθήκευση του τροποποιημένου PDF

Τέλος, γράψτε το ενημερωμένο έγγραφο πίσω στο δίσκο.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Μετά την εκτέλεση του προγράμματος, ανοίξτε το `output.pdf`. Θα πρέπει να δείτε ένα κίτρινο ορθογώνιο του οποίου το εσωτερικό είναι ημιδιαφανές, επιτρέποντας σε οποιοδήποτε υποκείμενο περιεχόμενο να φαίνεται.

## Πλήρες, εκτελέσιμο παράδειγμα

Συνδυάζοντας όλα, εδώ είναι ένα μοναδικό αρχείο που μπορείτε να μεταγλωττίσετε και να εκτελέσετε.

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

**Αναμενόμενο αποτέλεσμα**

Η εκτέλεση του προγράμματος δημιουργεί το `output.pdf`. Ανοίξτε το σε οποιονδήποτε προβολέα PDF και θα δείτε ένα κίτρινο ορθογώνιο του οποίου το εσωτερικό είναι 50 % διαφανές, αποκαλύπτοντας οποιοδήποτε κείμενο ή εικόνες από κάτω.

## Συμπέρασμα

Τώρα ξέρετε πώς να **draw rectangle on pdf** και **add transparency to pdf** χρησιμοποιώντας το Aspose.Pdf for .NET. Τα βασικά βήματα είναι:

1. Φορτώστε το έγγραφο.  
2. Προσθέστε ένα `ExtGState` με την επιθυμητή διαφάνεια.  
3. Δημιουργήστε ένα σχήμα `Rectangle`, εκχωρήστε το graphics state, και προσθέστε το στη σελίδα.  
4. Αποθηκεύστε το έγγραφο.

Από εδώ μπορείτε να πειραματιστείτε με διαφορετικά χρώματα, επίπεδα διαφάνειας ή άλλα σχήματα (έλλειπτες, πολύγωνα). Μπορείτε επίσης να εξερευνήσετε τον συνδυασμό πολλαπλών graphics states για σύνθετα εφέ στρώσεων. Καλή προγραμματιστική!

## Τι Θα Πρέπει Να Μάθετε Στη Σειρά;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Draw rectangle on PDF using Aspose.Pdf API in C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Create PDF Document in C# – Add Page to PDF & Draw Rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Draw Diagonal Lines in PDF Using Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}