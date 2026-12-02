---
category: general
date: 2026-12-02
description: Aprende cómo crear un estado gráfico personalizado en un PDF con Aspose.Pdf.
  La guía cubre la edición de ExtGState, la configuración de transparencia y guardar
  el documento modificado.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create custom graphics state
- Aspose.Pdf ExtGState editing
- PDF transparency settings
- modify PDF resources dictionary
- PDF graphics state dictionary
language: es
lastmod: 2026-12-02
og_description: Crea un estado gráfico personalizado en un PDF con Aspose.Pdf. Este
  tutorial muestra cómo editar el diccionario ExtGState, establecer la transparencia
  y guardar el resultado.
og_image_alt: Diagram showing how to create custom graphics state inside a PDF resource
  tree
og_title: Crear estado gráfico personalizado en PDF – guía paso a paso de Aspose.Pdf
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
title: Cómo crear un estado gráfico personalizado en un PDF usando Aspose.Pdf
url: /es/net/programming-with-operators/how-to-create-custom-graphics-state-in-a-pdf-using-aspose-pd/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un estado gráfico personalizado en un PDF usando Aspose.Pdf

Si necesitas **crear un estado gráfico personalizado** en un PDF, este tutorial muestra el proceso completo con Aspose.Pdf para .NET. Verás cómo editar el diccionario de recursos de la página, definir parámetros de transparencia y modo de fusión, y escribir el archivo actualizado en disco.

Trabajar con el estado gráfico te permite controlar la opacidad del trazo, la opacidad del relleno y las operaciones de fusión por objeto. El ejemplo a continuación modifica la primera página de un PDF existente, agrega una nueva entrada ExtGState llamada `GS0` y guarda el resultado como `output.pdf`. No se requieren herramientas externas más allá de la biblioteca Aspose.Pdf.

También aprenderás a:

* Acceder al **diccionario ExtGState** de los recursos de una página.  
* Construir un **diccionario de estado gráfico PDF** con las claves `CA`, `ca` y `BM`.  
* Aplicar el estado personalizado más adelante en un flujo de contenido (paso opcional mostrado por completitud).

El tutorial asume que tienes un entorno básico de desarrollo .NET y una referencia al paquete NuGet Aspose.Pdf.

## Requisitos previos

* .NET 6.0 o posterior (el código también funciona con .NET Framework 4.6+).  
* Aspose.Pdf para .NET (instálalo mediante `dotnet add package Aspose.Pdf`).  
* Un archivo PDF de entrada ubicado en `YOUR_DIRECTORY/input.pdf`.

## Paso 1: Cargar el documento PDF

La primera operación abre el PDF fuente dentro de un bloque `using` para que el manejador de archivo se libere automáticamente.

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

**Por qué es importante:** Cargar el documento crea una representación en memoria que expone páginas, recursos y objetos COS de bajo nivel necesarios para editar el estado gráfico.

## Paso 2: Recuperar la primera página y su diccionario de recursos

Una página PDF almacena sus recursos (fuentes, imágenes, estados gráficos, etc.) en un diccionario adjunto al objeto de página.

```csharp
    // Step 2: Get the first page and its resource dictionary
    var firstPage = pdfDocument.Pages[1];
    var resourcesEditor = new DictionaryEditor(firstPage.Resources);
```

**Explicación:** `DictionaryEditor` proporciona acceso conveniente basado en índices al diccionario COS subyacente. La propiedad `Resources` contiene entradas como `Font`, `XObject` y `ExtGState`.

## Paso 3: Acceder (o crear) la entrada ExtGState

La clave `ExtGState` puede ya existir. Si no, Aspose.Pdf crea un diccionario vacío para ti.

```csharp
    // Step 3: Access the ExtGState dictionary from the page resources
    var extGStateDict = resourcesEditor["ExtGState"].ToCosPdfDictionary();
```

**Por qué se requiere este paso:** El **diccionario ExtGState** es donde viven los objetos de estado gráfico personalizados. Cada entrada se referencia posteriormente por nombre (p. ej., `GS0`) dentro de los flujos de contenido.

## Paso 4: Construir un nuevo diccionario de estado gráfico

Un diccionario de estado gráfico contiene parámetros que afectan el renderizado. En este ejemplo establecemos:

* `CA` – opacidad del trazo (1 = totalmente opaco).  
* `ca` – opacidad del relleno (0.5 = 50 % transparente).  
* `BM` – modo de fusión (`Normal`).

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

**Detalle:** Las claves siguen la especificación PDF (§8.4.5). `CA` y `ca` controlan la constante alfa para operaciones de trazo y no trazo, respectivamente. `BM` selecciona el modo de fusión usado al dibujar.

## Paso 5: Insertar el estado gráfico personalizado bajo un nombre único

