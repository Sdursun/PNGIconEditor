# PNGIconEditor

[English](README.md) | [Türkçe](README_tr.md) | **Deutsch** | [Español](README_es.md)

Ein Icon-Editor für AmigaOS 3, AmigaOS 4 und MorphOS.

Auf der Workbench hat ein Icon zwei Bilder: eines wird normal gezeigt, das andere, solange das Icon ausgewählt ist. PNGIconEditor zeichnet beide nebeneinander und speichert sie in einer Datei: als **Dual-PNG-Icon** mit 24 Bit Farbtiefe und Transparenz, als **GlowIcon** oder als **SmartIcon**.

![Das Hauptfenster](screenshots/amigaos3_de.png)

## Funktionen

- Bildgröße von 1 bis 256 Pixel, mit fertigen Zeichnungen für den Anfang
- Stift, weicher Pinsel, Spray, Füllen, Linie, Kurve, Formen, Verläufe, Text, Spiegeln
- Farbe und Alphakanal zusammen oder getrennt zeichnen, weiche Kanten nach Zahlen
- Auswahl als Rahmen, mit Lasso oder Zauberstab; frei skalieren und drehen
- Das aktive Bild mit einem Klick: Leuchten, Dunkles Leuchten, Dunkler, Heller und mehr
- Bis zu 12 Ebenen je Bild, gespeichert in einer Arbeitsdatei neben dem Icon: Plakette, Schatten oder Text bleiben beweglich
- Alle Schritte als kleine Bilder, zu jedem kann man zurück
- Zeigt vor dem Speichern, wie das Icon in jedem Format auf der Workbench aussieht
- Lässt sich zu einem Icon auf der Workbench verkleinern
- Die Vorschau zeigt das Bild im Format, in dem es gespeichert wird; SmartIcons haben einstellbare Deckkraft-Bereiche und auf Wunsch glattere Verläufe
- 28 fertige Teile, Schatten, Kontur, Farbänderungen
- Öffnet PNG- und Dual-PNG-Icons, Icons von AmigaOS 4, SmartIcons, GlowIcons, NewIcons und ältere
- Importiert jedes Bildformat, für das es einen Datatype gibt
- Eigenes Dateifenster, das die Icons mit ihren Bildern zeigt
- Setzt neue Bilder in ein vorhandenes Icon ein, die Merkmale bleiben
- ARexx-Port
- Deutsch, Englisch, Türkisch und Spanisch; weitere Sprachen lassen sich mit einem Katalog ergänzen

## Bildschirmfotos

| AmigaOS 4 | MorphOS |
|---|---|
| ![AmigaOS 4](screenshots/amigaos4.png) | ![MorphOS](screenshots/morphos.png) |

| Das Dateifenster | Fertige Teile |
|---|---|
| ![Das Dateifenster](docs/Images/de_files.png) | ![Fertige Teile](docs/Images/de_parts.png) |

| Ebenen | Auf der Workbench |
|---|---|
| ![Ebenen](docs/Images/de_layers.png) | ![Auf der Workbench](docs/Images/de_desk.png) |

## Download

| System | Paket | Benötigt |
|---|---|---|
| AmigaOS 3 | [PNGIconEditor.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor)) | 68020, AmigaOS 3.0, ein Bildschirm mit mindestens 15 Bit Farbtiefe |
| AmigaOS 4 | [PNGIconEditor_OS4.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_OS4.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_OS4)) | AmigaOS 4.1 |
| MorphOS | [PNGIconEditor_MorphOS.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_MorphOS.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_MorphOS)) | MorphOS 3 |

Alle Versionen stehen auf der Seite [Releases](https://github.com/Sdursun/PNGIconEditor/releases).

Damit die Workbench unter AmigaOS 3 PNG-Icons zeigt, braucht sie eine `icon.library`, die das unterstützt, z. B. die von Peter Keunecke.

## Icon-Paket

**PNGIconPack** enthält 114 Icons für die Workbench: Schubladen, Laufwerke, Programme, Einstellungen und Dateien, jedes als Dual-PNG-Icon und als GlowIcon. Dazu kommen 40 Icons, die testen, wie eine `icon.library` Transparenz darstellt. Die Icons wurden mit Hilfe von KI erstellt und dürfen beliebig benutzt und verändert werden. Mehr steht in der [Readme-Datei](aminet/PNGIconPack.readme) (englisch).

Download: [PNGIconPack.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/iconpack-1.0/PNGIconPack.lha)

![PNGIconPack](screenshots/iconpack.png)

### OS32 Dreams

**OS32 Dreams** enthält 48 neue 3D-Bilder für die Icons von AmigaOS 3.2, jedes mit einem normalen und einem ausgewählten Bild, als Dual-PNG-Icons in 96 x 96 und 64 x 64 Pixeln. Die Shell ist eine Muschel mit Perle, das RAM eine Stadt aus Chips, und im Papierkorb steckt ein schwarzes Loch. Alle Bilder sind neu, wurden mit Hilfe von KI erstellt und dürfen beliebig benutzt und verändert werden. Mehr steht in der [Readme-Datei](aminet/OS32Dreams.readme) (englisch).

Download: [OS32Dreams.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/os32dreams-1.0/OS32Dreams.lha)

![OS32 Dreams](screenshots/os32dreams.png)

## Dokumentation

- Anleitung: [English](docs/manual_en.md), [Türkçe](docs/manual_tr.md), [Deutsch](docs/manual_de.md), [Español](docs/manual_es.md)
- Readme-Dateien der Pakete: [AmigaOS 3](aminet/PNGIconEditor.readme), [AmigaOS 4](aminet/PNGIconEditor_OS4.readme), [MorphOS](aminet/PNGIconEditor_MorphOS.readme), [PNGIconPack](aminet/PNGIconPack.readme), [OS32Dreams](aminet/OS32Dreams.readme)

Dieses Repository enthält die Dokumentation und die Bilder, nicht den Quellcode.

(c) 2026 Serkan Dursun. Das Programm wird ohne jede Gewährleistung bereitgestellt. Die Lizenzen der benutzten Teile stehen in der [Anleitung](docs/manual_de.md#lizenzen).
