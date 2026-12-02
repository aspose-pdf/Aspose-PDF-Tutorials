---
category: general
date: 2026-12-02
description: Δημιουργήστε πελάτη OpenAI σε C# και συνοψίστε PDF με AI χρησιμοποιώντας
  το Aspose.Pdf.AI. Μάθετε να δημιουργείτε σύνοψη PDF και να μετατρέπετε PDF σε σύνοψη
  σε λίγα λεπτά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create OpenAI client
- summarize PDF with AI
- how to summarize PDF
- generate PDF summary
- convert PDF to summary
language: el
lastmod: 2026-12-02
og_description: Δημιουργήστε πελάτη OpenAI σε C# και συνοψίστε PDF με AI. Αυτό το
  σεμινάριο δείχνει πώς να δημιουργήσετε σύνοψη PDF και να μετατρέψετε PDF σε σύνοψη
  χρησιμοποιώντας το Aspose.Pdf.AI.
og_image_alt: Illustration of an OpenAI client creating a PDF summary
og_title: Δημιουργήστε πελάτη OpenAI και συνοψίστε PDF με AI – πλήρης οδηγός C#
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Create OpenAI client in C# and summarize PDF with AI using Aspose.Pdf.AI.
    Learn to generate PDF summary and convert PDF to summary in minutes.
  headline: How to create OpenAI client and summarize PDF with AI
  type: TechArticle
tags:
- OpenAI
- PDF
- C#
- Aspose.Pdf.AI
title: Πώς να δημιουργήσετε πελάτη OpenAI και να συνοψίσετε PDF με AI
url: /el/net/programming-with-text/how-to-create-openai-client-and-summarize-pdf-with-ai/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε πελάτη OpenAI και να συνοψίσετε PDF με AI

Αν χρειάζεστε **να δημιουργήσετε πελάτη OpenAI** σε ένα έργο .NET, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε και στη συνέχεια να χρησιμοποιήσετε τον πελάτη για **να συνοψίσετε PDF με AI**. Θα έχετε ένα σύντομο έγγραφο σύνοψης και μια έκδοση απλού κειμένου που μπορείτε να ενσωματώσετε οπουδήποτε.

Ο οδηγός καλύπτει κάθε απαιτούμενο βήμα, από την εγκατάσταση του πακέτου Aspose.Pdf.AI μέχρι την αποθήκευση του παραγόμενου PDF σύνοψης. Δεν απαιτούνται εξωτερικές αναφορές· τα παραδείγματα κώδικα είναι πλήρη και έτοιμα για εκτέλεση.

## Απαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 ή νεότερη έκδοση εγκατεστημένη  
* Άδεια Aspose.Pdf.AI (ή δωρεάν δοκιμή)  
* Κλειδί API OpenAI με πρόσβαση στο endpoint chat/completion  
* Visual Studio 2022 (ή οποιοδήποτε IDE που υποστηρίζει C#)  

Αυτά είναι τα μόνα εξαρτήματα για τη λύση που παρουσιάζεται παρακάτω.

## Βήμα 1: Εγκατάσταση του πακέτου NuGet Aspose.Pdf.AI

Ανοίξτε ένα τερματικό στο φάκελο της λύσης σας και εκτελέστε:

```bash
dotnet add package Aspose.Pdf.AI
```

Το πακέτο περιλαμβάνει το `OpenAIClient`, τις εργοστασιακές κλάσεις copilot και τις κλάσεις διαχείρισης PDF που θα χρησιμοποιήσετε αργότερα.

## Βήμα 2: Δημιουργία πελάτη OpenAI

Η πρώτη ενεργή γραμμή κώδικα δημιουργεί τον πελάτη που επικοινωνεί με την υπηρεσία OpenAI. Αντικαταστήστε το `YOUR_API_KEY` με το κλειδί που λάβατε από το portal του OpenAI.

```csharp
using var openAiClient = Aspose.Pdf.AI.OpenAIClient
    .CreateWithApiKey("YOUR_API_KEY")
    .Build();
```

*Γιατί είναι σημαντικό*: Το αντικείμενο `OpenAIClient` διατηρεί τη σύνδεση HTTP, τις κεφαλίδες πιστοποίησης και τη λογική επαναπροσπάθειας. Η δημιουργία του μία φορά και η επαναχρησιμοποίησή του σε πολλαπλές κλήσεις μειώνει το λανθάνοντα χρόνο και αποφεύγει περιττές ανταλλαγές token.

## Βήμα 3: Διαμόρφωση επιλογών summary copilot

Πρέπει να πείτε στο copilot ποιο PDF να διαβάσει και πόσο ντετερμινιστικό θέλετε το αποτέλεσμα. Η θερμοκρασία ελέγχει την τυχαιότητα· μια τιμή `0.5` ισορροπεί τη δημιουργικότητα και την αναπαραγωγιμότητα.

```csharp
var summaryOptions = Aspose.Pdf.AI.OpenAISummaryCopilotOptions
    .Create()
    .WithTemperature(0.5)
    .WithDocument("YOUR_DIRECTORY/SampleDocument.pdf");
```

*Γιατί είναι σημαντικό*: Η μέθοδος `WithDocument` ανεβάζει το πηγαίο PDF στη μηχανή AI, επιτρέποντας στο μοντέλο να εξάγει το περιεχόμενο. Η ρύθμιση της θερμοκρασίας επηρεάζει τη διατύπωση της παραγόμενης σύνοψης.

## Βήμα 4: Κατασκευή του summary copilot

Το αντικείμενο copilot συντονίζει την αλληλεπίδραση μεταξύ του πελάτη OpenAI και της μηχανής σύνοψης.

```csharp
Aspose.Pdf.AI.ISummaryCopilot summaryCopilot =
    Aspose.Pdf.AI.AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);
```

*Γιατί είναι σημαντικό*: Το πρότυπο εργοστασίου (factory pattern) ενσωματώνει πολύπλοκα βήματα αρχικοποίησης, διασφαλίζοντας ότι το copilot είναι σωστά συνδεδεμένο τόσο με τον πελάτη όσο και με την πηγή PDF.

## Βήμα 5: Δημιουργία σύνοψης σε απλό κείμενο (πώς να συνοψίσετε PDF)

Η ασύγχρονη κλήση επιστρέφει μια συμβολοσειρά που περιέχει το συμπυκνωμένο περιεχόμενο του πηγαίου PDF.

```csharp
string summaryText = await summaryCopilot.GetSummaryAsync();
Console.WriteLine("Summary:");
Console.WriteLine(summaryText);
```

**Αναμενόμενη έξοδος** – μια παράγραφος (ή περισσότερες) που αποτυπώνει τις κύριες ιδέες του `SampleDocument.pdf`. Το μήκος εξαρτάται από το αρχικό έγγραφο και τη ρύθμιση θερμοκρασίας.

## Βήμα 6: Λήψη PDF που περιέχει τη σύνοψη (δημιουργία PDF σύνοψης)

Αν προτιμάτε οπτική αναπαράσταση, ζητήστε μια έκδοση PDF της σύνοψης. Η μέθοδος επιστρέφει ένα αντικείμενο `Aspose.Pdf.Document`.

```csharp
Aspose.Pdf.Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();
```

Μπορείτε να εξετάσετε το `summaryDoc` στη μνήμη, να προσθέσετε επιπλέον σελίδες ή να το συγχωνεύσετε με άλλα PDF πριν το αποθηκεύσετε.

## Βήμα 7: Αποθήκευση του PDF σύνοψης στο δίσκο (μετατροπή PDF σε σύνοψη)

Τέλος, γράψτε το PDF σύνοψης σε μια τοποθεσία της επιλογής σας.

```csharp
await summaryCopilot.SaveSummaryAsync("YOUR_DIRECTORY/Summary_out.pdf");
Console.WriteLine("Summary PDF saved to YOUR_DIRECTORY/Summary_out.pdf");
```

Η μέθοδος `SaveSummaryAsync` διαχειρίζεται αυτόματα τη δημιουργία αρχείου, τη συμπίεση και την εισαγωγή μεταδεδομένων.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει μια αυτόνομη εφαρμογή κονσόλας που εκτελεί όλα τα βήματα που περιγράφηκαν παραπάνω. Αντιγράψτε τον κώδικα σε ένα νέο έργο .NET console και τρέξτε το αφού αντικαταστήσετε τις τιμές placeholder.

```csharp
using System;
using System.Threading.Tasks;
using Aspose.Pdf;
using Aspose.Pdf.AI;

class Program
{
    // Replace with your actual OpenAI API key
    private const string ApiKey = "YOUR_API_KEY";

    // Adjust paths to match your environment
    private const string SourcePdfPath = "YOUR_DIRECTORY/SampleDocument.pdf";
    private const string OutputPdfPath = "YOUR_DIRECTORY/Summary_out.pdf";

    static async Task Main()
    {
        // Step 1: Create OpenAI client
        using var openAiClient = OpenAIClient
            .CreateWithApiKey(ApiKey)
            .Build();

        // Step 2: Set up summary copilot options
        var summaryOptions = OpenAISummaryCopilotOptions
            .Create()
            .WithTemperature(0.5)
            .WithDocument(SourcePdfPath);

        // Step 3: Build the summary copilot
        ISummaryCopilot summaryCopilot =
            AICopilotFactory.CreateSummaryCopilot(openAiClient, summaryOptions);

        // Step 4: Generate plain‑text summary
        string summaryText = await summaryCopilot.GetSummaryAsync();
        Console.WriteLine("=== Text Summary ===");
        Console.WriteLine(summaryText);
        Console.WriteLine();

        // Step 5: Get PDF version of the summary
        Document summaryDoc = await summaryCopilot.GetSummaryDocumentAsync();

        // Step 6: Save the PDF summary to a file
        await summaryCopilot.SaveSummaryAsync(OutputPdfPath);
        Console.WriteLine($"=== PDF Summary saved to {OutputPdfPath} ===");
    }
}
```

### Τι κάνει ο κώδικας

| Βήμα | Δράση | Λόγος |
|------|--------|--------|
| 1 | Δημιουργεί ένα `OpenAIClient` με το κλειδί API σας | Παρέχει πιστοποιημένη πρόσβαση στις υπηρεσίες OpenAI |
| 2 | Ρυθμίζει τη θερμοκρασία και το πηγαίο PDF | Ελέγχει τη μεταβλητότητα της εξόδου και ενημερώνει τη μηχανή ποιο αρχείο να διαβάσει |
| 3 | Δημιουργεί το `ISummaryCopilot` μέσω του εργοστασίου | Εγγυάται τη σωστή σύνδεση του πελάτη και των επιλογών |
| 4 | Καλεί το `GetSummaryAsync` | Ανακτά μια σύντομη κειμενική σύνοψη |
| 5 | Καλεί το `GetSummaryDocumentAsync` | Παράγει ένα PDF που περιέχει την ίδια σύνοψη |
| 6 | Καλεί το `SaveSummaryAsync` | Αποθηκεύει το PDF στο δίσκο για περαιτέρω χρήση |

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

* **Διαφορετικές τιμές θερμοκρασίας** – Χαμηλότερες τιμές (`0.0 – 0.3`) παράγουν πιο ντετερμινιστικές συνόψεις· υψηλότερες τιμές (`0.7 – 1.0`) εισάγουν δημιουργική διατύπωση. Επιλέξτε ανάλογα με τον τόνο που χρειάζεστε.
* **Μεγάλα PDF** – Για έγγραφα μεγαλύτερα από 10 MB, σκεφτείτε να τα χωρίσετε σε ενότητες και να συνοψίσετε κάθε μέρος ξεχωριστά. Το API δέχεται ένα μόνο αρχείο ανά αίτηση, οπότε η κατακερματισμένη επεξεργασία αποφεύγει τα όρια μεγέθους.
* **Προσαρμοσμένο prompt** – Αν χρειάζεστε μια σύνοψη που ακολουθεί συγκεκριμένη δομή (π.χ. κουκίδες), χρησιμοποιήστε τη μέθοδο `WithPrompt(string)` στο `OpenAISummaryCopilotOptions` για να προσθέσετε οδηγίες.
* **Διαχείριση σφαλμάτων** – Τυλίξτε τις ασύγχρονες κλήσεις σε μπλοκ `try … catch` για να αντιμετωπίζετε χρονικά όρια δικτύου ή αποτυχίες πιστοποίησης με χάρη.

```csharp
try
{
    string summary = await summaryCopilot.GetSummaryAsync();
    // Process summary...
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Summarization failed: {ex.Message}");
}
```

## Επαγγελματικές συμβουλές

* **Επαναχρησιμοποίηση του πελάτη OpenAI** σε πολλαπλές συνόψεις μέσα στην ίδια εφαρμογή για μείωση του κόστους σύνδεσης.
* **Cache του παραγόμενου PDF** εάν προβλέπετε επαναλαμβανόμενα αιτήματα για το ίδιο πηγαίο έγγραφο· αυτό αποφεύγει περιττές κλήσεις API και εξοικονομεί credits.
* **Έλεγχος των μεταδεδομένων του παραγόμενου PDF** (`summaryDoc.Info`) για ενσωμάτωση αναφορών στο πηγαίο αρχείο, κάτι που βοηθά σε διαδικασίες ελέγχου.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **δημιουργήσετε πελάτη OpenAI**, να διαμορφώσετε τις επιλογές σύνοψης και να **δημιουργήσετε αρχεία PDF σύνοψης** χρησιμοποιώντας το Aspose.Pdf.AI. Το πλήρες παράδειγμα δείχνει τόσο μια σύνοψη σε απλό κείμενο όσο και μια έκδοση PDF, καλύπτοντας ολόκληρη τη ροή εργασίας από το πηγαίο έγγραφο μέχρι το αποθηκευμένο αποτέλεσμα.

Από εδώ μπορείτε να εξερευνήσετε πρόσθετες δυνατότητες όπως προσαρμοσμένα prompts, συγκέντρωση πολλαπλών εγγράφων ή ενσωμάτωση με web API που επιστρέφει συνόψεις κατ' απαίτηση. Πειραματιστείτε με τις ρυθμίσεις θερμοκρασίας και το prompt engineering για να βελτιστοποιήσετε το στυλ του παραγόμενου περιεχομένου.

Καλή προγραμματιστική εμπειρία!

## Τι πρέπει να μάθετε στη συνέχεια;

Οι παρακάτω οδηγίες καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην υλοποίηση των δικών σας έργων.

- [Πώς να αρχικοποιήσετε τον πελάτη OpenAI API σε C# με Aspose.Pdf.AI και να συνοψίσετε PDF με AI](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)
- [Δημιουργία σύνοψης PDF με Aspose.Pdf.AI και OpenAI](/pdf/english/net/programming-with-text/generate-pdf-summary-with-aspose-pdf-ai-and-openai/)
- [Πώς να μετατρέψετε PDF σε σύνοψη με Aspose.Pdf.AI σε C#](/pdf/english/net/text-operations/how-to-convert-pdf-to-summary-with-aspose-pdf-ai-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}