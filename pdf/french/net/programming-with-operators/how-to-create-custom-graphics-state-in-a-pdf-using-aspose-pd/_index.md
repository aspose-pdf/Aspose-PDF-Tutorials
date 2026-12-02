---
category: general
date: 2026-12-02
description: Apprenez à créer un état graphique personnalisé dans un PDF avec Aspose.Pdf.
  Le guide couvre la modification d’ExtGState, les paramètres de transparence et l’enregistrement
  du document modifié.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: fr
lastmod: 2026-12-02
og_description: Créer un état graphique personnalisé dans un PDF avec Aspose.Pdf.
  Ce tutoriel montre comment modifier le dictionnaire ExtGState, définir la transparence
  et enregistrer le résultat.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Créer un état graphique personnalisé dans le PDF – guide Aspose.Pdf étape
  par étape
schemas:
- author: Aspose
  dateModified: '2026-12-02'
  description: Learn how to create custom graphics state in a PDF with Aspose.Pdf.
    The guide covers ExtGState editing, transparency settings, and saving the modified
    document.
  headline: How to create custom graphics state in a PDF using Aspose.Pdf
  type: TechArticle
tags:
- Aspose.Pdf
- PDF manipulation
- C#
- Graphics state
title: Comment créer un état graphique personnalisé dans un PDF avec Aspose.Pdf
url: /fr/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un état graphique personnalisé dans un PDF avec Aspose.Pdf

Si vous devez **créer un état graphique personnalisé** dans un PDF, ce tutoriel montre le processus complet avec Aspose.Pdf pour .NET. Vous verrez comment modifier le dictionnaire des ressources d’une page, définir les paramètres de transparence et de mode de fusion, puis enregistrer le fichier mis à jour sur le disque.

Travailler avec les états graphiques vous permet de contrôler l’opacité du trait, l’opacité du remplissage et les opérations de fusion objet par objet. L’exemple ci‑dessous modifie la première page d’un PDF existant, ajoute une nouvelle entrée ExtGState nommée `GS0`, et enregistre le résultat sous `output.pdf`. Aucun outil externe n’est requis au‑delà de la bibliothèque Aspose.Pdf.

Vous apprendrez également à :

* Accéder au **dictionnaire ExtGState** des ressources d’une page.
* Construire un **dictionnaire d’état graphique PDF** avec les clés `CA`, `ca` et `BM`.
* Appliquer l’état personnalisé plus tard dans un flux de contenu (étape optionnelle présentée à titre d’exemple).

Le tutoriel suppose que vous disposez d’un environnement de développement .NET de base et d’une référence au package NuGet Aspose.Pdf.

## Prérequis

* .NET 6.0 ou supérieur (le code fonctionne également avec .NET Framework 4.6+).
* Aspose.Pdf pour .NET (installer via `dotnet add package Aspose.Pdf`).
* Un fichier PDF d’entrée situé à `YOUR_DIRECTORY/input.pdf`.

## Étape 1 : Charger le document PDF

La première opération ouvre le PDF source à l’intérieur d’un bloc `using` afin que le handle du fichier soit libéré automatiquement.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Pdf;
using Aspose.Pdf.Text;
using Aspose.Pdf.Operators;
using Aspose.Pdf.COS;

