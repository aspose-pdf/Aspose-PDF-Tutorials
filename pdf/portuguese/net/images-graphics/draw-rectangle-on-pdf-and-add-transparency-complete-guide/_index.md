---
category: general
date: 2026-12-20
description: Desenhar retângulo em PDF e adicionar transparência usando Aspose.Pdf
  para .NET. Aprenda os passos exatos, o código e as dicas para renderizar um retângulo
  amarelo semitransparente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: pt
lastmod: 2026-12-20
og_description: Desenhar retângulo em PDF com 50 % de opacidade usando Aspose.Pdf
  para .NET. Este tutorial mostra o código exato e explica por que cada chamada é
  importante.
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
title: draw rectangle on pdf and add transparency – complete guide
url: /pt/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# desenhar retângulo em pdf e adicionar transparência – guia completo

Se você precisa **desenhar retângulo em pdf** enquanto **adiciona transparência ao pdf**, este guia fornece uma solução pronta‑para‑executar. Você aprenderá como carregar um PDF existente, criar um objeto `ExtGState` que define a opacidade e renderizar um retângulo amarelo com 50 % de transparência de preenchimento usando Aspose.Pdf for .NET.

O tutorial cobre tudo o que você precisa: pacotes NuGet necessários, cada linha de código, por que o estado gráfico importa e como evitar armadilhas comuns, como entradas de recurso ausentes ou valores de opacidade inválidos. Ao final, você terá um exemplo autocontido que pode inserir em qualquer projeto C#.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 SDK ou posterior (o código também funciona com .NET Framework 4.7+).  
* Visual Studio 2022 ou qualquer IDE que suporte C#.  
* Uma licença Aspose.Pdf for .NET (a avaliação gratuita funciona para testes).  
* Um arquivo PDF chamado `input.pdf` colocado em uma pasta que você pode referenciar a partir do seu código.

Nenhuma biblioteca de terceiros adicional é necessária.

## Desenhar retângulo em pdf – carregar o documento

A primeira etapa é abrir o PDF de origem. Usar uma instrução `using` garante que o documento seja descartado corretamente, evitando bloqueios de arquivo.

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

*Por que isso importa*: `Document` representa todo o arquivo PDF na memória. Abrí‑lo com um bloco `using` assegura que o identificador de arquivo seja liberado assim que terminarmos de salvar as alterações.

## Adicionar transparência ao pdf – criar uma entrada ExtGState

Os gráficos PDF utilizam um dicionário **ExtGState** para armazenar parâmetros de estado gráfico, como opacidade. Aspose.Pdf expõe isso através da classe `ExtGState`, que você adiciona aos recursos da página.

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

*Por que isso importa*: A propriedade `FillOpacity` controla quão transparente o interior de uma forma se torna. Definir‑a para 0.5 faz o preenchimento do retângulo 50 % transparente, que é o núcleo de **adicionar transparência ao pdf**.

### Dica prática

Se você precisar da mesma opacidade em vários objetos, reutilize a mesma entrada `GS0` em vez de criar um novo `ExtGState`. Isso reduz o tamanho do arquivo e mantém o dicionário de recursos organizado.

## Criar o gráfico do retângulo

Agora podemos desenhar a forma. Associamos o retângulo ao estado gráfico que acabamos de definir, configurando sua propriedade `GraphicsState`.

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

*Por que isso importa*: Ao definir `GraphicsState = "GS0"` informamos ao renderizador PDF para usar os valores de opacidade definidos anteriormente. O retângulo aparece amarelo, mas o preenchimento respeita a transparência de 50 %.

### Caso de borda

Se o retângulo aparecer totalmente opaco, verifique se a entrada `ExtGState` foi adicionada corretamente a `page.Resources.ExtGState`. Alguns PDFs contêm múltiplos dicionários de recursos (por exemplo, para XObjects); certifique‑se de editar o dicionário pertencente à página alvo.

## Salvar o PDF modificado

Finalmente, grave o documento atualizado de volta ao disco.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Depois de executar o programa, abra `output.pdf`. Você deverá ver um retângulo amarelo cujo interior é semitransparente, permitindo que o conteúdo subjacente seja exibido.

## Exemplo completo e executável

Juntando tudo, aqui está um único arquivo que você pode compilar e executar.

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

**Saída esperada**

Executar o programa cria `output.pdf`. Abra‑o em qualquer visualizador de PDF e você verá um retângulo amarelo cujo interior tem 50 % de transparência, revelando qualquer texto ou imagem abaixo.

## Conclusão

Agora você sabe como **desenhar retângulo em pdf** e **adicionar transparência ao pdf** usando Aspose.Pdf for .NET. As etapas principais são:

1. Carregar o documento.  
2. Adicionar um `ExtGState` com a opacidade desejada.  
3. Criar uma forma `Rectangle`, atribuir o estado gráfico e adicioná‑la à página.  
4. Salvar o documento.

A partir daqui, você pode experimentar diferentes cores, níveis de opacidade ou outras formas (elipses, polígonos). Também pode explorar a combinação de múltiplos estados gráficos para efeitos de camadas complexas. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Desenhar retângulo em PDF usando a API Aspose.Pdf em C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Criar documento PDF em C# – adicionar página ao PDF e desenhar retângulo](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Desenhar linhas diagonais em PDF usando Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}