---
category: document-processing
date: 2026-12-28
description: Μάθετε πώς να αλλάζετε την αδιαφάνεια γεμίσματος σε ένα PDF χρησιμοποιώντας
  το Aspose.PDF, να αποθηκεύετε τροποποιημένα αρχεία PDF και να εφαρμόζετε λειτουργία
  ανάμειξης για προσαρμοσμένη διαφάνεια.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: el
lastmod: 2026-12-28
og_description: Αλλάξτε τη διαφάνεια γεμίσματος σε ένα PDF, αποθηκεύστε το τροποποιημένο
  PDF και εφαρμόστε λειτουργία ανάμειξης χρησιμοποιώντας το Aspose.PDF. Ακολουθήστε
  αυτό το πλήρες παράδειγμα για να ελέγξετε τη διαφάνεια του PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Αλλαγή διαφάνειας γεμίσματος σε PDF με το Aspose.PDF – βήμα‑βήμα οδηγός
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
title: Πώς να αλλάξετε τη διαφάνεια του γεμίσματος σε ένα PDF με το Aspose.PDF
url: /el/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αλλάξετε τη διαφάνεια γεμίσματος σε ένα PDF με Aspose.PDF

Αν χρειάζεστε **αλλαγή διαφάνειας γεμίσματος** σε ένα υπάρχον PDF, αυτός ο οδηγός παρέχει μια πλήρη, εκτελέσιμη λύση. Θα μάθετε πώς να ρυθμίσετε τη διαφάνεια γεμίσματος, να εφαρμόσετε λειτουργία ανάμειξης και να **αποθηκεύσετε τροποποιημένα PDF** αρχεία χρησιμοποιώντας τη βιβλιοθήκη Aspose.PDF για .NET.

