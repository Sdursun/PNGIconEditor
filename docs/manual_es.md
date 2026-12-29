# PNGIconEditor 1.11

Editor de iconos PNG dobles, para AmigaOS 3. (c) 2026 Serkan Dursun

En Workbench un icono tiene dos imágenes: una se muestra normalmente y la otra mientras el icono está seleccionado. PNGIconEditor dibuja las dos, una al lado de la otra, y las guarda en un solo archivo, un **icono PNG doble** con colores de 24 bits y transparencia. En el programa las dos imágenes se llaman **Normal** y **Activo**.

![La ventana del programa](Images/es_window.png)

El tamaño y las herramientas están a la izquierda, el lienzo en el centro, la vista previa y los colores a la derecha, y los dos estados del icono abajo. La última línea explica lo que hay bajo el puntero: para saber qué hace un botón, basta con señalarlo.

## Crear un icono

1. Pulsa **Nuevo** (Amiga derecha N). Elige un tamaño y haz clic en el lienzo vacío o en uno de los dibujos preparados.
2. Dibuja el estado **Normal** con las herramientas de la izquierda. **Deshacer** anula cada paso.
3. Pulsa **Brillo** en la línea **Crear activo**, abajo. La imagen activa se crea a partir de la normal.
4. Pulsa **Probar clic** para ver cómo cambia el icono al hacer clic en él.
5. Pulsa **Guardar** y ponle un nombre, por ejemplo `RAM:Prueba.info`.

![La ventana Icono nuevo](Images/es_new.png)