Puedes elegir cualquier nombre que no colisione con entradas existentes. Aquí usamos `GS0`.

```csharp
    // Step 5: Add the new graphics state under a custom name (e.g., "GS0")
    extGStateDict.Add("GS0", customGraphicsState);
```

**Resultado:** El diccionario de recursos de la página ahora contiene una entrada `/GS0` que puede referenciarse con el operador `gs` dentro de cualquier flujo de contenido.

## Paso opcional 6: Aplicar el estado gráfico personalizado a una operación de dibujo

Si deseas ver el efecto de inmediato, agrega un rectángulo simple que use el nuevo estado.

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

**Explicación:** `SetExtGraphicsState` inserta el operador `gs` con el nombre `GS0`. El rectángulo subsiguiente se rellena con un 50 % de opacidad debido al valor `ca` que definimos.

## Paso 7: Guardar el PDF modificado

Finalmente, escribe el documento actualizado en un nuevo archivo.

```csharp
    // Step 7: Save the modified PDF
    pdfDocument.Save("YOUR_DIRECTORY/output.pdf");
}
```

Al abrir `output.pdf` en un visor de PDF, cualquier contenido dibujado con `GS0` aparecerá con la transparencia y modo de fusión especificados.

### Resultado esperado

* El archivo `output.pdf` contiene las páginas originales más, si ejecutaste el paso opcional, un rectángulo rojo renderizado al 50 % de opacidad.  
* El diccionario de recursos de la página ahora incluye una entrada similar a:

```pdf
/ExtGState << /GS0 << /CA 1 /ca 0.5 /BM /Normal >> >>
```

Esto confirma que el **estado gráfico personalizado** se añadió correctamente.

## Preguntas frecuentes y casos límite

| Pregunta | Respuesta |
|----------|-----------|
| **¿Qué pasa si la página no tiene una entrada ExtGState?** | `DictionaryEditor["ExtGState"]` crea automáticamente un diccionario vacío, por lo que puedes añadir entradas sin una verificación previa. |
| **¿Puedo reutilizar el mismo estado gráfico en varias páginas?** | Sí. Crea el diccionario una vez y agrega una referencia al `/ExtGState` de cada página, o añade la misma entrada a los recursos de cada página. |
| **¿Necesito cerrar el documento manualmente?** | La instrucción `using` dispone del objeto `Document`, lo que vacía todos los cambios y libera los manejadores de archivo. |
| **¿Qué modos de fusión están soportados?** | PDF 1.4+ define `Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color` y `Luminosity`. Usa cualquiera de estos nombres como valor para la clave `BM`. |
| **¿En qué se diferencia esto de usar la API de alto nivel?** | La API de alto nivel (p. ej., `PdfPage.AddImage`) abstrae el estado gráfico. Editar el diccionario COS te brinda control granular sobre los parámetros de renderizado que la API de alto nivel no expone. |

## Resumen

Ahora sabes cómo **crear un estado gráfico personalizado** en un PDF con Aspose.Pdf, editar el diccionario ExtGState, definir parámetros de opacidad y modo de fusión, y guardar los cambios. Esta técnica permite efectos de renderizado avanzados como superposiciones transparentes, operaciones de fusión personalizadas y control gráfico por objeto.

## Próximos pasos

* Explora otras claves de estado gráfico como `LW` (grosor de línea) o `LC` (cap de línea) para personalizar los trazos aún más. *(palabra clave secundaria: Aspose.Pdf ExtGState editing)*  
* Combina varios estados personalizados para crear una biblioteca de perfiles de renderizado reutilizables. *(palabra clave secundaria: PDF graphics state dictionary)*  
* Usa el operador `SetExtGraphicsState` en combinación con la renderización de texto para lograr efectos de marca de agua con opacidad controlada. *(palabra clave secundaria: PDF transparency settings)*  
* Revisa la documentación de Aspose.Pdf sobre **manipulación de bajo nivel COS** para obtener una visión más profunda de los internals del PDF. *(palabra clave secundaria: modify PDF resources dictionary)*

Siéntete libre de adaptar el código para documentos de varias páginas, diferentes valores de opacidad o modos de fusión alternativos. La experimentación revelará todo el potencial de los estados gráficos personalizados en tus flujos de trabajo PDF.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to add graphics state pdf and control transparency with Aspose.PDF](/pdf/english/net/images-graphics/how-to-add-graphics-state-pdf-and-control-transparency-with/)
- [Add graphics state pdf with Aspose.Pdf – step‑by‑step guide](/pdf/english/net/images-graphics/add-graphics-state-pdf-with-aspose-pdf-step-by-step-guide/)
- [How to create empty graphics state in a PDF with C#](/pdf/english/net/programming-with-operators/how-to-create-empty-graphics-state-in-a-pdf-with-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}