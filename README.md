# <img src="img/logo.png" width="32" alt="logo"> DosalArt — Mosaicos con Cubos de Rubik

> Herramienta que transforma cualquier imagen en un mural construido con cubos de Rubik reales.

<!-- ┌──────────────────────────────────────────────────────┐ -->
<!-- │  INSTRUCCIONES: Reemplaza las imágenes placeholder   │ -->
<!-- │  Sube tus fotos a la carpeta img/ del repositorio    │ -->
<!-- │  y cambia los nombres de archivo donde veas TODO     │ -->
<!-- └──────────────────────────────────────────────────────┘ -->

<p align="center">
  <img src="img/banner.png" alt="DosalArt Banner" width="100%">
</p>

<!-- TODO: sube una foto panorámica del mural terminado o un montaje
     con la imagen original + el resultado dithered + el mural real.
     Guárdala como img/banner.png -->

---

## Concepto

Cada cubo de Rubik tiene 6 colores. Si sustituimos el verde por el negro, tenemos una paleta de 6 tonos con la que se puede representar cualquier imagen mediante dithering. Cada cara visible del cubo (3×3 pegatinas) se convierte en un "bloque" del mosaico, y combinando cientos de cubos se construye un mural a escala real.

**DosalArt** automatiza todo el proceso: recibe una imagen, aplica un algoritmo de dithering Bayer para convertirla a la paleta del cubo de Rubik, y genera un PDF con la guía de montaje bloque a bloque.

<p align="center">
  <img src="img/proceso.png" alt="Proceso de transformación" width="85%">
</p>

<!-- TODO: sube una imagen tipo "pipeline" mostrando:
     Imagen original → Dithered → Mural real
     Guárdala como img/proceso.png -->

---

## Resultados

<p align="center">
  <img src="img/resultado_1.png" alt="Resultado 1" width="45%">
  &nbsp;&nbsp;
  <img src="img/resultado_2.png" alt="Resultado 2" width="45%">
</p>

<!-- TODO: sube fotos de murales terminados o comparativas
     antes/después como img/resultado_1.png e img/resultado_2.png
     Puedes añadir más duplicando las líneas de arriba -->

---

## Cómo funciona

### 1. Dithering Bayer

La imagen se reduce al tamaño correspondiente al número de cubos disponibles y se aplica un dithering con matriz Bayer 8×8. Cada píxel se asigna al color más cercano de la paleta del cubo de Rubik, generando la ilusión de más tonos mediante patrones de puntos.

### 2. Paleta de colores

| Color | Código | RGB |
|:-----:|:------:|:---:|
| ⬜ | W | `(237, 237, 237)` |
| 🟦 | B | `(9, 35, 166)` |
| 🟥 | R | `(186, 0, 0)` |
| ⬛ | Bl | `(0, 0, 0)` |
| 🟨 | Y | `(236, 207, 14)` |
| 🟧 | O | `(236, 103, 14)` |

### 3. Guía de montaje (PDF)

La aplicación genera un PDF completo que incluye:

- **Portada** con la imagen final y resumen de materiales (cubos totales, distribución por color)
- **Una página por bloque** con los colores ampliados, letras identificativas dentro de cada celda, coordenadas de fila/columna, y una miniatura del mural con el bloque actual resaltado
- **Leyenda de colores** en cada página para referencia rápida

<p align="center">
  <img src="img/pdf_ejemplo.png" alt="Ejemplo de página del PDF" width="60%">
</p>

<!-- TODO: sube una captura de una página del PDF generado
     como img/pdf_ejemplo.png -->

---

## La aplicación

<p align="center">
  <img src="img/app_screenshot.png" alt="Captura de la aplicación" width="70%">
</p>

<!-- TODO: sube una captura de pantalla de la aplicación
     de escritorio como img/app_screenshot.png -->

**Características principales:**

- Interfaz gráfica de escritorio con vista previa en tiempo real
- Parámetros ajustables: número de cubos, intensidad del dithering, paleta de colores
- Overlay de rejilla para visualizar la división de cubos
- Contador de cubos necesarios por color
- Exportación a PDF con guía de montaje completa
- Versión web (PWA) instalable en móvil

---

## Especificaciones técnicas

| Parámetro | Valor por defecto |
|:---|:---|
| Cubos totales | ~1000 (ajustable) |
| Algoritmo | Bayer Dithering 8×8 |
| Colores de paleta | 6 |
| Píxeles por cubo | 3×3 = 9 |
| Formato de salida | PDF (A4) |

---

## Tecnologías utilizadas

`Python` · `Pillow` · `ReportLab` · `CustomTkinter` · `JavaScript` · `jsPDF` · `PWA`

---

## Autor

**DosalArt** — Proyecto personal

<!-- TODO: puedes añadir tu nombre, enlace a redes sociales, etc.
     Ejemplo:
     Creado por [Tu Nombre](https://github.com/tu-usuario)
-->

---

<p align="center">
  <sub>Hecho con 🧊 y muchos cubos de Rubik</sub>
</p>
