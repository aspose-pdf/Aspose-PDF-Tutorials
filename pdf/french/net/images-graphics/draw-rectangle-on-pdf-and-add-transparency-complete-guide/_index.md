---
category: general
date: 2026-12-20
description: Dessinez un rectangle sur un PDF et ajoutez de la transparence avec Aspose.Pdf
  pour .NET. Apprenez les étapes exactes, le code et les astuces pour rendre un rectangle
  jaune semi‑transparent.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: fr
lastmod: 2026-12-20
og_description: Dessinez un rectangle sur un PDF avec une opacité de 50 % en utilisant
  Aspose.Pdf pour .NET. Ce tutoriel montre le code exact et explique pourquoi chaque
  appel est important.
og_image_alt: Screenshot of a PDF page showing a yellow rectangle with 50% opacity
og_title: draw rectangle on pdf and add transparency – step‑by‑step guide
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
title: Dessiner un rectangle sur un PDF et ajouter de la transparence – guide complet
url: /fr/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# dessiner un rectangle sur pdf et ajouter de la transparence – guide complet

Si vous devez **dessiner un rectangle sur pdf** tout en **ajouter de la transparence à pdf**, ce guide fournit une solution prête à l’emploi. Vous apprendrez comment charger un PDF existant, créer un objet `ExtGState` qui définit l’opacité, et rendre un rectangle jaune avec 50 % de transparence de remplissage en utilisant Aspose.Pdf for .NET.

Le tutoriel couvre tout ce dont vous avez besoin : les packages NuGet requis, chaque ligne de code, pourquoi l’état graphique est important, et comment éviter les pièges courants tels que les entrées de ressources manquantes ou les valeurs d’opacité invalides. À la fin, vous disposerez d’un exemple autonome que vous pourrez intégrer dans n’importe quel projet C#.

## Prérequis

* .NET 6.0 SDK ou ultérieur (le code fonctionne également avec .NET Framework 4.7+).  
* Visual Studio 2022 ou tout IDE qui prend en charge C#.  
* Une licence Aspose.Pdf for .NET (l’évaluation gratuite fonctionne pour les tests).  
* Un fichier PDF nommé `input.pdf` placé dans un dossier que vous pouvez référencer depuis votre code.

Aucune bibliothèque tierce supplémentaire n’est requise.

## Dessiner un rectangle sur pdf – charger le document

La première étape consiste à ouvrir le PDF source. Utiliser une instruction `using` garantit que le document est correctement libéré, évitant les verrous de fichier.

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

*Pourquoi c’est important* : `Document` représente l’ensemble du fichier PDF en mémoire. L’ouvrir avec un bloc `using` libère le handle du fichier dès que nous terminons d’enregistrer les modifications.

## Ajouter de la transparence à pdf – créer une entrée ExtGState

Les graphiques PDF utilisent un dictionnaire **ExtGState** pour stocker les paramètres d’état graphique tels que l’opacité. Aspose.Pdf expose cela via la classe `ExtGState`, que vous ajoutez aux ressources de la page.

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

*Pourquoi c’est important* : la propriété `FillOpacity` contrôle le degré de transparence de l’intérieur d’une forme. La régler à 0,5 rend le remplissage du rectangle 50 % transparent, ce qui constitue le cœur de **ajouter de la transparence à pdf**.

### Astuce pratique

Si vous avez besoin de la même opacité sur plusieurs objets, réutilisez la même entrée `GS0` au lieu de créer un nouvel `ExtGState`. Cela réduit la taille du fichier et maintient le dictionnaire de ressources propre.

## Créer le graphique du rectangle

Nous pouvons maintenant dessiner la forme. Nous associons le rectangle à l’état graphique que nous venons de définir en réglant sa propriété `GraphicsState`.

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

*Pourquoi c’est important* : en définissant `GraphicsState = "GS0"` nous indiquons au moteur de rendu PDF d’utiliser les valeurs d’opacité définies précédemment. Le rectangle apparaît en jaune, mais le remplissage respecte la transparence de 50 %.

### Cas particulier

Si le rectangle apparaît complètement opaque, vérifiez que l’entrée `ExtGState` a bien été ajoutée à `page.Resources.ExtGState`. Certains PDF contiennent plusieurs dictionnaires de ressources (par ex., pour les XObjects) ; assurez‑vous de modifier le dictionnaire appartenant à la page cible.

## Enregistrer le PDF modifié

Enfin, écrivez le document mis à jour sur le disque.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Après avoir exécuté le programme, ouvrez `output.pdf`. Vous devriez voir un rectangle jaune dont l’intérieur est semi‑transparent, laissant apparaître tout contenu sous‑jacent.

## Exemple complet et exécutable

En rassemblant tous les éléments, voici un fichier unique que vous pouvez compiler et exécuter.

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

**Sortie attendue**

L’exécution du programme crée `output.pdf`. Ouvrez‑le avec n’importe quel visualiseur PDF et vous verrez un rectangle jaune dont l’intérieur est transparent à 50 %, révélant tout texte ou image en dessous.

## Conclusion

Vous savez maintenant comment **dessiner un rectangle sur pdf** et **ajouter de la transparence à pdf** en utilisant Aspose.Pdf for .NET. Les étapes clés sont :

1. Charger le document.  
2. Ajouter un `ExtGState` avec l’opacité souhaitée.  
3. Créer une forme `Rectangle`, assigner l’état graphique, et l’ajouter à la page.  
4. Enregistrer le document.

À partir de là, vous pouvez expérimenter avec différentes couleurs, niveaux d’opacité, ou d’autres formes (ellipses, polygones). Vous pouvez également explorer la combinaison de plusieurs états graphiques pour des effets de superposition complexes. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Dessiner un rectangle sur PDF en utilisant l’API Aspose.Pdf en C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Créer un document PDF en C# – Ajouter une page au PDF et dessiner un rectangle](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Dessiner des lignes diagonales dans un PDF en utilisant Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}