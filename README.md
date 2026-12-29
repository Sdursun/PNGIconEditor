# PNGIconEditor

**English** | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Español](README_es.md)

An icon editor for AmigaOS 3, AmigaOS 4 and MorphOS.

On Workbench an icon has two pictures: one is shown normally, the other while the icon is selected. PNGIconEditor draws both side by side and saves them in one file, as a **dual PNG icon** with 24 bit colors and transparency, as a **GlowIcon** or as a **SmartIcon**.

![The main window](screenshots/amigaos3_en.png)

## Features

- Canvas from 1 to 256 pixels, with ready drawings to start from
- Pencil, soft brush, spray, fill, line, curve, shapes, gradients, text, mirror
- Color and alpha channel drawn together or separately, soft edges by numbers
- Selection as a frame, with lasso or magic wand; scale and turn it freely
- The selected picture made with one click: Glow, Dark Glow, Darken, Brighten and more
- Up to 12 layers for each picture, kept in a work file next to the icon: a badge, a shadow or a text stays movable
- All steps as small pictures to go back to
- Shows how the icon looks in every format on your Workbench, before you save it
- Iconifies to an icon on the Workbench
- The preview shows the picture in the format it will be saved in; SmartIcons have adjustable opacity ranges and, if you like, smoother gradients
- 28 ready parts, shadow, outline, color changes
- Opens PNG and dual PNG icons, icons of AmigaOS 4, SmartIcons, GlowIcons, NewIcons and older ones
- Imports every picture format with a datatype
- File window of its own that shows the icons with their pictures
- Puts new pictures into an existing icon; its tool types stay
- ARexx port
- English, German, Turkish and Spanish; other languages can be added with a catalog

## Screenshots

| AmigaOS 4 | MorphOS |
|---|---|
| ![AmigaOS 4](screenshots/amigaos4.png) | ![MorphOS](screenshots/morphos.png) |

| The file window | Ready parts |
|---|---|
| ![The file window](docs/Images/en_files.png) | ![Ready parts](docs/Images/en_parts.png) |

| Layers | On the Workbench |
|---|---|
| ![Layers](docs/Images/en_layers.png) | ![On the Workbench](docs/Images/en_desk.png) |

## Download

| System | Package | Needs |
|---|---|---|
| AmigaOS 3 | [PNGIconEditor.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor)) | 68020, AmigaOS 3.0, a screen with 15 bit colors or more |
| AmigaOS 4 | [PNGIconEditor_OS4.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_OS4.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_OS4)) | AmigaOS 4.1 |
| MorphOS | [PNGIconEditor_MorphOS.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_MorphOS.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_MorphOS)) | MorphOS 3 |

All versions are on the page [Releases](https://github.com/Sdursun/PNGIconEditor/releases).

To show PNG icons, Workbench on AmigaOS 3 needs an `icon.library` that supports them, e.g. the one of Peter Keunecke.

## Icon pack

**PNGIconPack** has 114 icons for the Workbench, drawn for this program: drawers, disks, programs, settings and files, each as a dual PNG icon and as a GlowIcon. It also has 40 icons that test how an `icon.library` shows transparency. The icons were made with the help of AI and may be used and changed in any way. See its [readme](aminet/PNGIconPack.readme).

Download: [PNGIconPack.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/iconpack-1.0/PNGIconPack.lha)

![PNGIconPack](screenshots/iconpack.png)

### OS32 Dreams

**OS32 Dreams** has 48 new 3D pictures for the icons of AmigaOS 3.2, each with a Normal and a Selected image, as dual PNG icons in 96 x 96 and 64 x 64 pixels. The Shell is a sea shell with a pearl, RAM a city of chips, and the Trashcan has a black hole inside. All pictures are new, made with the help of AI, and may be used and changed in any way. See its [readme](aminet/OS32Dreams.readme).

Download: [OS32Dreams.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/os32dreams-1.0/OS32Dreams.lha)

![OS32 Dreams](screenshots/os32dreams.png)

## Documentation

- Manual: [English](docs/manual_en.md), [Türkçe](docs/manual_tr.md), [Deutsch](docs/manual_de.md), [Español](docs/manual_es.md)
- Readme files of the packages: [AmigaOS 3](aminet/PNGIconEditor.readme), [AmigaOS 4](aminet/PNGIconEditor_OS4.readme), [MorphOS](aminet/PNGIconEditor_MorphOS.readme), [PNGIconPack](aminet/PNGIconPack.readme), [OS32Dreams](aminet/OS32Dreams.readme)

This repository has the documentation and the pictures. It does not contain the source code.

(c) 2026 Serkan Dursun. The program comes without any warranty. The licenses of the parts it uses are in the [manual](docs/manual_en.md#licenses).
