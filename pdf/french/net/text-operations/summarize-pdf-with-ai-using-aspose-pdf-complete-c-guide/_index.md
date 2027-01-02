---
category: document-processing
date: 2027-01-01
description: Résumer un PDF avec l'IA en C#. Ce guide étape par étape montre comment
  extraire un résumé d'un PDF et l'enregistrer en tant que nouveau fichier PDF.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- summarize pdf with ai
- extract summary from pdf
- aspose pdf ai
- openai c# integration
- pdf document summarization
language: fr
lastmod: 2027-01-01
og_description: Résumez un PDF avec l'IA en C#. Apprenez comment extraire un résumé
  d'un PDF en utilisant Aspose.PDF AI et OpenAI, puis enregistrez le résultat dans
  un nouveau PDF.
og_image_alt: C# code editor displaying a program that summarizes a PDF with AI
og_title: Résumer un PDF avec l'IA – guide complet C#
schemas:
- author: Aspose
  dateModified: '2027-01-01'
  description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  headline: Summarize PDF with AI using Aspose.PDF – complete C# guide
  type: TechArticle
- description: Summarize PDF with AI in C#. This step‑by‑step guide shows how to extract
    a summary from a PDF and save it as a new PDF file.
  name: Summarize PDF with AI using Aspose.PDF – complete C# guide
  steps:
  - name: Create a new .NET console project
    text: 'Open a terminal and run:'
  - name: Add the complete source code
    text: Replace the content of `Program.cs` with the following code. It follows
      the exact workflow needed to **extract summary from PDF** and optionally write
      the summary back to a PDF file.
  - name: Run the program
    text: '1. Create a folder named `Data` inside the project directory (the code
      will also create it automatically). 2. Copy the PDF you want to summarize into
      `Data/input.pdf`. 3. Execute the application:'
  type: HowTo
tags:
- Aspose.PDF
- C#
- OpenAI
- AI
title: Résumer un PDF avec l'IA en utilisant Aspose.PDF – guide complet C#
url: /fr/net/text-operations/summarize-pdf-with-ai-using-aspose-pdf-complete-c-guide/
---

# Résumer un PDF avec l'IA en utilisant Aspose.PDF – guide complet C#  

Si vous avez besoin de **résumer un PDF avec l'IA**, ce tutoriel vous fournit une solution prête à l'emploi. En utilisant Aspose.PDF AI avec OpenAI, vous pouvez **extraire le résumé d'un PDF** en quelques lignes de code C#.

Vous verrez comment configurer le client OpenAI, générer un résumé en texte brut, créer une version PDF de ce résumé et écrire le résultat sur le disque — sans copier‑coller manuel.

## Prérequis