Η αλλαγή της διαφάνειας γεμίσματος είναι συχνή απαίτηση όταν θέλετε να δημιουργήσετε υδατογραφήματα, επικάλυψη γραφικών ή να προσθέσετε ήπια σκίαση. Τα παρακάτω βήματα καλύπτουν τα πάντα, από τη ρύθμιση του έργου μέχρι την επαλήθευση του τελικού PDF.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 SDK ή νεότερο εγκατεστημένο  
* Visual Studio 2022 (ή οποιοδήποτε IDE C#)  
* Άδεια Aspose.PDF για .NET ή δωρεάν κλειδί αξιολόγησης  
* Αρχείο PDF με όνομα `input.pdf` τοποθετημένο σε φάκελο που μπορείτε να αναφέρετε από τον κώδικα  

Αυτές οι απαιτήσεις είναι ελάχιστες· ο κώδικας λειτουργεί σε Windows, macOS και Linux επειδή το Aspose.PDF είναι ανεξάρτητο από την πλατφόρμα.

## Βήμα 1: Δημιουργήστε ένα νέο έργο κονσόλας C#

Ανοίξτε ένα τερματικό ή το Visual Studio command prompt και εκτελέστε:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

Η εντολή `dotnet add package` κατεβάζει την πιο πρόσφατη σταθερή έκδοση του Aspose.PDF, η οποία υποστηρίζει το λεξικό graphics‑state που απαιτείται για **αλλαγή διαφάνειας PDF**.

## Βήμα 2: Φορτώστε το έγγραφο PDF

Αντικαταστήστε το `YOUR_DIRECTORY/` με τη απόλυτη ή σχετική διαδρομή που περιέχει το `input.pdf`.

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

Η φόρτωση του εγγράφου μέσα σε ένα μπλοκ `using` εγγυάται ότι όλα τα handles αρχείων απελευθερώνονται αυτόματα μετά το τέλος της λειτουργίας.

## Βήμα 3: Δημιουργήστε ένα αντικείμενο graphics‑state με την επιθυμητή διαφάνεια

Το Aspose.PDF εκθέτει την κλάση `GraphicsState`, η οποία αντιστοιχεί άμεσα στο λεξικό PDF **ExtGState**. Μπορείτε να ορίσετε τη διαφάνεια γεμίσματος (`FillOpacity`), τη διαφάνεια περιγράμματος (`StrokeOpacity`) και τη λειτουργία ανάμειξης (`BlendMode`) σε αυτό το αντικείμενο.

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

* `FillOpacity` ελέγχει τη διαφάνεια των γεμισμένων διαδρομών – αυτή είναι η **αλλαγή διαφάνειας γεμίσματος** που ζητήσατε.  
* `StrokeOpacity` ελέγχει τη διαφάνεια των περιγραμμένων διαδρομών.  
* `BlendMode` σας επιτρέπει να εφαρμόσετε μια προσαρμοσμένη λειτουργία ανάμειξης· το `Normal` είναι η προεπιλογή, αλλά μπορείτε να το αντικαταστήσετε με οποιοδήποτε όνομα PDF‑standard όπως `Multiply` ή `Overlay`.

### Συμβουλή επαγγελματία
Αν χρειάζεστε πολλαπλές ρυθμίσεις διαφάνειας, δημιουργήστε επιπλέον καταχωρήσεις (`GS1`, `GS2`, …) και αναφέρετε το κατάλληλο κλειδί στο content stream.

## Βήμα 4: Χρησιμοποιήστε το graphics state σε ένα content stream (προαιρετικό)

Για να δείτε το αποτέλεσμα αμέσως, μπορείτε να σχεδιάσετε ένα ημιδιαφανές ορθογώνιο που χρησιμοποιεί το νέο graphics state. Η κλάση `ContentStream` σας επιτρέπει να δημιουργήσετε low‑level PDF operators.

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

Αν χρειάζεστε μόνο την τροποποίηση υφιστάμενων αντικειμένων, μπορείτε να επεξεργαστείτε το αρχικό content stream αντί να προσθέσετε νέο. Αυτή η προσέγγιση είναι πιο προχωρημένη και καλύπτεται στην ενότητα **Aspose PDF example** παρακάτω.

## Βήμα 5: Αποθηκεύστε το τροποποιημένο PDF

Τέλος, γράψτε το ενημερωμένο έγγραφο σε νέο αρχείο:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

Η μέθοδος `Save` αντικαθιστά οποιοδήποτε υπάρχον αρχείο με το ίδιο όνομα, οπότε μπορείτε επίσης να χρησιμοποιήσετε το αρχικό όνομα αρχείου αν θέλετε να αντικαταστήσετε την πηγή.

### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος εκτυπώνει μια γραμμή επιβεβαίωσης:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Ανοίγοντας το `output.pdf` βλέπετε τη αρχική σελίδα συν ένα ημιδιαφανές μπλε ορθογώνιο (αν προσθέσατε το προαιρετικό content stream). Η διαφάνεια γεμίσματος του ορθογωνίου είναι 50 %, αποδεικνύοντας ότι η **αλλαγή διαφάνειας γεμίσματος** ολοκληρώθηκε με επιτυχία.

## Πλήρης κώδικας – ένα πλήρες **παράδειγμα Aspose PDF**

Αντιγράψτε τον παρακάτω κώδικα στο αρχείο `Program.cs`, προσαρμόστε τη διαδρομή `pdfDir` και εκτελέστε το χωρίς περαιτέρω αλλαγές.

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

Η εκτέλεση αυτού του προγράμματος παράγει ένα `output.pdf` που περιέχει τις ίδιες σελίδες με το `input.pdf` συν τις αλλαγές διαφάνειας που ορίσατε.

## Συχνές ερωτήσεις και αντιμετώπιση ειδικών περιπτώσεων

### Πώς διαφέρει αυτό από τη χρήση του `PdfCanvas`;

Το `PdfCanvas` προσφέρει μεθόδους υψηλού επιπέδου για σχεδίαση, αλλά αφαιρεί το low‑level λεξικό graphics‑state. Η άμεση επεξεργασία του `ExtGState` (όπως φαίνεται) σας δίνει λεπτομερή έλεγχο πάνω στην **αλλαγή διαφάνειας PDF** για οποιοδήποτε υπάρχον περιεχόμενο, όχι μόνο για νεοσχεδιασμένα αντικείμενα.

### Τι γίνεται αν το PDF περιέχει ήδη μια καταχώρηση `ExtGState` με όνομα `GS0`;

Η ανάθεση νέας καταχώρησης με το ίδιο κλειδί αντικαθιστά τον προηγούμενο ορισμό. Αν θέλετε να διατηρήσετε το αρχικό, επιλέξτε διαφορετικό κλειδί (π.χ., `GS1`) και αναφέρετε αυτό το κλειδί στο content stream σας.

### Μπορώ να αλλάξω τη διαφάνεια μόνο για ένα υποσύνολο αντικειμένων στη σελίδα;

Ναι. Εισάγετε `q` (αποθήκευση graphics state) πριν από τα αντικείμενα που θέλετε να επηρεάσετε, εφαρμόστε `GS0 gs`, σχεδιάστε τα αντικείμενα, και στη συνέχεια `Q` (επαναφορά graphics state). Αυτό απομονώνει την αλλαγή διαφάνειας στις επιλεγμένες εντολές σχεδίασης.

### Είναι η κλάση `GraphicsState` διαθέσιμη σε όλες τις εκδόσεις του Aspose.PDF;

Η `GraphicsState` αποτελεί μέρος του Aspose.PDF για .NET από την έκδοση 21.12. Αν χρησιμοποιείτε παλαιότερη έκδοση, αναβαθμίστε στο τελευταίο πακέτο για να έχετε πρόσβαση στις παραπάνω ιδιότητες.

## Συμπέρασμα

Τώρα ξέρετε πώς να **αλλάξετε τη διαφάνεια γεμίσματος** σε ένα PDF με το Aspose.PDF, πώς να **εφαρμόσετε λειτουργία ανάμειξης** και πώς να **αποθηκεύσετε ασφαλώς τροποποιημένα PDF** αρχεία. Το παράδειγμα δείχνει τόσο τη low‑level διαχείριση του λεξικού graphics‑state όσο και μια προαιρετική προσθήκη content‑stream για την οπτικοποίηση του αποτελέσματος.

Στη συνέχεια, εξερευνήστε σχετικά θέματα όπως **αλλαγή διαφάνειας περιγράμματος**, **προσθήκη υδατογραφημάτων εικόνας με διαφάνεια**, ή **επεξεργασία πολλαπλών PDF σε batch**. Κάθε ένα από αυτά βασίζεται στα ίδια θεμέλια του `GraphicsState` που μόλις κατακτήσατε. Καλή προγραμματιστική!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Αλλαγή διαφάνειας PDF με Aspose.PDF – Πλήρης οδηγός C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Πώς να αλλάξετε τη διαφάνεια PDF σε C# χρησιμοποιώντας Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Πώς να αλλάξετε τις θέσεις σφραγίδων σε PDF χρησιμοποιώντας Aspose.PDF .NET | Φόρμες & Σχόλια](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}