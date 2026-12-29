---
category: document-processing
date: 2026-12-28
description: Aprende cómo cambiar la opacidad de relleno en un PDF usando Aspose.PDF,
  guardar archivos PDF modificados y aplicar modo de fusión para una transparencia
  personalizada.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- change fill opacity
- save modified pdf
- change pdf transparency
- apply blend mode
- aspose pdf example
language: es
lastmod: 2026-12-28
og_description: Cambie la opacidad de relleno en un PDF, guarde el PDF modificado
  y aplique el modo de fusión usando Aspose.PDF. Siga este ejemplo completo para controlar
  la transparencia del PDF.
og_image_alt: Code snippet showing how to change fill opacity in a PDF with Aspose.PDF
og_title: Cambiar la opacidad de relleno en un PDF con Aspose.PDF – guía paso a paso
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
title: Cómo cambiar la opacidad de relleno en un PDF con Aspose.PDF
url: /es/net/images-graphics/how-to-change-fill-opacity-in-a-pdf-with-aspose-pdf/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo cambiar la opacidad de relleno en un PDF con Aspose.PDF

Si necesita **cambiar la opacidad de relleno** en un PDF existente, esta guía le ofrece una solución completa y ejecutable. Aprenderá cómo ajustar la opacidad de relleno, aplicar un modo de fusión y **guardar archivos PDF modificados** usando la biblioteca Aspose.PDF para .NET.

Cambiar la opacidad de relleno es un requisito común cuando desea crear marcas de agua, superponer gráficos o añadir sombreados sutiles. Los pasos a continuación cubren todo, desde la configuración del proyecto hasta la verificación del PDF resultante.

## Requisitos previos

