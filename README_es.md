# PNGIconEditor

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | **Español**

Un editor de iconos para AmigaOS 3, AmigaOS 4 y MorphOS.

En Workbench un icono tiene dos imágenes: una se muestra normalmente y la otra mientras el icono está seleccionado. PNGIconEditor dibuja las dos, una al lado de la otra, y las guarda en un solo archivo: como **icono PNG doble** con colores de 24 bits y transparencia, como **GlowIcon** o como **SmartIcon**.

![La ventana principal](screenshots/amigaos3_es.png)

## Funciones

- Lienzo de 1 a 256 píxeles, con dibujos preparados para empezar
- Lápiz, pincel suave, aerosol, relleno, línea, curva, formas, degradados, texto, espejo
- Color y canal alfa dibujados juntos o por separado, bordes suaves con valores exactos
- Selección con marco, lazo o varita mágica; se puede escalar y girar libremente
- La imagen activa con un solo clic: Brillo, Brillo oscuro, Oscurecer, Aclarar y más
- Hasta 12 capas por imagen, guardadas en un archivo de trabajo junto al icono: una insignia, una sombra o un texto se pueden mover después
- Todos los pasos como imágenes pequeñas para volver a cualquiera de ellos
- Muestra cómo se ve el icono en cada formato en el Workbench antes de guardarlo
- Se puede reducir a un icono en el Workbench
- La vista previa muestra la imagen en el formato en que se guardará; los SmartIcons tienen intervalos de opacidad ajustables y, si se desea, degradados más suaves
- 28 piezas preparadas, sombra, contorno, cambios de color
- Abre iconos PNG y PNG dobles, iconos de AmigaOS 4, SmartIcons, GlowIcons, NewIcons y otros más antiguos
- Importa cualquier formato de imagen que tenga un datatype
- Ventana de archivos propia que muestra los iconos con sus imágenes
- Pone imágenes nuevas en un icono que ya existe y conserva sus tipos de herramienta (Tool Types)
- Puerto ARexx
- Español, inglés, alemán y turco; se pueden añadir otros idiomas con un catálogo

## Capturas de pantalla

| AmigaOS 4 | MorphOS |
|---|---|
| ![AmigaOS 4](screenshots/amigaos4.png) | ![MorphOS](screenshots/morphos.png) |

| La ventana de archivos | Piezas preparadas |
|---|---|
| ![La ventana de archivos](docs/Images/es_files.png) | ![Piezas preparadas](docs/Images/es_parts.png) |

| Capas | En el Workbench |
|---|---|
| ![Capas](docs/Images/es_layers.png) | ![En el Workbench](docs/Images/es_desk.png) |

## Descarga

| Sistema | Paquete | Necesita |
|---|---|---|
| AmigaOS 3 | [PNGIconEditor.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor)) | 68020, AmigaOS 3.0, una pantalla de 15 bits de color o más |
| AmigaOS 4 | [PNGIconEditor_OS4.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_OS4.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_OS4)) | AmigaOS 4.1 |
| MorphOS | [PNGIconEditor_MorphOS.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_MorphOS.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_MorphOS)) | MorphOS 3 |

Todas las versiones están en la página [Releases](https://github.com/Sdursun/PNGIconEditor/releases).

Para mostrar iconos PNG, Workbench en AmigaOS 3 necesita una `icon.library` que los admita, por ejemplo la de Peter Keunecke.

**El programa en español:** a partir de la versión 1.8 aparece en español por sí solo si el idioma del sistema es el español. En las preferencias del programa, el idioma debe estar en **Sistema** (**System**). Las correcciones de la traducción son bienvenidas; los textos están en `Catalogs/spanish.ct`. Desde la versión 1.9 los paquetes incluyen también el [manual en español](docs/manual_es.md).

## Paquete de iconos

**PNGIconPack** contiene 114 iconos para Workbench, dibujados para este programa: cajones, discos, programas, preferencias y archivos, cada uno como icono PNG doble y como GlowIcon. Incluye además 40 iconos para probar cómo muestra la transparencia una `icon.library`. Los iconos se han hecho con ayuda de IA y se pueden usar y modificar libremente. Más información en su [readme](aminet/PNGIconPack.readme) (en inglés).

Descarga: [PNGIconPack.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/iconpack-1.0/PNGIconPack.lha)

![PNGIconPack](screenshots/iconpack.png)

### OS32 Dreams

**OS32 Dreams** contiene 48 imágenes nuevas en 3D para los iconos de AmigaOS 3.2, cada una con su versión normal y seleccionada, como iconos PNG dobles de 96 x 96 y 64 x 64 píxeles. La Shell es una concha con una perla, la RAM una ciudad de chips y la papelera tiene un agujero negro dentro. Todas las imágenes son nuevas, se han hecho con ayuda de IA y se pueden usar y modificar libremente. Más información en su [readme](aminet/OS32Dreams.readme) (en inglés).

Descarga: [OS32Dreams.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/os32dreams-1.0/OS32Dreams.lha)

![OS32 Dreams](screenshots/os32dreams.png)

## Documentación

- Manual: [English](docs/manual_en.md), [Türkçe](docs/manual_tr.md), [Deutsch](docs/manual_de.md), **[Español](docs/manual_es.md)**
- Archivos readme de los paquetes (en inglés): [AmigaOS 3](aminet/PNGIconEditor.readme), [AmigaOS 4](aminet/PNGIconEditor_OS4.readme), [MorphOS](aminet/PNGIconEditor_MorphOS.readme), [PNGIconPack](aminet/PNGIconPack.readme), [OS32Dreams](aminet/OS32Dreams.readme)

Este repositorio contiene la documentación y las imágenes. No contiene el código fuente.

(c) 2026 Serkan Dursun. El programa se ofrece sin ninguna garantía. Las licencias de los componentes que utiliza están en el [manual](docs/manual_es.md#licencias).