* .NET 6.0 ou version ultérieure installé (l'exemple cible .NET 6)  
* Une licence Aspose.PDF AI (un essai gratuit suffit pour le développement)  
* Une clé API OpenAI (obtenez‑en une depuis le portail OpenAI)  
* Visual Studio 2022 ou tout IDE supportant .NET 6  

## Résumer un PDF avec l'IA – mise en œuvre étape par étape

### Étape 1 : Créer un nouveau projet console .NET

Ouvrez un terminal et exécutez :

```bash
dotnet new console -n PdfSummarizer
cd PdfSummarizer
```

Ajoutez les packages NuGet requis :

```bash
dotnet add package Aspose.Pdf.AI
dotnet add package OpenAI
```

Ces packages vous donnent accès à l'espace de noms `Aspose.Pdf.AI` et au client officiel OpenAI .NET.

### Étape 2 : Ajouter le code source complet

Remplacez le contenu de `Program.cs` par le code suivant. Il suit le flux de travail exact nécessaire pour **extraire le résumé d'un PDF** et, éventuellement, écrire le résumé dans un fichier PDF.

```csharp
using Aspose.Pdf;
using Aspose.Pdf.AI;
using OpenAI;
using OpenAI.Authentication;
using System;
using System.IO;
using System.Threading.Tasks;

namespace PdfSummarizer
{
    class Program
    {
        // Replace this with your actual OpenAI key.
        private const string ApiKey = "YOUR_OPENAI_API_KEY";

        static async Task Main(string[] args)
        {
            try
            {
                await SummarizeDocumentAsync();
                Console.WriteLine("\nSummarization completed successfully.");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error: {ex.Message}");
            }
        }

        /// <summary>
        /// Demonstrates how to summarize a PDF with AI and optionally save the summary as a PDF.
        /// </summary>
        private static async Task SummarizeDocumentAsync()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Prepare input and output folders
            // -----------------------------------------------------------------
            string dataDir = Path.Combine(Directory.GetCurrentDirectory(), "Data");
            Directory.CreateDirectory(dataDir); // Ensure the folder exists.

            // The PDF you want to summarize.
            string inputPdfPath = Path.Combine(dataDir, "input.pdf");

            if (!File.Exists(inputPdfPath))
                throw new FileNotFoundException($"Input file not found: {inputPdfPath}");

            // -----------------------------------------------------------------
            // 2️⃣ Initialise the OpenAI client (real API call)
            // -----------------------------------------------------------------
            using var openAiClient = new OpenAIClient(new OpenAIAuthentication(ApiKey));

            // -----------------------------------------------------------------
            // 3️⃣ Configure the summary copilot options
            // -----------------------------------------------------------------
            var options = OpenAISummaryCopilotOptions.Create()
                .WithTemperature(0.5)          // 0 = deterministic, 1 = very creative
                .WithDocument(inputPdfPath);   // Pass the PDF file path

            // -----------------------------------------------------------------
            // 4️⃣ Create the summary copilot instance
            // -----------------------------------------------------------------
            ISummaryCopilot summaryCopilot = AICopilotFactory.CreateSummaryCopilot(openAiClient, options);

            // -----------------------------------------------------------------
            // 5️⃣ Retrieve the plain‑text summary
            // -----------------------------------------------------------------
            string summaryText = await summaryCopilot.GetSummaryAsync();
            Console.WriteLine("=== Text Summary ===");
            Console.WriteLine(summaryText);

            // -----------------------------------------------------------------
            // 6️⃣ (Optional) Get the summary as a PDF document
            // -----------------------------------------------------------------
            Document summaryPdf = await summaryCopilot.GetSummaryDocumentAsync();

            // -----------------------------------------------------------------
            // 7️⃣ Save the PDF summary
            // -----------------------------------------------------------------
            string outputPdfPath = Path.Combine(dataDir, "Summary_out.pdf");
            await summaryCopilot.SaveSummaryAsync(outputPdfPath);
            Console.WriteLine($"\nPDF summary saved to: {outputPdfPath}");
        }
    }
}
```

#### Pourquoi chaque partie est importante

* **OpenAI client** – `new OpenAIClient(new OpenAIAuthentication(ApiKey))` crée un client entièrement authentifié. L’envelopper dans un bloc `using` libère les ressources HTTP sous‑jacentes.  
* **Temperature** – `0.5` offre un équilibre entre précision factuelle et une touche de créativité, ce qui fonctionne bien pour le résumé de documents.  
* **`WithDocument`** – Accepte un chemin de fichier, un `Stream` ou du texte brut. Fournir le chemin est la façon la plus simple d’**extraire le résumé d'un PDF**.  
* **`GetSummaryAsync` vs `GetSummaryDocumentAsync`** – Le premier renvoie du texte brut, le second renvoie un `Aspose.Pdf.Document` prêt à être enregistré. Utilisez celui qui convient à votre flux de travail.  
* **`SaveSummaryAsync`** – Enregistre le résumé PDF sur le disque de façon asynchrone, gardant l’interface réactive dans les applications plus volumineuses.  

### Étape 3 : Exécuter le programme

1. Créez un dossier nommé `Data` à l'intérieur du répertoire du projet (le code le créera également automatiquement).  
2. Copiez le PDF que vous souhaitez résumer dans `Data/input.pdf`.  
3. Exécutez l'application :

```bash
dotnet run
```

Vous devriez voir le résumé en texte brut affiché dans la console et un nouveau fichier `Summary_out.pdf` dans le même dossier.

#### Sortie console attendue

```
=== Text Summary ===
[AI‑generated summary of the PDF content...]

PDF summary saved to: C:\Path\To\PdfSummarizer\Data\Summary_out.pdf
```

L'ouverture de `Summary_out.pdf` affiche le même résumé formaté en document PDF.

## Variations courantes et cas limites

| Situation | Comment adapter le code |
|-----------|--------------------------|
| **PDF volumineux (>10 MB)** | Ouvrez un `FileStream` (`FileMode.Open, FileAccess.Read, FileShare.Read`) et passez le flux à `WithDocument(stream)` pour éviter de charger le fichier complet en mémoire. |
| **Invite personnalisée** | Ajoutez `.WithPrompt("Summarize the executive highlights only:")` aux options pour orienter l'IA vers un style spécifique. |
| **Modèle différent** | Ajoutez `.WithModel("gpt-4o-mini")` si vous avez besoin d'un modèle moins cher ou plus rapide. |
| **Pas de sortie PDF requise** | Omettez `GetSummaryDocumentAsync` et `SaveSummaryAsync` ; le résultat en texte brut suffit souvent pour la journalisation ou un traitement ultérieur. |

## Astuces professionnelles

* **Réutiliser le client OpenAI** – Si vous devez résumer de nombreux PDF en une seule exécution, créez le client une fois à l'extérieur du  

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment initialiser le client API OpenAI en C# avec Aspose.Pdf.AI et résumer un PDF avec l'IA](/pdf/english/net/document-creation/how-to-initialize-openai-client-and-summarize-pdf-with-ai/)  
- [Comment extraire et enregistrer des pages PDF spécifiques avec Aspose.PDF pour .NET – Guide complet](/pdf/english/net/document-manipulation/extract-save-pdf-pages-aspose-net/)  
- [Extraire les valeurs des champs PDF avec Aspose.PDF pour .NET : guide étape par étape](/pdf/english/net/text-operations/extract-pdf-field-values-aspose-dotnet-guide/)