> Los dibujos preparados ya tienen una imagen activa. Elige el cajón, ponle [una pieza](#piezas) y el icono estará listo con unos pocos clics.

## Lienzo

Ambos estados tienen siempre el mismo tamaño, de 1 a 256 píxeles. En Workbench lo habitual son de 46 a 64 píxeles, a menudo 46 × 46.

- Los botones y la lista de la izquierda cambian el tamaño. Si ya hay un dibujo, el programa pregunta: **Escala suave**, **Escala nítida** o **Recortar**, que también puede ampliar el lienzo.
- La rueda del ratón, `+` y `-` cambian el zoom. El botón central del ratón mueve la vista. `F` ajusta el lienzo a la ventana.
- `F10` o **Enfocar** deja solo el lienzo.
- La barra de título muestra la ruta completa del icono y un `*` si hay cambios sin guardar. La línea inferior muestra el tamaño, el zoom y cuántos colores usa el estado que está en el lienzo.
- **Historial** (`Y`) muestra todos los pasos como imágenes pequeñas. Un clic vuelve a uno de ellos, o avanza de nuevo: nada se pierde hasta que dibujes algo nuevo.

![La ventana Historial](Images/es_history.png)
- El ajedrezado muestra las partes transparentes; no se guarda.

## Herramientas

![El panel Herramientas](Images/es_tools.png)

El panel situado bajo las herramientas tiene las opciones de la que está elegida.

| Herramienta | Tecla | Qué hace |
|---|---|---|
| Lápiz | `B` | Dibuja píxeles. Su tamaño está en las opciones |
| Pincel | `P` | Dibuja con bordes suaves. La suavidad se puede ajustar |
| Goma | `E` | Hace transparentes los píxeles |
| Aerosol | `A` | Sigue mientras se mantiene pulsado el botón |
| Pipeta | `I` | Toma un color del lienzo. El botón derecho del ratón lo hace con cualquier herramienta |
| Rellenar | `G` | Rellena los píxeles contiguos de un color |
| Línea | `L` | Con Shift, en pasos de 45 grados |
| Curva | `C` | Arrastra una línea y vuelve a arrastrar para curvarla |
| Rectángulo, Redondo | `R` `K` | Con Shift, un cuadrado. Redondo tiene las esquinas redondas |
| Elipse | `O` | Con Shift, un círculo |
| Degradado | `D` | Del primer color al segundo. Con **Circular, desde el centro**, en círculos |
| Selección, Lazo, Varita | `M` `Q` `W` | Hacen una [selección](#selección) |
| Mover | `V` | Mueve toda la imagen de este estado |
| Texto | `T` | Escribe [texto](#texto) |

**Espejo H** y **Espejo V** dibujan también la otra mitad: un icono simétrico cuesta la mitad de trabajo. **Rellena** pinta el interior de rectángulos y elipses.

## Colores

![El panel Colores](Images/es_colors.png)

- El campo de color izquierdo es con el que dibujas, el derecho es el segundo color. Un clic en el derecho los intercambia (`X`), un clic en el izquierdo mezcla un color nuevo.
- **A** es la opacidad: 255 es opaco, 0 transparente.
- **Usar** dice qué cambian las herramientas: **Todo**, solo el **Color** o solo la opacidad (**Alfa**). `J` alterna entre las tres opciones, véase [Alfa](#alfa).
- También se puede escribir en la casilla un valor como `#306082`.
- **Cambiar** sustituye en la imagen el segundo color por el primero.
- **Icono** hace la paleta con los colores del icono. **Cargar** lee paletas `.hex` (Lospec) y `.gpl` (GIMP).
- **Otro...** (Amiga derecha M) mezcla un color. La fila de abajo muestra los que combinan con él: tonos más oscuros y más claros, sus vecinos en el círculo cromático, los dos a un tercio y el opuesto. Un clic toma uno, **Añadir** los pone todos en la paleta y un clic en **Antes** vuelve atrás.

![La ventana Otro color](Images/es_mixer.png)

## Alfa

La opacidad de un píxel es su valor alfa. Con **Usar**, en el panel Colores, se puede dibujar por separado:

- **Alfa:** las herramientas ponen la opacidad en el valor **A** del primer color; los colores de la imagen se quedan como están. Pon A en 128 y pasa el pincel por una sombra para hacerla más débil. **Degradado** desvanece la imagen si el segundo color tiene otro valor A.
- **Color:** las herramientas cambian el color, los bordes suaves siguen siendo suaves.
- En ambos casos, las partes vacías siguen vacías.
- Con **Alfa**, la goma solo oculta los píxeles. Conservan su color y vuelven al dibujar allí con un valor A más alto, hasta que se cierra el icono: los colores ocultos no se guardan.
- **Cambiar** encuentra entonces el segundo color con cualquier opacidad.

![La ventana Opacidad](Images/es_opacity.png)

**Opacidad** (en el panel inferior y en el menú Imagen) cambia la selección, o toda la imagen si no hay ninguna:

- **Opacidad %** la hace más débil o más fuerte: 50 es la mitad de opaco, 200 el doble.
- **Difuminar** desvanece los bordes hacia dentro en tantos píxeles.
- **Antes, bordes duros** hace cada píxel opaco o invisible. Junto con **Difuminar**, da a todos los bordes la misma suavidad.

**Exportar alfa**, en el menú Proyecto, escribe la opacidad del estado actual como un PNG gris: blanco es opaco, negro transparente. Modifícalo en otro programa y cárgalo con **Importar alfa**. Sirve cualquier imagen: su brillo se convierte en la opacidad y su tamaño se ajusta al lienzo. Las partes vacías siguen vacías.

**Ver alfa** (`H`) muestra la opacidad en gris: blanco es opaco, negro transparente. Mover, pegar, el texto, las piezas y los efectos cambian siempre color y opacidad.

## Selección

**Selección** dibuja un marco, **Lazo** toma el área que rodeas y **Varita** el color en el que haces clic. La **Tolerancia** de Varita dice cuánto puede variar el color.

- Shift añade a la selección, Ctrl quita.
- Arrastra dentro de la selección para moverla; las flechas la mueven un píxel.
- Copiar, Cortar, Pegar, Voltear, Girar, Color y Sombra / Contorno cambian la selección, o toda la imagen si no hay ninguna.
- Esc quita la selección.
- **Centrar** pone el dibujo, o lo seleccionado, en el centro del lienzo. **Alinear**, en el menú Edición, también lo lleva a un borde. Los píxeles vacíos alrededor del dibujo no cuentan.

![Los tiradores de una selección](Images/es_handles.png)

Con la herramienta **Selección** aparecen tiradores. Los blancos cambian el tamaño; Shift mantiene la proporción. El amarillo la gira, con Shift en pasos de 15 grados. La imagen se calcula siempre a partir de los píxeles originales, así que sigue nítida mientras pruebas.

**Girar / Escalar** (Amiga derecha U) hace lo mismo con números:

![La ventana Girar / Escalar](Images/es_turn.png)

## Piezas

![La ventana Piezas](Images/es_parts.png)

**Piezas** (Amiga derecha B) muestra 28 imágenes pequeñas para poner en un icono: flechas, señales, emblemas. La que eliges aparece como selección; arrástrala a su sitio y cambia su tamaño con los tiradores.

- **Tamaño %** es su tamaño en relación con el lienzo.
- Con **En los tonos del primer color**, la pieza toma tu color.
- **Guardar la selección** añade una pieza tuya. Cada PNG que pongas en el cajón `Parts` aparece también en la lista.

> Una pieza se pone solo en el estado abierto. Para tenerla en ambos, termina primero la imagen normal y crea después la activa a partir de ella.

## Capas

![El panel Capas](Images/es_layers.png)

Con las capas, las partes de un icono quedan separadas: el cajón, un signo encima, su sombra, un texto. Cada una se puede mover, cambiar u ocultar después, sin dejar un hueco en lo que hay debajo. El panel está en la pestaña **Capas**, junto a la vista previa. Normal y Activo tienen sus propias capas, hasta 12 cada uno.

- Un clic elige una capa: las herramientas dibujan solo en ella, y Color, Sombra, Opacidad y las demás funciones cambian solo esa capa.
- Un segundo clic selecciona su contenido. Después arrástralo, o escálalo y gíralo con los tiradores.
- La casilla delante del nombre oculta la capa y la vuelve a mostrar.
- La primera capa de la lista queda delante. Los botones crean una capa nueva (`N`), la duplican, la eliminan, la suben, la bajan y la combinan con la inferior.
- **Opacidad** debilita toda la capa. El dibujo en sí no cambia.
- El texto, las piezas, lo que pegas y las sombras reciben su propia capa. Si no lo quieres, desactívalo en el menú **Capa**. Allí están también **Cambiar nombre** y **Combinar todas**.

> **Normal → Activo** copia también las capas. Un efecto crea la imagen activa a partir de todas las capas visibles y la pone en una sola.

Un archivo de icono no tiene capas, solo la imagen acabada. La primera vez que guardas un dibujo con capas, el programa pregunta:

- **Guardar ambos** escribe el icono y, a su lado, un archivo de trabajo: `Test.info` y `Test.pie`. A partir de entonces, **Guardar** escribe los dos.
- **Solo el icono** escribe la imagen acabada. Las capas se pierden al cerrar el dibujo.

Si abres un icono que tiene un archivo de trabajo, el programa pregunta si quieres las capas. Para usar el icono o dárselo a otra persona basta el archivo `.info`.

> Si combinas las capas y guardas, el archivo de trabajo también queda con una sola capa.

## Normal y Activo

![Los dos estados del icono](Images/es_states.png)

- Las pestañas sobre el lienzo, Tab, `1` y `2` cambian de estado.
- **Normal → Activo** y **Activo → Normal** copian una imagen en la otra, **Cambiar** las intercambia.
- **Ver el otro estado** deja ver al trasluz la otra imagen para compararlas.
- **Ventana** abre la vista previa en una ventana propia. Un clic en ella muestra el estado activo.

**Más...** muestra todos los efectos con su intensidad y una vista previa:

![La ventana Crear activo](Images/es_fx.png)

| Efecto | Resultado |
|---|---|
| Brillo | Una línea brillante alrededor del dibujo |
| Brillo oscuro | Un poco más oscuro, con una línea brillante: el aspecto habitual de un icono seleccionado |
| Oscurecer, Aclarar | Menos o más luz |
| Negativo | Los colores opuestos |
| Tinte | La imagen en los tonos de un solo color |
| Luz en el borde | Luz a lo largo del borde interior |
| Botón pulsado | Más pequeño y oscuro, como si estuviera pulsado |
| Cajón abierto | El frente se inclina y detrás se ven papeles |
| GlowIcon | Más oscuro, con anillos duros en blanco, amarillo y oro, como en los iconos de AmigaOS 3.5 |

> El efecto sustituye la imagen activa. Si la habías dibujado a mano, **Deshacer** la recupera.

## En Workbench

![La ventana En Workbench](Images/es_desk.png)

**En Workbench...** (`S`) muestra cómo se verá de verdad el icono: junto a los iconos de tu disco de sistema y sobre tu fondo de Workbench. Así ves antes de guardar qué hace cada formato con el dibujo.

- **PNG doble** conserva todos los colores y los bordes suaves.
- **SmartIcon** y **GlowIcon** tienen como máximo 256 colores; un GlowIcon tiene bordes duros.
- **Smart, 256 colores** es el SmartIcon en una pantalla o con una icon.library sin transparencia: los bordes suaves se vuelven grises.
- Un clic en un icono muestra su estado Activo. **El doble de grande** muestra mejor los bordes.

**Mostrar en el Workbench real** oculta la ventana y pone allí los iconos. Haz clic en ellos, muévelos; un doble clic en uno devuelve el programa. No se guardan en ninguna parte.

## Texto

![La ventana Texto](Images/es_text.png)

Haz clic en el lienzo con la herramienta Texto, donde deba empezar. Se escribe en Inter o en una fuente TrueType u OpenType elegida con **Otra fuente**. El texto colocado es una selección: arrástralo, o ponle una sombra o un contorno antes de hacer clic en otro sitio. Desactiva **Bordes suaves** para iconos pequeños de pixel art.

## Color, sombra y contorno

![La ventana Sombra / Contorno](Images/es_shadow.png)

- **Color** (Amiga derecha L): tono, saturación, brillo y contraste.
- **Sombra / Contorno** (Amiga derecha W): una sombra suave detrás del dibujo o una línea a su alrededor.

Si hay una selección, solo la cambian a ella. Con **Ambos estados** cambian a la vez la imagen normal y la activa.

## Abrir e importar

**Abrir** carga imágenes PNG, iconos PNG dobles, los iconos de AmigaOS 4 y también iconos más antiguos (NewIcons, OS 3.5, de 4 y 8 colores). Los SmartIcons, los de la `icon.library` de Peter Keunecke, conservan sus colores semitransparentes. Los iconos de más de 256 x 256 píxeles se reducen; el programa pregunta antes. **Abrir recientes**, en el menú Proyecto, tiene los últimos ocho archivos.

El programa tiene su propia ventana para elegir archivos. Aparece siempre que se carga o se guarda algo:

![La ventana para abrir un archivo](Images/es_files.png)

- **A la izquierda** están los discos. La línea bajo el nombre muestra lo lleno que está el disco.
- **A la derecha** están los archivos, al principio con iconos grandes. También hay una lista con tamaño y fecha y una vista con iconos pequeños: los tres botones de arriba a la derecha, o Amiga derecha con `1`, `2`, `3`. La ventana recuerda tu elección. Los iconos y las imágenes PNG muestran su contenido.
- **Arriba** están el botón para volver, el cajón superior, la ruta y el cajón nuevo. Se puede escribir cualquier ruta, también con una asignación como `FONTS:`.
- En la lista, un clic en Nombre, Tamaño o Fecha ordena los archivos; otro clic invierte el orden.
- Un doble clic abre un cajón o un archivo. Las flechas eligen, Return abre, Retroceso con el nombre vacío va al cajón superior y Esc cancela.

**Importar** carga cualquier imagen que tenga un datatype (ILBM, GIF, JPEG...):

![La ventana Importar imagen](Images/es_import.png)

1. Si la imagen no tiene transparencia, haz clic en su fondo en la vista previa: ese color se vuelve transparente.
2. Si en un JPEG quedan manchas alrededor del borde, aumenta la **Tolerancia**.
3. Con **Solo desde el borde hacia dentro** se conserva ese mismo color dentro del dibujo.
4. Termina con **Escalar a lienzo**, **Cambiar lienzo** o **Icono nuevo**.

Si el programa funciona en Workbench, también se pueden soltar iconos e imágenes en la ventana.

## Guardar

**Guardar** escribe un icono PNG doble, un GlowIcon o un SmartIcon, según lo elegido en las preferencias. Pregunta antes de sustituir un icono de otro formato.

Un **GlowIcon** es el icono de AmigaOS 3.5 y posteriores. Se ve aunque no haya soporte para iconos PNG, también en otros sistemas. Elígelo en las preferencias, Al guardar:

![Las preferencias, Al guardar, con SmartIcon](Images/es_general.png)

- Un píxel está o no está: los píxeles con una opacidad de 128 o más quedan opacos, los demás desaparecen. Los bordes suaves y las sombras quedan duros.
- Cada imagen tiene hasta 256 colores, y uno de ellos es el transparente. Elige menos con **Colores** para pantallas con pocos colores.
- **Suavizar los degradados con una trama fina** mezcla colores vecinos si la imagen tiene demasiados. Así no se ven escalones en los degradados suaves. Las zonas de un solo color quedan limpias.

Un **SmartIcon** es un GlowIcon cuyos bordes y sombras pueden seguir siendo suaves: además de los píxeles opacos tiene dos niveles semitransparentes, con una opacidad del 38 % y del 63 %.

- Se carga más rápido que un icono PNG y necesita menos memoria.
- Necesita la `icon.library` 46.4 o posterior de Peter Keunecke. Otras muestran los píxeles semitransparentes opacos y grisáceos.
- Los colores semitransparentes son aproximados: 27 con el 38 % y 216 con el 63 % de opacidad. Cuentan como colores de la imagen.
- En las preferencias, tres controles fijan desde qué opacidad un píxel pasa al 38 %, al 63 % o a ser sólido. **icon.library** pone los intervalos que usa esa biblioteca. No se pueden ajustar de modo que un icono cambie al abrirlo y volver a guardarlo.

La vista previa y su ventana propia muestran las imágenes tal como quedan en el formato elegido, medio segundo después del último cambio. El nombre del formato está debajo de las imágenes. El lienzo y las imágenes de abajo conservan toda la calidad.

La imagen en el programa no cambia: guárdala también como icono PNG doble si quieres conservar los bordes suaves.

![La ventana Datos del icono](Images/es_info.png)

El tipo se elige en el panel **Datos del icono**, a la derecha. El programa asociado (**Abrir con**), la pila y los tipos de herramienta (Tool Types) están en la ventana **Tipos de herram. / Pila**. Todo ello se conserva al abrir un icono y volver a guardarlo.

- **Poner imágenes en un icono** (menú Proyecto) escribe las dos imágenes en otro icono que ya existe. Su tipo, programa asociado, pila, tipos de herramienta y posición se conservan. Es la forma más segura de dar a un programa un icono nuevo.
- **Exportar PNG** escribe solo el estado actual como imagen PNG.
- Con una opción de las preferencias, el icono anterior se conserva con `.bak` añadido a su nombre.

## Preferencias

![La ventana de preferencias](Images/es_settings.png)

Amiga derecha P o el menú Preferencias.

- **Pantalla:** una ventana en Workbench o una pantalla propia con el modo que elijas. Una pantalla nueva vuelve a la anterior a los 15 segundos si no se confirma. Aquí están también la fuente, el tamaño y los colores de la interfaz. En AmigaOS 3 los marcos de las ventanas tienen también estos colores; sin la marca son los del sistema.
- **Lienzo:** el ajedrezado, las líneas de la cuadrícula, la intensidad de Ver el otro estado y lo que hace el botón derecho del ratón.
- **Al guardar:** formato de los iconos guardados con sus colores y su opacidad, y copias de seguridad.
- **General:** tamaño y tipo de un icono nuevo, pasos para deshacer, idioma y si se recuerdan las preferencias.

Las preferencias están en el archivo `PNGIconEditor.prefs`, junto al programa.

El español viene con el programa como catálogo: aparece con **Sistema** si es el idioma elegido en las preferencias Locale. Los otros idiomas son inglés, turco y alemán. Se pueden añadir más, véase `ReadMe` en el cajón `Catalogs`.

## Minimizar a un icono

Amiga derecha J o **Minimizar a un icono** en el menú Proyecto convierte el programa en un icono de Workbench, para dejar sitio a otras ventanas. Un doble clic en el icono lo recupera con el dibujo y todos los pasos de deshacer. Un archivo que se suelta encima se abre. Si el programa tiene pantalla propia, esta se cierra mientras tanto. En AmigaOS 3 la barra de título tiene también un botón para ello.

## Teclas

Las teclas de las herramientas están en la tabla de [Herramientas](#herramientas).

| Tecla | Qué hace |
|---|---|
| Tab, `1`, `2` | Normal y Activo |
| `+` `-` o rueda | Zoom |
| `F` | Ajustar a la ventana |
| `#` | Cuadrícula de píxeles |
| `H` | Ver alfa |
| `S` | En Workbench |
| `Y` | Historial |
| `N` | Capa nueva |
| `J` | Usar todo, solo color, solo alfa |
| `[` `]` | Pincel más pequeño, más grande |
| `X` | Intercambiar los dos colores |
| `U` | Formas rellenas |
| `F10` | Solo el lienzo |
| Flechas | Mover la selección un píxel |
| Del, Esc | Borrar, quitar la selección |

Con Amiga derecha o Ctrl:

| Tecla | Qué hace |
|---|---|
| `N` `O` `S` | Nuevo, Abrir, Guardar. Ctrl Shift S: Guardar como |
| `Z` `Y` | Deshacer, Rehacer |
| `X` `C` `V` | Cortar, Copiar, Pegar |
| `A` `D` | Seleccionar todo, nada |
| `I` `E` | Importar, Exportar |
| `F` `R` | Datos del icono, Tamaño / Recorte |
| `L` `W` `U` | Color, Sombra / Contorno, Girar / Escalar |
| `B` `T` | Insertar una pieza, Probar clic |
| `M` `P` | Mezclar un color, Preferencias |
| `H` `K` `G` | Ayuda, atajos, este manual |
| `J` | Minimizar a un icono |
| `Q` | Salir |

En este manual, las flechas y la rueda desplazan el texto, Espacio avanza una página y Esc lo cierra.

## ARexx

El puerto es `PNGICONEDITOR` (`PNGICONEDITOR.1` para una segunda copia). `Badge.rexx`, en el cajón `Rexx`, es un ejemplo: pone una pieza en la esquina de un icono. Inicia el programa y escribe en un Shell:

```
rx Badge.rexx SYS:Tools/Calculator.info Star RAM:Calculator.info
```

Las coordenadas empiezan en 0,0, en la esquina superior izquierda. Los valores entre corchetes se pueden omitir.

| Orden | Qué hace |
|---|---|
| `NEW [tamaño] [tipo]` | Tipo: EMPTY, DISK, DRAWER, TOOL, PROJECT, TRASHCAN |
| `OPEN archivo` | Abre un icono |
| `SAVE [formato]`, `SAVEAS archivo.info [formato]` | Lo guarda. Formato: PNG, GLOWICON o SMARTICON, los dos últimos con un máximo de 16 a 256 colores, p. ej. `GLOWICON 64`; si falta, el de las preferencias |
| `EXPORT archivo [ALPHA]` | Escribe el estado actual como PNG, o su opacidad en gris |
| `IMPORT archivo [SCALE\|CANVAS\|NEW\|ALPHA]` | Carga una imagen; ALPHA: solo su brillo, como opacidad |
| `APPLY archivo [formato]` | Pone las imágenes en otro icono |
| `STATE NORMAL\|SELECTED` | Cambia de estado |
| `COPYSTATE NORMAL\|SELECTED` | Copia este estado en el otro |
| `SWAP` | Intercambia las dos imágenes |
| `SIZE ancho alto [SMOOTH\|SHARP\|CROP]` | Tamaño del lienzo |
| `EFFECT nombre [intensidad]` | GLOW, DARKEN, BRIGHTEN, NEGATIVE, TINT, EDGELIGHT, PRESSED, OPENDRAWER, GLOWICON, DARKGLOW; intensidad de 1 a 100. Después queda abierto el estado Activo |
| `COLOR rrggbb[aa]`, `COLOR2 ...` | Primer y segundo color |
| `BRUSH tamaño`, `FILLED 0\|1`, `CORNER radio` | Opciones de las herramientas |
| `DRAWON BOTH\|COLOR\|ALPHA` | Qué cambian las herramientas |
| `PIXEL x y`, `DOT x y`, `SPRAY x y`, `FILL x y` | Dibujan en un punto |
| `LINE x0 y0 x1 y1` | Igual RECT, ROUNDRECT, ELLIPSE, GRADIENT |
| `CURVE x0 y0 x1 y1 x y` | Su centro pasa por x y |
| `TEXT x y altura "texto"` | Escribe texto |
| `GETPIXEL x y` | Devuelve el color |
| `SELECT x y ancho alto`, `SELECT ALL\|NONE`, `WAND x y` | Seleccionan |
| `MOVE x y`, `CUT`, `COPY`, `PASTE`, `CLEAR` | Trabajan con la selección |
| `FLIP H\|V`, `ROTATE grados [ancho%] [alto%]` | Voltear, girar, escalar |
| `ALIGN LEFT\|CENTER\|RIGHT TOP\|MIDDLE\|BOTTOM` | Alinea el dibujo o la selección; una palabra o las dos |
| `ADJUST tono [saturación] [brillo] [contraste]` | Cambia los colores |
| `OPACITY porcentaje [borde suave] [HARD]` | Cambia la opacidad, de 0 a 200 por ciento; borde suave de 0 a 16 |
| `SHADOW` | Con los valores de la ventana Sombra / Contorno |
| `PART nombre [tamaño]` | Una imagen del cajón Parts |
| `LAYER ...` | Trabaja con las capas: `NEW [nombre]`, `COPY`, `DELETE`, `UP`, `DOWN`, `MERGE`, `FLATTEN`, `NAME nombre`, `OPACITY porcentaje`; `SELECT`, `SHOW`, `HIDE` con un número, 1 es la inferior. `KEEP`: al guardar se escribe también el archivo de trabajo. Un script solo recibe una capa nueva con `LAYER NEW` |
| `UNDO`, `REDO`, `TOFRONT`, `QUIT` | |
| `ICONIFY` | Convierte la ventana en un icono, cualquier otra orden la recupera |
| `GET valor` | VERSION, FILE, WIDTH, HEIGHT, STATE, CHANGED, TYPE, STACK, DEFTOOL, TOOLTYPES, COLOR, COLOR2, BRUSH, SELECTION, LAYERS, LAYER, ERROR |
| `SET TYPE\|STACK\|DEFTOOL\|TOOLTYPES valor` | Las líneas de los tipos de herramienta se separan con `'0A'x` |

RC es 0, o 5 si no hay nada que devolver, 10 si la orden ha fallado y 20 si es desconocida. `GET ERROR` da el motivo. Las órdenes nunca preguntan: para sustituir un archivo o perder cambios, añade `FORCE` al final de la orden.

## Instalación

Lo que necesita:

- 68020 o superior, AmigaOS 3.0 o posterior
- una pantalla de 15 bits de color o más (CyberGraphX o Picasso96)
- `freetype2.library` 2, incluida en el cajón Libs
- para ver los iconos en Workbench, una `icon.library` que admita iconos PNG, por ejemplo la de Peter Keunecke
- para otros formatos de imagen, `picture.datatype` 43 y el datatype del formato

Abre el icono **Install**. Copia el programa a un cajón que elijas, y `freetype2.library` a `LIBS:` si la tuya es más antigua.

A mano: copia el cajón PNGIconEditor a cualquier sitio; `Fonts`, `Parts`, `Images` y `Catalogs` deben quedar junto al programa. Copia `Libs/freetype2.library` a `LIBS:` si aún no tienes la versión 2. `freetype2.library.060` es la versión compilada para el 68060 y se copia como `freetype2.library`.

Para quitar el programa, borra su cajón. Puede que otros programas también usen `freetype2.library`.

## Si algo va mal

- **Workbench no muestra el icono:** necesita una `icon.library` que admita iconos PNG, véase [Instalación](#instalación). O guarda el icono como GlowIcon, véase [Guardar](#guardar). No todas las `icon.library` muestran un icono de más de 256 x 256 píxeles: ábrelo en el programa, que lo reduce, y guárdalo.
- **El programa pide 15 bits de color:** elige para Workbench un modo de 16, 24 o 32 bits en las preferencias ScreenMode.
- **La pantalla propia no se ve o las preferencias están revueltas:** cierra el programa y borra el archivo `PNGIconEditor.prefs`.
- **Alt no quita de la selección:** puede que ClickToFront use ese clic. Usa Ctrl.
- **Quedan manchas alrededor de un JPEG:** aumenta la Tolerancia en la ventana de importar.
- **Un icono soltado en la ventana no se abre:** solo funciona mientras el programa está en la pantalla de Workbench.

## Licencias

Los textos completos están en el cajón Licenses.

- Fuente Inter: SIL Open Font License 1.1, (c) The Inter Project Authors.
- freetype2.library: MIT License, (c) 2026 Serkan Dursun. Portions of this software are copyright (C) 2026 The FreeType Project (www.freetype.org). All rights reserved.
- libpng: PNG Reference Library License. zlib: zlib License.

El programa se ofrece sin ninguna garantía. Guarda copias de tus iconos.
