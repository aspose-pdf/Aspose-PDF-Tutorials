---
category: general
date: 2026-12-20
description: Dibuja un rectángulo en PDF y agrega transparencia usando Aspose.Pdf
  para .NET. Aprende los pasos exactos, el código y los consejos para renderizar un
  rectángulo amarillo semitransparente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- draw rectangle on pdf
- add transparency to pdf
language: es
lastmod: 2026-12-20
og_description: Dibujar un rectángulo en PDF con un 50 % de opacidad usando Aspose.Pdf
  para .NET. Este tutorial muestra el código exacto y explica por qué cada llamada
  es importante.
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
title: Dibujar rectángulo en PDF y agregar transparencia – guía completa
url: /es/net/images-graphics/draw-rectangle-on-pdf-and-add-transparency-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# dibujar rectángulo en pdf y agregar transparencia – guía completa

Si necesitas **draw rectangle on pdf** mientras **add transparency to pdf**, esta guía ofrece una solución lista‑para‑ejecutar. Aprenderás cómo cargar un PDF existente, crear un objeto `ExtGState` que define la opacidad y renderizar un rectángulo amarillo con un 50 % de transparencia de relleno usando Aspose.Pdf for .NET.

El tutorial cubre todo lo que necesitas: los paquetes NuGet requeridos, cada línea de código, por qué el estado gráfico es importante y cómo evitar problemas comunes como entradas de recursos faltantes o valores de opacidad no válidos. Al final tendrás un ejemplo autocontenido que puedes insertar en cualquier proyecto C#.

## Requisitos previos

* .NET 6.0 SDK o posterior (el código también funciona con .NET Framework 4.7+).  
* Visual Studio 2022 o cualquier IDE que soporte C#.  
* Una licencia de Aspose.Pdf for .NET (la evaluación gratuita funciona para pruebas).  
* Un archivo PDF llamado `input.pdf` ubicado en una carpeta que puedas referenciar desde tu código.

No se requieren bibliotecas de terceros adicionales.

## Dibujar rectángulo en pdf – cargar el documento

El primer paso es abrir el PDF de origen. Usar una instrucción `using` garantiza que el documento se libere correctamente, evitando bloqueos de archivo.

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

*Por qué es importante*: `Document` representa todo el archivo PDF en memoria. Abrirlo con un bloque `using` asegura que el manejador de archivo se libere tan pronto como terminemos de guardar los cambios.

## Agregar transparencia a pdf – crear una entrada ExtGState

Los gráficos PDF usan un diccionario **ExtGState** para almacenar parámetros del estado gráfico como la opacidad. Aspose.Pdf expone esto a través de la clase `ExtGState`, que se agrega a los recursos de la página.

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

*Por qué es importante*: La propiedad `FillOpacity` controla cuán transparente se vuelve el interior de una forma. Configurarla a 0.5 hace que el relleno del rectángulo sea 50 % transparente, que es el núcleo de **add transparency to pdf**.

### Consejo práctico

Si necesitas la misma opacidad en varios objetos, reutiliza la misma entrada `GS0` en lugar de crear un nuevo `ExtGState`. Esto reduce el tamaño del archivo y mantiene ordenado el diccionario de recursos.

## Crear el gráfico del rectángulo

Ahora podemos dibujar la forma. Asociamos el rectángulo con el estado gráfico que acabamos de definir estableciendo su propiedad `GraphicsState`.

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

*Por qué es importante*: Al establecer `GraphicsState = "GS0"` le indicamos al renderizador PDF que use los valores de opacidad definidos anteriormente. El rectángulo aparece amarillo, pero el relleno respeta la transparencia del 50 %.

### Caso límite

Si el rectángulo aparece completamente opaco, verifica que la entrada `ExtGState` se haya agregado correctamente a `page.Resources.ExtGState`. Algunos PDFs contienen varios diccionarios de recursos (p. ej., para XObjects); asegúrate de editar el diccionario que pertenece a la página objetivo.

## Guardar el PDF modificado

Finalmente, escribe el documento actualizado de nuevo en el disco.

```csharp
string outputPath = @"YOUR_DIRECTORY\output.pdf";

// Save the document with the new graphic and transparency
doc.Save(outputPath);
```

Después de ejecutar el programa, abre `output.pdf`. Deberías ver un rectángulo amarillo cuyo interior es semi‑transparente, permitiendo que cualquier contenido subyacente se muestre.

## Ejemplo completo y ejecutable

Juntando todo, aquí tienes un único archivo que puedes compilar y ejecutar.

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

**Salida esperada**

Ejecutar el programa crea `output.pdf`. Ábrelo en cualquier visor de PDF y verás un rectángulo amarillo cuyo interior es 50 % transparente, revelando cualquier texto o imagen debajo.

## Conclusión

Ahora sabes cómo **draw rectangle on pdf** y **add transparency to pdf** usando Aspose.Pdf for .NET. Los pasos clave son:

1. Cargar el documento.  
2. Agregar un `ExtGState` con la opacidad deseada.  
3. Crear una forma `Rectangle`, asignar el estado gráfico y agregarla a la página.  
4. Guardar el documento.

Desde aquí puedes experimentar con diferentes colores, niveles de opacidad u otras formas (elipses, polígonos). También podrías explorar combinar múltiples estados gráficos para efectos de capas complejas. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Dibujar rectángulo en PDF usando la API Aspose.Pdf en C#](/pdf/english/net/images-graphics/how-to-add-rectangle-to-pdf-in-c-with-aspose-pdf/)
- [Crear documento PDF en C# – agregar página al PDF y dibujar rectángulo](/pdf/english/net/document-creation/create-pdf-document-in-c-add-page-to-pdf-draw-rectangle/)
- [Dibujar líneas diagonales en PDF usando Aspose.PDF for .NET](/pdf/english/net/graphs/drawing-line/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}