* .NET 6.0 SDK o posterior instalado  
* Visual Studio 2022 (o cualquier IDE de C#)  
* Una licencia de Aspose.PDF para .NET o una clave de evaluación gratuita  
* Un archivo PDF llamado `input.pdf` colocado en una carpeta a la que pueda referenciar desde el código  

Estos requisitos son mínimos; el código funciona en Windows, macOS y Linux porque Aspose.PDF es independiente de la plataforma.

## Paso 1: Crear un nuevo proyecto de consola C#

Abra una terminal o el símbolo del sistema de Visual Studio y ejecute:

```bash
dotnet new console -n PdfOpacityDemo
cd PdfOpacityDemo
dotnet add package Aspose.PDF
```

El comando `dotnet add package` descarga la última versión estable de Aspose.PDF, que admite el diccionario de estado gráfico necesario para **cambiar la transparencia del PDF**.

## Paso 2: Cargar el documento PDF

Reemplace `YOUR_DIRECTORY/` con la ruta absoluta o relativa que contiene `input.pdf`.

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

Cargar el documento dentro de un bloque `using` garantiza que todos los manejadores de archivo se liberen automáticamente después de que la operación finalice.

## Paso 3: Crear un objeto de estado gráfico con la opacidad deseada

Aspose.PDF expone la clase `GraphicsState`, que se asigna directamente al diccionario PDF **ExtGState**. Puede establecer la opacidad de relleno (`FillOpacity`), la opacidad del trazo (`StrokeOpacity`) y el modo de fusión (`BlendMode`) en este objeto.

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

- `FillOpacity` controla la opacidad de las rutas rellenadas – esto es el **cambio de opacidad de relleno** que solicitó.  
- `StrokeOpacity` controla la opacidad de las rutas con trazo.  
- `BlendMode` le permite aplicar un modo de fusión personalizado; `Normal` es el predeterminado, pero puede reemplazarlo con cualquier nombre estándar de PDF como `Multiply` o `Overlay`.

### Consejo profesional
Si necesita múltiples configuraciones de opacidad, cree entradas adicionales (`GS1`, `GS2`, …) y haga referencia a la clave apropiada en el flujo de contenido.

## Paso 4: Usar el estado gráfico en un flujo de contenido (opcional)

Para ver el efecto de inmediato, puede dibujar un rectángulo semitransparente que use el nuevo estado gráfico. La clase `ContentStream` le permite construir operadores PDF de bajo nivel.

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

Si solo necesita modificar objetos existentes, puede editar el flujo de contenido original en lugar de agregar uno nuevo. Ese enfoque es más avanzado y se cubre en la sección **Ejemplo de Aspose PDF** a continuación.

## Paso 5: Guardar el PDF modificado

Finalmente, escriba el documento actualizado en un archivo nuevo:

```csharp
// Save the updated PDF to a new file
pdfDocument.Save(pdfDir + "output.pdf");
Console.WriteLine("PDF saved with changed fill opacity at: " + pdfDir + "output.pdf");
```

El método `Save` sobrescribe cualquier archivo existente con el mismo nombre, por lo que también puede usar el nombre de archivo original si desea reemplazar la fuente.

### Salida esperada

Ejecutar el programa imprime una línea de confirmación:

```
PDF saved with changed fill opacity at: YOUR_DIRECTORY/output.pdf
```

Abrir `output.pdf` muestra la página original más un rectángulo azul semitransparente (si agregó el flujo de contenido opcional). La opacidad de relleno del rectángulo es del 50 %, demostrando que la operación **cambio de opacidad de relleno** se realizó con éxito.

## Código fuente completo – un **ejemplo completo de Aspose PDF**

Copie el siguiente código en su archivo `Program.cs`, ajuste la ruta `pdfDir` y ejecútelo sin más cambios.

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

Ejecutar este programa produce un `output.pdf` que contiene las mismas páginas que `input.pdf` más los cambios de transparencia que definió.

## Preguntas comunes y manejo de casos límite

### ¿En qué se diferencia esto de usar `PdfCanvas`?

`PdfCanvas` ofrece métodos de dibujo de alto nivel pero abstrae el diccionario de estado gráfico de bajo nivel. Editar `ExtGState` directamente (como se muestra) le brinda un control detallado sobre **cambiar la transparencia del pdf** para cualquier contenido existente, no solo para objetos recién dibujados.

### ¿Qué pasa si el PDF ya contiene una entrada `ExtGState` llamada `GS0`?

Asignar una nueva entrada con la misma clave sobrescribe la definición anterior. Si desea conservar la original, elija una clave diferente (p. ej., `GS1`) y haga referencia a esa clave en su flujo de contenido.

### ¿Puedo cambiar la opacidad solo para un subconjunto de objetos en la página?

Sí. Inserte `q` (guardar estado gráfico) antes de los objetos que desea afectar, aplique `GS0 gs`, dibuje los objetos y luego `Q` (restaurar estado gráfico). Esto aísla el cambio de opacidad a los comandos de dibujo seleccionados.

### ¿Está la clase `GraphicsState` disponible en todas las versiones de Aspose.PDF?

`GraphicsState` ha sido parte de Aspose.PDF para .NET desde la versión 21.12. Si está usando una versión anterior, actualice al paquete más reciente para acceder a las propiedades mostradas arriba.

## Conclusión

Ahora sabe cómo **cambiar la opacidad de relleno** en un PDF con Aspose.PDF, cómo **aplicar un modo de fusión** y cómo **guardar archivos PDF modificados** de forma segura. El ejemplo muestra tanto la manipulación de bajo nivel del diccionario de estado gráfico como la adición opcional de un flujo de contenido para visualizar el efecto.

A continuación, explore temas relacionados como **cambiar la opacidad del trazo**, **añadir marcas de agua de imagen con transparencia**, o **procesamiento por lotes de varios PDFs**. Cada uno de estos se basa en los mismos fundamentos de `GraphicsState` que acaba de dominar. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar características adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [Cambiar la opacidad del PDF con Aspose.PDF – Guía completa en C#](/pdf/english/net/programming-with-stamps-and-watermarks/change-pdf-opacity-with-aspose-pdf-complete-c-guide/)
- [Cómo cambiar la transparencia del PDF en C# usando Aspose.Pdf](/pdf/english/net/programming-with-operators/how-to-change-pdf-transparency-in-c-using-aspose-pdf/)
- [Cómo cambiar la posición de sellos en PDFs usando Aspose.PDF .NET | Formularios y anotaciones](/pdf/english/net/forms-annotations/change-stamp-positions-aspose-pdf-dotnet/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}