using (var pdfDocument = new Document("YOUR_DIRECTORY/input.pdf"))
{
    // The document is now loaded and ready for manipulation.
```

**Pourquoi c’est important :** Le chargement du document crée une représentation en mémoire qui expose les pages, les ressources et les objets COS de bas niveau nécessaires à la modification de l’état graphique.

## Étape 2 : Récupérer la première page et son dictionnaire de ressources

Une page PDF stocke ses ressources (polices, images, états graphiques, etc.) dans un dictionnaire attaché à l’objet page.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Explication :** `DictionaryEditor` fournit un accès pratique basé sur l’index au dictionnaire COS sous‑jacent. La propriété `Resources` contient des entrées telles que `Font`, `XObject` et `ExtGState`.

## Étape 3 : Accéder (ou créer) l’entrée ExtGState

La clé `ExtGState` peut déjà exister. Si ce n’est pas le cas, Aspose.Pdf crée un dictionnaire vide pour vous.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Pourquoi cette étape est requise :** Le **dictionnaire ExtGState** est l’endroit où résident les objets d’état graphique personnalisés. Chaque entrée est ensuite référencée par son nom (par ex. `GS0`) dans les flux de contenu.

## Étape 4 : Construire un nouveau dictionnaire d’état graphique

Un dictionnaire d’état graphique contient des paramètres qui influencent le rendu. Dans cet exemple nous définissons :

* `CA` – opacité du trait (1 = totalement opaque).
* `ca` – opacité du remplissage (0,5 = 50 % transparent).
* `BM` – mode de fusion (`Normal`).

```csharp
    // Step 4: Create a new graphics state dictionary with desired parameters
    var customGraphicsState = CosPdfDictionary.CreateEmptyDictionary(pdfDocument);
    var graphicsStateEntries = new[]
    {
        new KeyValuePair<string, ICosPdfPrimitive>("CA", new CosPdfNumber(1)),
        new KeyValuePair<string, ICosPdfPrimitive>("ca", new CosPdfNumber(0.5)),
        new KeyValuePair<string, ICosPdfPrimitive>("BM", new CosPdfName("Normal"))
    };

    foreach (var entry in graphicsStateEntries)
        customGraphicsState.Add(entry);
```

**Aperçu :** Les clés suivent la spécification PDF (§8.4.5). `CA` et `ca` contrôlent la constante alpha pour les opérations de tracé et de remplissage respectivement. `BM` sélectionne le mode de fusion utilisé lors du dessin.

## Étape 5 : Insérer l’état graphique personnalisé sous un nom unique

Vous pouvez choisir n’importe quel nom qui ne rentre pas en conflit avec les entrées existantes. Ici nous utilisons `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Résultat :** Le dictionnaire de ressources de la page contient maintenant une entrée `/GS0` qui peut être référencée avec l’opérateur `gs` dans n’importe quel flux de contenu.

## Étape optionnelle 6 : Appliquer l’état graphique personnalisé à une opération de dessin

Si vous voulez voir l’effet immédiatement, ajoutez un simple rectangle qui utilise le nouvel état.

```csharp
    // Optional: draw a semi‑transparent rectangle using the custom graphics state
    var pageContent = new Operator[] {
        new SetExtGraphicsState("GS0"),          // Activate GS0
        new SetFillColor(new ColorDeviceRGB(1,0,0)), // Red fill
        new Rectangle(100, 500, 200, 100),       // x, y, width, height
        new Fill()
    };
    firstPage.Contents.AddRange(pageContent);
```

**Explication :** `SetExtGraphicsState` insère l’opérateur `gs` avec le nom `GS0`. Le rectangle suivant est rempli avec 50 % d’opacité grâce à la valeur `ca` que nous avons définie.

## Étape 7 : Enregistrer le PDF modifié

Enfin, écrivez le document mis à jour dans un nouveau fichier.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Lorsque vous ouvrirez `output.pdf` dans un visualiseur PDF, tout contenu dessiné avec `GS0` apparaîtra avec la transparence et le mode de fusion spécifiés.

### Résultat attendu

* Le fichier `output.pdf` contient les pages originales plus, si vous avez exécuté l’étape optionnelle, un rectangle rouge rendu à 50 % d’opacité.
* Le dictionnaire de ressources de la page inclut maintenant une entrée similaire à :

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Cela confirme que l’**état graphique personnalisé** a bien été ajouté.

## Questions fréquentes et cas particuliers

| Question | Réponse |
|----------|--------|
| **Que faire si la page n’a aucune entrée ExtGState ?** | `DictionaryEditor["ExtGState"]` crée automatiquement un dictionnaire vide, vous pouvez donc ajouter des entrées en toute sécurité sans vérification préalable. |
| **Puis‑je réutiliser le même état graphique sur plusieurs pages ?** | Oui. Créez le dictionnaire une fois et ajoutez une référence à chaque dictionnaire `/ExtGState` de page, ou ajoutez la même entrée aux ressources de chaque page. |
| **Dois‑je fermer le document manuellement ?** | L’instruction `using` libère l’objet `Document`, ce qui applique toutes les modifications et libère les handles de fichier. |
| **Quels modes de fusion sont pris en charge ?** | PDF 1.4+ définit `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` et `Luminosity`. Utilisez l’un de ces noms comme valeur pour la clé `BM`. |
| **En quoi cela diffère‑t‑il de l’utilisation de l’API de haut niveau ?** | L’API de haut niveau (par ex. `PdfPage.AddImage`) masque les états graphiques. Modifier le dictionnaire COS vous donne un contrôle granulaire sur les paramètres de rendu que l’API de haut niveau n’expose pas. |

## Récapitulatif

Vous savez maintenant comment **créer un état graphique personnalisé** dans un PDF avec Aspose.Pdf, modifier le dictionnaire ExtGState, définir les paramètres d’opacité et de mode de fusion, puis persister les changements. Cette technique permet des effets de rendu avancés tels que des superpositions transparentes, des opérations de fusion personnalisées et un contrôle graphique objet par objet.

## Prochaines étapes

* Explorez d’autres clés d’état graphique comme `LW` (épaisseur de ligne) ou `LC` (extrémité de ligne) pour personnaliser davantage les traits. *(mot‑clé secondaire : Aspose.Pdf ExtGState editing)*
* Combinez plusieurs états personnalisés afin de créer une bibliothèque de profils de rendu réutilisables. *(mot‑clé secondaire : PDF graphics state dictionary)*
* Utilisez l’opérateur `SetExtGraphicsState` en combinaison avec le rendu de texte pour obtenir des filigranes avec une opacité contrôlée. *(mot‑clé secondaire : PDF transparency settings)*
* Consultez la documentation Aspose.Pdf sur la **manipulation bas‑niveau COS** pour approfondir votre compréhension des internes PDF. *(mot‑clé secondaire : modify PDF resources dictionary)*

N’hésitez pas à adapter le code pour des documents multi‑pages, différentes valeurs d’opacité ou d’autres modes de fusion. L’expérimentation révélera tout le potentiel des états graphiques personnalisés dans vos flux de travail PDF.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}