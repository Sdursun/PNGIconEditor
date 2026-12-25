# PNGIconEditor 1.8

Editor for dual PNG icons, for AmigaOS 3. (c) 2026 Serkan Dursun

On Workbench an icon has two pictures: one is shown normally, the other while the icon is selected. PNGIconEditor draws both side by side and saves them in one file, a **dual PNG icon** with 24 bit colors and transparency.

![The window of the program](Images/en_window.png)

Size and tools are on the left, the canvas is in the middle, preview and colors are on the right, and the two states of the icon are below. The last line explains whatever is under the pointer: to learn what a button does, just point at it.

## Make an icon

1. Press **New** (right Amiga N). Choose a size, then click the empty canvas or one of the ready drawings.
2. Draw the **Normal** state with the tools on the left. **Undo** takes back every step.
3. Press **Glow** in the line **Make Selected** below. The selected picture is made from the normal one.
4. Press **Test Click** to see how the icon changes when it is clicked.
5. Press **Save** and give it a name, for example `RAM:Test.info`.

![The window New Icon](Images/en_new.png)

> The ready drawings have a Selected picture already. Choose the drawer, put [a part](#parts) on it, and the icon is done with a few clicks.

## Canvas

Both states always have the same size, 1 to 256 pixels. On Workbench 48 to 64 pixels are usual.

- The buttons and the list on the left change the size. If there is a drawing, the program asks: scale it **smooth** or **sharp**, or **crop / expand**.
- The mouse wheel, `+` and `-` zoom. The middle mouse button moves the view. `F` fits the canvas into the window.
- `F10` or **Focus** leaves only the canvas.
- The checker pattern shows transparent places; it is not saved.

## Tools

![The panel Tools](Images/en_tools.png)

The panel below the tools has the options of the chosen one.

| Tool | Key | What it does |
|---|---|---|
| Pencil | `B` | Draws pixels. Its size is in the options |
| Brush | `P` | Draws with soft edges. The softness can be set |
| Eraser | `E` | Makes pixels transparent |
| Spray | `A` | Goes on while the button is held |
| Picker | `I` | Takes a color from the canvas. The right mouse button does it with every tool |
| Fill | `G` | Fills connected pixels of one color |
| Line | `L` | With Shift in steps of 45 degrees |
| Curve | `C` | Drag a line, then drag again to bend it |
| Rect, Round | `R` `K` | A square with Shift. Round has round corners |
| Ellipse | `O` | A circle with Shift |
| Grad | `D` | From the first color to the second. With **Round, from the middle** in circles |
| Select, Lasso, Wand | `M` `Q` `W` | Make a [selection](#selection) |
| Move | `V` | Moves the whole picture of this state |
| Text | `T` | Writes [text](#text) |

**Mirror H** and **Mirror V** draw the other half as well, which is half the work for a symmetric icon. **Filled Shape** fills rectangles and ellipses.

## Colors

![The panel Colors](Images/en_colors.png)

- The left color field is the one you draw with, the right one is the second color. A click on the right one swaps them (`X`), a click on the left one mixes a new color.
- **A** is the opacity: 255 is solid, 0 transparent.
- **Draw** says what the tools change: **Both**, only the **Color**, or only the opacity (**Alpha**). `J` goes through them, see [Alpha](#alpha).
- You can also type a value like `#306082` into the box.
- **Replace** changes the second color to the first one in the picture.
- **Icon** makes the palette from the colors of the icon. **Load** reads `.hex` (Lospec) and `.gpl` (GIMP) palettes.

## Alpha

The opacity of a pixel is its alpha value. With **Draw** in the panel Colors it can be drawn on its own:

- **Alpha:** the tools set the opacity to the value **A** of the first color; the colors in the picture stay. Set A to 128 and go over a shadow with the brush to make it weaker. **Grad** fades the picture out if the second color has another A.
- **Color:** the tools change the color, soft edges stay soft.
- In both, empty places stay empty.
- With **Alpha** the eraser only hides pixels. They keep their color and come back when you draw there with a higher A, until the icon is closed: hidden colors are not saved.
- **Replace** then finds the second color with every opacity.

![The window Opacity](Images/en_opacity.png)

**Opacity** (in the lower panel and in the menu Image) changes the selection, or the whole picture if there is none:

- **Opacity %** makes it weaker or stronger: 50 is half as solid, 200 twice.
- **Soft edge** lets the edges fade over so many pixels, inwards.
- **Hard edges first** makes every pixel solid or invisible. Together with **Soft edge** it gives all edges the same softness.

**Export Alpha** in the menu Project writes the opacity of the current state as a gray PNG: white is solid, black transparent. Change it in another program and load it with **Import Alpha**. Every picture works, its brightness becomes the opacity; it is scaled to the canvas. Empty places stay empty.

**Show alpha** (`H`) shows the opacity as gray: white is solid, black transparent. Moving, pasting, text, parts and the effects always work with both.

## Selection

**Select** draws a frame, **Lasso** takes the area you draw around, **Wand** the color you click. The **Tolerance** of Wand says how much the color may differ.

- Shift adds to the selection, Ctrl takes away.
- Drag inside the selection to move it; the arrow keys move it by one pixel.
- Copy, Cut, Paste, Flip, Rotate, Color and Shadow / Outline change the selection, or the whole picture if there is none.
- Esc ends the selection.

![The handles of a selection](Images/en_handles.png)

With the tool **Select** it has handles. The white ones scale it, Shift keeps its shape. The yellow one turns it, with Shift in steps of 15 degrees. The picture is always made from the first pixels, so it stays sharp while you try.

**Rotate / Scale** (right Amiga U) does the same with numbers:

![The window Rotate / Scale](Images/en_turn.png)

## Parts

![The window Parts](Images/en_parts.png)

**Parts** (right Amiga B) shows 28 small pictures to put on an icon: arrows, signs, emblems. The one you click comes as a selection; drag it to its place and scale it with the handles.

- **Size %** is its size compared to the canvas.
- With **In the shades of the first color** the part gets your color.
- **Save the selection as a part** adds your own. Every PNG you put into the drawer `Parts` is in the list too.

> A part comes to the open state only. To have it in both, finish the normal picture first, then make Selected from it.

## Normal and Selected

![The two states of the icon](Images/en_states.png)

- The tabs above the canvas, Tab, `1` and `2` switch the state.
- **Normal → Selected** and **Selected → Normal** copy one picture to the other, **Swap** exchanges them.
- **Show other state** lets the other picture shine through, to compare them.
- **Pop out** opens the preview in a window of its own. A click there shows Selected.

**More...** shows all effects with their strength and a preview:

![The window Make Selected](Images/en_fx.png)

| Effect | Result |
|---|---|
| Glow | A bright line around the drawing |
| Dark Glow | A little darker, with a glowing line: the usual look of a selected icon |
| Darken, Brighten | Less or more light |
| Negative | The opposite colors |
| Tint | The picture in the shades of one color |
| Edge light | Light inside the edges |
| Pressed button | Smaller and darker, as if pressed |
| Open drawer | The front tilts down, with paper behind it |
| GlowIcon | Darker, with hard rings in white, yellow and gold, as on the icons of AmigaOS 3.5 |

> The effect replaces the Selected picture. If you had drawn one by hand, **Undo** brings it back.

## Text

![The window Text](Images/en_text.png)

Click on the canvas with the Text tool where the text starts. It is written in Inter or in a TrueType or OpenType font chosen with **Other font**. The placed text is a selection: drag it, or give it a shadow or an outline before you click somewhere else. Switch off **Smooth edges** for small pixel art icons.

## Color, shadow and outline

![The window Shadow / Outline](Images/en_shadow.png)

- **Color** (right Amiga L): hue, saturation, brightness and contrast.
- **Shadow / Outline** (right Amiga W): a soft shadow behind the drawing, or a line around it.

They change only the selection if there is one. With **Both states** the normal and the selected picture change together.

## Open and import

**Open** loads PNG pictures, dual PNG icons, the icons of AmigaOS 4, and older icons too (NewIcons, OS 3.5, 4 and 8 colors). SmartIcons, the ones of the `icon.library` of Peter Keunecke, keep their half transparent colors. Icons larger than 256 x 256 pixels are made smaller, the program asks before. **Open Recent** in the menu Project has the last eight files.

The program has its own window to choose a file. It opens for everything that is loaded or saved:

![The window to open a file](Images/en_files.png)

- **On the left** are the disks. The line below a name shows how full the disk is.
- **On the right** are the files, at first with large icons. There is also a list with size and date and a view with small icons: the three buttons at the top right, or right Amiga with `1`, `2`, `3`. The window remembers your choice. Icons and PNG pictures show what is in them.
- **At the top** are Back, Parent, the path and New drawer. Any path can be typed there, also with an assign like `FONTS:`.
- In the list, a click on Name, Size or Date sorts the files, a second click turns the order around.
- A double click opens a drawer or a file. The arrow keys choose, Return opens, Backspace in the empty name goes to the parent drawer, Esc cancels.

**Import** loads every picture that has a datatype (ILBM, GIF, JPEG...):

![The window Import Picture](Images/en_import.png)

1. If the picture has no transparency, click its background in the preview: that color becomes transparent.
2. If a JPEG keeps spots around the edge, raise **Tolerance**.
3. With **Only from the border inwards** the same color inside the drawing stays.
4. Finish with **Scale to canvas**, **Change canvas** or **New icon**.

Icons and pictures can also be dropped on the window if the program runs on Workbench.

## Save

**Save** writes a dual PNG icon, a GlowIcon or a SmartIcon, as chosen in the settings. It asks before it replaces an icon in another format.

A **GlowIcon** is the icon of AmigaOS 3.5 and later. It is shown without support for PNG icons, also on other systems. Choose it in the settings, General:

![The settings, General, with GlowIcon](Images/en_general.png)

- A pixel is there or not: pixels with an opacity of 128 or more become solid, the others disappear. Soft edges and shadows become hard.
- Each picture has up to 256 colors, one of them is the transparent one. Choose less with **Colors** for screens with few colors.

A **SmartIcon** is a GlowIcon whose edges and shadows can stay soft: besides solid pixels it has two half transparent levels, with 38 % and 63 % opacity.

- It loads faster than a PNG icon and needs less memory.
- It needs the `icon.library` 46.4 or later of Peter Keunecke. Others show the half transparent pixels solid and grayish.
- The half transparent colors are rough: 27 with 38 % and 216 with 63 % opacity. They count as colors of the picture.

The picture in the program stays as it was: save it as a dual PNG icon too if you want to keep the soft edges.

![The window Icon Info](Images/en_info.png)

The type is chosen in the panel **Icon Info** on the right. Default tool, stack and tool types are in the window **Tool Types / Stack**. All of it is kept when an icon is opened and saved again.

- **Put Pictures into Icon** (menu Project) writes the two pictures into another icon that exists. Its type, default tool, stack, tool types and position stay. This is the safest way to give a program a new icon.
- **Export PNG** writes only the current state as a PNG picture.
- With a switch in the settings, the old icon is kept with `.bak` added to its name.

## Settings

![The window Settings](Images/en_settings.png)

Right Amiga P or the menu Settings.

- **Display:** a window on Workbench or an own screen with the mode you choose. A new screen goes back after 15 seconds if it is not confirmed. Font, size and colors of the interface are here too. On AmigaOS 3 the frames of the windows have these colors as well; without the check mark they are those of the system.
- **Canvas:** checker pattern, grid lines, strength of Show other state, what the right mouse button does.
- **General:** size and type of a new icon, undo steps, language, the format of saved icons, backups, and remembering the settings.

The settings are in the file `PNGIconEditor.prefs` next to the program.

The language is English, Turkish or German. **System** takes the one of the preferences Locale, that can also be Spanish: its catalog comes with the program, the manual is in English. More languages can be added, see `ReadMe` in the drawer `Catalogs`.

## Keys

The keys of the tools are in the table in [Tools](#tools).

| Key | What it does |
|---|---|
| Tab, `1`, `2` | Normal and Selected |
| `+` `-` or wheel | Zoom |
| `F` | Fit into the window |
| `#` | Pixel grid |
| `H` | Show alpha |
| `J` | Draw both, only color, only alpha |
| `[` `]` | Brush smaller, larger |
| `X` | Swap the two colors |
| `U` | Filled shapes |
| `F10` | Canvas only |
| Arrow keys | Move the selection by one pixel |
| Del, Esc | Clear, end the selection |

With right Amiga or Ctrl:

| Key | What it does |
|---|---|
| `N` `O` `S` | New, Open, Save. Ctrl Shift S: Save As |
| `Z` `Y` | Undo, Redo |
| `X` `C` `V` | Cut, Copy, Paste |
| `A` `D` | Select all, none |
| `I` `E` | Import, Export |
| `F` `R` | Icon Info, Resize |
| `L` `W` `U` | Color, Shadow / Outline, Rotate / Scale |
| `B` `T` | Insert a part, Test Click |
| `M` `P` | Mix a color, Settings |
| `H` `K` `G` | Help, shortcuts, this manual |
| `Q` | Quit |

In this manual the arrow keys and the wheel scroll, Space goes on by a page, Esc closes it.

## ARexx

The port is `PNGICONEDITOR` (`PNGICONEDITOR.1` for a second copy). `Badge.rexx` in the drawer `Rexx` is an example: it puts a part into the corner of an icon. Start the program, then in a Shell:

```
rx Badge.rexx SYS:Tools/Calculator.info Star RAM:Calculator.info
```

Coordinates start at 0,0 in the top left corner. Values in brackets may be left out.

| Command | What it does |
|---|---|
| `NEW [size] [type]` | Type: EMPTY, DISK, DRAWER, TOOL, PROJECT, TRASHCAN |
| `OPEN file` | Opens an icon |
| `SAVE [format]`, `SAVEAS file.info [format]` | Saves it. Format: PNG, GLOWICON or SMARTICON, the last two with up to 16 to 256 colors, e.g. `GLOWICON 64`; else the one of the settings |
| `EXPORT file [ALPHA]` | Writes the current state as PNG, or its opacity as gray |
| `IMPORT file [SCALE\|CANVAS\|NEW\|ALPHA]` | Loads a picture; ALPHA: only its brightness, as opacity |
| `APPLY file [format]` | Puts the pictures into another icon |
| `STATE NORMAL\|SELECTED` | Switches the state |
| `COPYSTATE NORMAL\|SELECTED` | Copies this state to the other one |
| `SWAP` | Exchanges the two pictures |
| `SIZE width height [SMOOTH\|SHARP\|CROP]` | Size of the canvas |
| `EFFECT name [strength]` | GLOW, DARKEN, BRIGHTEN, NEGATIVE, TINT, EDGELIGHT, PRESSED, OPENDRAWER, GLOWICON, DARKGLOW; strength 1 to 100. Afterwards the state Selected is open |
| `COLOR rrggbb[aa]`, `COLOR2 ...` | First and second color |
| `BRUSH size`, `FILLED 0\|1`, `CORNER radius` | Options of the tools |
| `DRAWON BOTH\|COLOR\|ALPHA` | What the tools change |
| `PIXEL x y`, `DOT x y`, `SPRAY x y`, `FILL x y` | Draw at one place |
| `LINE x0 y0 x1 y1` | RECT, ROUNDRECT, ELLIPSE, GRADIENT the same |
| `CURVE x0 y0 x1 y1 x y` | Its middle goes through x y |
| `TEXT x y height "text"` | Writes text |
| `GETPIXEL x y` | Gives the color |
| `SELECT x y width height`, `SELECT ALL\|NONE`, `WAND x y` | Select |
| `MOVE x y`, `CUT`, `COPY`, `PASTE`, `CLEAR` | Work with the selection |
| `FLIP H\|V`, `ROTATE degrees [width%] [height%]` | Flip, turn, scale |
| `ADJUST hue [saturation] [brightness] [contrast]` | Changes the colors |
| `OPACITY percent [soft edge] [HARD]` | Changes the opacity, 0 to 200 percent; soft edge 0 to 16 |
| `SHADOW` | With the values of the window Shadow / Outline |
| `PART name [size]` | A picture of the drawer Parts |
| `UNDO`, `REDO`, `TOFRONT`, `QUIT` | |
| `GET value` | VERSION, FILE, WIDTH, HEIGHT, STATE, CHANGED, TYPE, STACK, DEFTOOL, TOOLTYPES, COLOR, COLOR2, BRUSH, SELECTION, ERROR |
| `SET TYPE\|STACK\|DEFTOOL\|TOOLTYPES value` | Lines of the tool types are divided by `'0A'x` |

RC is 0, or 5 if there is nothing to give, 10 if the command failed, 20 if it is unknown. `GET ERROR` has the reason. Commands never ask: to replace a file or lose changes, add `FORCE` at the end of the command.

## Installation

What it needs:

- 68020 or better, AmigaOS 3.0 or newer
- a screen with 15 bit colors or more (CyberGraphX or Picasso96)
- `freetype2.library` 2, included in the drawer Libs
- to see the icons on Workbench, an `icon.library` that supports PNG icons, e.g. the one of Peter Keunecke
- for other picture formats `picture.datatype` 43 and the datatype of the format

Start the icon **Install**. It copies the program to a drawer you choose, and `freetype2.library` to `LIBS:` if yours is older.

By hand: copy the drawer PNGIconEditor anywhere; `Fonts`, `Parts`, `Images` and `Catalogs` must stay next to the program. Copy `Libs/freetype2.library` to `LIBS:` if you do not have version 2 yet. `freetype2.library.060` is the build for the 68060 and is copied as `freetype2.library`.

To remove the program, delete its drawer. Other programs may use `freetype2.library` as well.

## If something is wrong

- **Workbench does not show the icon:** it needs an `icon.library` that supports PNG icons, see [Installation](#installation). Or save the icon as a GlowIcon, see [Save](#save). An icon that is larger than 256 x 256 pixels is not shown by every `icon.library`: open it in the program, it becomes smaller, and save it.
- **The program asks for 15 bit colors:** choose a mode with 16, 24 or 32 bit for Workbench in the preferences ScreenMode.
- **The own screen cannot be seen, or the settings are a mess:** end the program and delete the file `PNGIconEditor.prefs`.
- **Alt does not take away from the selection:** ClickToFront may use that click. Use Ctrl.
- **Spots stay around a JPEG:** raise Tolerance in the import window.
- **An icon dropped on the window does not open:** this works only while the program is on the Workbench screen.

## Licenses

The full texts are in the drawer Licenses.

- Font Inter: SIL Open Font License 1.1, (c) The Inter Project Authors.
- freetype2.library: MIT License, (c) 2026 Serkan Dursun. Portions of this software are copyright (C) 2026 The FreeType Project (www.freetype.org). All rights reserved.
- libpng: PNG Reference Library License. zlib: zlib License.

The program comes without any warranty. Keep copies of your icons.
