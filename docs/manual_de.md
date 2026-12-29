# PNGIconEditor 1.11

Editor für Dual-PNG-Icons, für AmigaOS 3. (c) 2026 Serkan Dursun

Auf der Workbench hat ein Icon zwei Bilder: eins für den normalen Zustand und eins, solange das Icon ausgewählt ist. PNGIconEditor zeichnet beide nebeneinander und speichert sie in einer Datei, einem **Dual-PNG-Icon** mit 24 Bit Farben und Transparenz. Im Programm heißen die beiden Bilder **Normal** und **Aktiv**.

![Das Fenster des Programms](Images/de_window.png)

Bildgröße und Werkzeuge sind links, die Zeichenfläche ist in der Mitte, Vorschau und Farben sind rechts und die beiden Zustände des Icons unten. Die letzte Zeile erklärt, was gerade unter dem Mauszeiger liegt: um zu erfahren, was ein Knopf tut, einfach darauf zeigen.

## Ein Icon erstellen

1. **Neu** anklicken (rechte Amiga-Taste N). Eine Größe wählen, dann auf die leere Fläche oder eine der fertigen Zeichnungen klicken.
2. Mit den Werkzeugen links den Zustand **Normal** zeichnen. **Rückgängig** nimmt jeden Schritt zurück.
3. Unten in der Zeile **Aktiv erzeugen** auf **Leuchten** klicken. Das aktive Bild entsteht aus dem normalen.
4. **Klicktest** zeigt, wie sich das Icon beim Anklicken ändert.
5. **Speichern** anklicken und einen Namen eingeben, zum Beispiel `RAM:Test.info`.

![Das Fenster Neues Icon](Images/de_new.png)

> Die fertigen Zeichnungen haben schon ein aktives Bild. Die Schublade wählen, [ein Teil](#teile) daraufsetzen, und mit wenigen Klicks ist das Icon fertig.

## Zeichenfläche

Beide Zustände sind immer gleich groß, 1 bis 256 Pixel. Auf der Workbench sind 46 bis 64 Pixel üblich, oft 46 × 46.

- Die Knöpfe und die Liste links ändern die Größe. Ist schon etwas gezeichnet, fragt das Programm: **weich** oder **hart skalieren** oder **zuschneiden**.
- Das Mausrad, `+` und `-` zoomen. Die mittlere Maustaste bewegt die Ansicht. `F` passt die Zeichenfläche in das Fenster ein.
- `F10` oder **Fokus** lässt nur die Zeichenfläche übrig.
- Die Titelleiste zeigt den ganzen Pfad des Icons und ein `*`, wenn Änderungen noch nicht gespeichert sind. Die Zeile ganz unten zeigt die Größe, den Zoom und wie viele Farben der Zustand auf der Zeichenfläche hat.
- **Protokoll** (`Y`) zeigt alle Schritte als kleine Bilder. Ein Klick geht zu einem zurück oder wieder vor: bis zum nächsten Zeichnen geht nichts verloren.

![Das Fenster Protokoll](Images/de_history.png)
- Das Schachbrettmuster zeigt durchsichtige Stellen; es wird nicht gespeichert.

## Werkzeuge

![Das Feld Werkzeuge](Images/de_tools.png)

Das Feld unter den Werkzeugen enthält die Optionen des gewählten Werkzeugs.

| Werkzeug | Taste | Was es tut |
|---|---|---|
| Stift | `B` | Zeichnet Pixel. Seine Größe steht in den Optionen |
| Pinsel | `P` | Zeichnet mit weichen Kanten. Die Weichheit ist einstellbar |
| Radierer | `E` | Macht Pixel durchsichtig |
| Spray | `A` | Sprüht, solange die Taste gedrückt ist |
| Pipette | `I` | Nimmt eine Farbe von der Zeichenfläche auf. Die rechte Maustaste kann das mit jedem Werkzeug |
| Füllen | `G` | Füllt verbundene Pixel einer Farbe |
| Linie | `L` | Mit Shift in Schritten von 45 Grad |
| Kurve | `C` | Eine Linie ziehen, dann noch einmal ziehen, um sie zu biegen |
| Rechteck, Rundeck | `R` `K` | Mit Shift ein Quadrat. Rundeck hat runde Ecken |
| Ellipse | `O` | Mit Shift ein Kreis |
| Verlauf | `D` | Von der ersten Farbe zur zweiten. Mit **Rund, von der Mitte aus** in Kreisen |
| Auswahl, Lasso, Zauberstab | `M` `Q` `W` | Machen eine [Auswahl](#auswahl) |
| Bewegen | `V` | Bewegt das ganze Bild dieses Zustands |
| Text | `T` | Schreibt [Text](#text) |

**Spiegeln H** und **Spiegeln V** zeichnen die andere Hälfte mit, bei einem symmetrischen Icon ist das die halbe Arbeit. **Gefüllt** füllt Rechtecke und Ellipsen.

## Farben

![Das Feld Farben](Images/de_colors.png)

- Mit der linken Farbe wird gezeichnet, die rechte ist die zweite Farbe. Ein Klick auf die rechte tauscht beide (`X`), ein Klick auf die linke mischt eine neue Farbe.
- **A** ist die Deckkraft: 255 ist deckend, 0 durchsichtig.
- **Ziel** legt fest, was die Werkzeuge ändern: **Beides**, nur die **Farbe** oder nur die Deckkraft (**Alpha**). `J` wechselt zwischen ihnen, siehe [Alpha](#alpha).
- In das Feld lässt sich auch ein Wert wie `#306082` eintippen.
- **Ersetzen** macht im Bild aus der zweiten Farbe die erste.
- **Icon** macht die Palette aus den Farben des Icons. **Laden** liest Paletten in den Formaten `.hex` (Lospec) und `.gpl` (GIMP).
- **Eigene...** (rechte Amiga-Taste M) mischt eine Farbe. Die Reihe darunter zeigt, was zu ihr passt: dunklere und hellere Töne, die Nachbarn im Farbkreis, die beiden im Abstand von einem Drittel und die Gegenfarbe. Ein Klick übernimmt eine, **Alle dazu** legt sie in die Palette, ein Klick auf **Alt** geht zurück.

![Das Fenster Eigene Farbe](Images/de_mixer.png)

## Alpha

Die Deckkraft eines Pixels ist sein Alphawert. Mit **Ziel** im Feld Farben lässt er sich für sich allein zeichnen:

- **Alpha:** Die Werkzeuge setzen die Deckkraft auf den Wert **A** der ersten Farbe; die Farben im Bild bleiben. Mit A auf 128 macht der Pinsel zum Beispiel einen Schatten schwächer. **Verlauf** blendet das Bild aus, wenn die zweite Farbe ein anderes A hat.
- **Farbe:** Die Werkzeuge ändern die Farbe, weiche Kanten bleiben weich.
- In beiden Fällen bleiben leere Stellen leer.
- Mit **Alpha** verbirgt der Radierer die Pixel nur. Sie behalten ihre Farbe und kommen zurück, wenn dort mit einem höheren A gezeichnet wird. Das gilt, bis das Icon geschlossen wird: verborgene Farben werden nicht gespeichert.
- **Ersetzen** findet die zweite Farbe dann mit jeder Deckkraft.

![Das Fenster Deckkraft](Images/de_opacity.png)

**Deckkraft** (im unteren Feld und im Menü Bild) ändert die Auswahl, ohne Auswahl das ganze Bild:

- **Deckkraft %** macht es schwächer oder stärker: 50 ist halb so deckend, 200 doppelt.
- **Rand weich** lässt die Kanten über so viele Pixel nach innen auslaufen.
- **Erst harte Kanten** macht jedes Pixel deckend oder unsichtbar. Zusammen mit **Rand weich** werden alle Kanten gleich weich.

**Alpha exportieren** im Menü Projekt schreibt die Deckkraft des aktuellen Zustands als graues PNG: Weiß ist deckend, Schwarz durchsichtig. Das Bild lässt sich in einem anderen Programm ändern und mit **Alpha importieren** laden. Dafür taugt jedes Bild, seine Helligkeit wird zur Deckkraft; es wird auf die Zeichenfläche skaliert. Leere Stellen bleiben leer.

**Alpha zeigen** (`H`) zeigt die Deckkraft als Grau: Weiß ist deckend, Schwarz durchsichtig. Bewegen, Einfügen, Text, Teile und die Effekte arbeiten immer mit beidem.

## Auswahl

**Auswahl** zieht einen Rahmen, **Lasso** nimmt den umfahrenen Bereich, **Zauberstab** die angeklickte Farbe. Die **Toleranz** des Zauberstabs sagt, wie stark die Farbe abweichen darf.

- Shift fügt zur Auswahl hinzu, Ctrl nimmt weg.
- Ziehen innerhalb der Auswahl bewegt sie; die Pfeiltasten bewegen sie um ein Pixel.
- Kopieren, Schneiden, Einfügen, Spiegeln, Drehen, Farbe und Schatten / Kontur ändern die Auswahl, ohne Auswahl das ganze Bild.
- Esc hebt die Auswahl auf.
- **Zentrieren** setzt die Zeichnung oder die Auswahl in die Mitte der Zeichenfläche. **Ausrichten** im Menü Bearbeiten setzt sie auch an einen Rand. Leere Pixel rund um die Zeichnung zählen nicht.

![Die Griffe einer Auswahl](Images/de_handles.png)

Mit dem Werkzeug **Auswahl** hat sie Griffe. Die weißen skalieren sie, mit Shift bleibt die Form erhalten. Der gelbe dreht sie, mit Shift in Schritten von 15 Grad. Das Bild entsteht immer aus den ursprünglichen Pixeln und bleibt deshalb beim Ausprobieren scharf.

**Drehen / Skalieren** (rechte Amiga-Taste U) macht dasselbe mit Zahlen:

![Das Fenster Drehen / Skalieren](Images/de_turn.png)

## Teile

![Das Fenster Teile](Images/de_parts.png)

**Teile** (rechte Amiga-Taste B) zeigt 28 kleine Bilder für das Icon: Pfeile, Zeichen, Symbole. Das angeklickte erscheint als Auswahl; an seinen Platz ziehen und mit den Griffen skalieren.

- **Größe %** ist die Größe im Verhältnis zur Zeichenfläche.
- Mit **In den Tönen der ersten Farbe** bekommt das Teil die gewählte Farbe.
- **Auswahl als Teil speichern** fügt eigene hinzu. Auch jedes PNG in der Schublade `Parts` steht in der Liste.

> Ein Teil kommt nur in den offenen Zustand. Soll es in beiden sein, zuerst das normale Bild fertig machen und dann das aktive daraus erzeugen.

## Ebenen

![Das Feld Ebenen](Images/de_layers.png)

Mit Ebenen bleiben die Teile eines Icons getrennt: die Schublade, ein Zeichen darauf, sein Schatten, ein Text. Jeder Teil lässt sich später bewegen, ändern oder verbergen, ohne ein Loch in dem zu lassen, was darunter liegt. Das Feld liegt hinter dem Reiter **Ebenen** neben **Live-Vorschau**. Normal und Aktiv haben eigene Ebenen, jeweils bis zu 12.

- Ein Klick wählt eine Ebene: die Werkzeuge zeichnen nur dort, und Farbe, Schatten, Deckkraft und die anderen ändern nur diese Ebene.
- Ein zweiter Klick wählt ihren Inhalt aus. Er lässt sich dann ziehen oder mit den Griffen skalieren und drehen.
- Das Kästchen vor dem Namen verbirgt die Ebene und zeigt sie wieder.
- Die oberste Ebene der Liste liegt vorn. Die Knöpfe erzeugen eine neue Ebene (`N`), duplizieren und löschen sie, schieben sie nach oben und unten und verschmelzen sie mit der unteren.
- **Deckkraft** macht die ganze Ebene schwächer. Die Zeichnung selbst ändert sich nicht.
- Text, Teile, Eingefügtes und Schatten bekommen eine eigene Ebene. Das lässt sich im Menü **Ebene** abschalten. Dort sind auch **Umbenennen** und **Alle verschmelzen**.

> **Normal → Aktiv** kopiert auch die Ebenen. Ein Effekt macht das aktive Bild aus allen sichtbaren Ebenen und legt es auf eine einzige.

Eine Icon-Datei hat keine Ebenen, nur das fertige Bild. Wird eine Zeichnung mit Ebenen zum ersten Mal gespeichert, fragt das Programm:

- **Beide speichern** schreibt das Icon und daneben eine Arbeitsdatei: `Test.info` und `Test.pie`. Von da an schreibt **Speichern** beide.
- **Nur das Icon** schreibt das fertige Bild. Die Ebenen gehen verloren, wenn die Zeichnung geschlossen wird.

Beim Öffnen eines Icons mit Arbeitsdatei fragt das Programm, ob die Ebenen gewünscht sind. Zum Benutzen oder Weitergeben des Icons genügt die Datei `.info`.

> Wer die Ebenen verschmilzt und speichert, hat auch in der Arbeitsdatei nur noch eine Ebene.

## Normal und Aktiv

![Die beiden Zustände des Icons](Images/de_states.png)

- Die Knöpfe über der Zeichenfläche, Tab, `1` und `2` wechseln den Zustand.
- **Normal → Aktiv** und **Aktiv → Normal** kopieren ein Bild auf das andere, **Tauschen** vertauscht sie.
- **Anderen Zustand zeigen** lässt zum Vergleich das andere Bild durchscheinen.
- **Eigenes Fenster** öffnet die Vorschau in einem eigenen Fenster. Ein Klick darin zeigt das aktive Bild.

**Mehr...** zeigt alle Effekte mit ihrer Stärke und einer Vorschau:

![Das Fenster Aktiv erzeugen](Images/de_fx.png)

| Effekt | Ergebnis |
|---|---|
| Leuchten | Eine helle Linie um die Zeichnung |
| Dunkles Leuchten | Etwas dunkler, mit einer leuchtenden Linie: das übliche Aussehen eines ausgewählten Icons |
| Dunkler, Heller | Weniger oder mehr Licht |
| Negativ | Die entgegengesetzten Farben |
| Tönung | Das Bild in den Tönen einer Farbe |
| Kantenlicht | Licht an den inneren Kanten |
| Gedrückter Knopf | Kleiner und dunkler, wie gedrückt |
| Offene Schublade | Die Front klappt vor, dahinter steht Papier |
| GlowIcon | Dunkler, mit harten Ringen in Weiß, Gelb und Gold wie bei den Icons von AmigaOS 3.5 |

> Der Effekt ersetzt das aktive Bild. War es von Hand gezeichnet, bringt **Rückgängig** es zurück.

## Auf der Workbench

![Das Fenster Auf der Workbench](Images/de_desk.png)

**Auf der Workbench...** (`S`) zeigt, wie das Icon wirklich aussehen wird: neben Icons der Systemplatte und vor dem eigenen Hintergrundbild. So ist schon vor dem Speichern zu sehen, was jedes Format aus der Zeichnung macht.

- **Dual-PNG** hat alle Farben und weiche Kanten.
- **SmartIcon** und **GlowIcon** haben höchstens 256 Farben; ein GlowIcon hat harte Kanten.
- **Smart, 256 Farben** ist das SmartIcon auf einem Bildschirm oder mit einer icon.library ohne Transparenz: weiche Kanten werden grau.
- Ein Klick auf ein Icon zeigt den Zustand Aktiv. **Doppelt so groß** zeigt die Kanten besser.

**Auf der echten Workbench zeigen** verbirgt das Fenster und legt die Icons dort ab. Sie lassen sich anklicken und verschieben; ein Doppelklick auf eines holt das Programm zurück. Gespeichert werden sie nirgends.

## Text

![Das Fenster Text](Images/de_text.png)

Mit dem Werkzeug Text auf die Stelle der Zeichenfläche klicken, an der der Text beginnt. Er wird in Inter geschrieben oder in einer TrueType- oder OpenType-Schrift, die **Andere** auswählt. Der eingesetzte Text ist eine Auswahl: vor dem nächsten Klick lässt er sich ziehen oder mit Schatten und Kontur versehen. Für kleine Pixel-Icons **Weiche Kanten** ausschalten.

## Farbe, Schatten und Kontur

![Das Fenster Schatten / Kontur](Images/de_shadow.png)

- **Farbe** (rechte Amiga-Taste L): Farbton, Sättigung, Helligkeit und Kontrast.
- **Schatten / Kontur** (rechte Amiga-Taste W): ein weicher Schatten hinter der Zeichnung oder eine Linie um sie herum.

Gibt es eine Auswahl, ändern sie nur diese. Mit **Beide Zustände** ändern sich das normale und das aktive Bild zusammen.

## Öffnen und importieren

**Öffnen** lädt PNG-Bilder, Dual-PNG-Icons, die Icons von AmigaOS 4 und auch ältere Icons (NewIcons, OS 3.5, 4 und 8 Farben). SmartIcons, die Icons der `icon.library` von Peter Keunecke, behalten ihre halb durchsichtigen Farben. Icons über 256 x 256 Pixel werden verkleinert, das Programm fragt vorher. **Zuletzt geöffnet** im Menü Projekt enthält die letzten acht Dateien.

Zum Wählen einer Datei hat das Programm ein eigenes Fenster. Es erscheint bei allem, was geladen oder gespeichert wird:

![Das Fenster zum Öffnen einer Datei](Images/de_files.png)

- **Links** sind die Laufwerke. Die Linie unter einem Namen zeigt, wie voll das Laufwerk ist.
- **Rechts** sind die Dateien, anfangs mit großen Symbolen. Es gibt auch eine Liste mit Größe und Datum und eine Ansicht mit kleinen Symbolen: die drei Knöpfe rechts oben oder rechte Amiga-Taste mit `1`, `2`, `3`. Das Fenster merkt sich die Wahl. Icons und PNG-Bilder zeigen ihren Inhalt.
- **Oben** sind Zurück, Übergeordnete Schublade, der Pfad und Neue Schublade. Dort lässt sich jeder Pfad eintippen, auch mit einem Assign wie `FONTS:`.
- In der Liste sortiert ein Klick auf Name, Größe oder Datum die Dateien, ein zweiter Klick dreht die Reihenfolge um.
- Ein Doppelklick öffnet eine Schublade oder Datei. Die Pfeiltasten wählen, Return öffnet, Backspace im leeren Namen geht zur übergeordneten Schublade, Esc bricht ab.

**Import** lädt jedes Bild, für das es ein Datatype gibt (ILBM, GIF, JPEG...):

![Das Fenster Bild importieren](Images/de_import.png)

1. Hat das Bild keine Transparenz, in der Vorschau auf den Hintergrund klicken: diese Farbe wird durchsichtig.
2. Bleiben bei einem JPEG Flecken am Rand, die **Toleranz** erhöhen.
3. Mit **Nur vom Rand nach innen** bleibt dieselbe Farbe innerhalb der Zeichnung erhalten.
4. Mit **Skalieren**, **Fläche anpassen** oder **Neues Icon** abschließen.

Icons und Bilder lassen sich auch auf das Fenster ziehen, wenn das Programm auf der Workbench läuft.

## Speichern

**Speichern** schreibt ein Dual-PNG-Icon, ein GlowIcon oder ein SmartIcon, je nach Einstellung. Bevor es ein Icon in einem anderen Format ersetzt, fragt es.

Ein **GlowIcon** ist das Icon von AmigaOS 3.5 und neuer. Es ist auch ohne Unterstützung für PNG-Icons und auf anderen Systemen zu sehen. Gewählt wird es in den Einstellungen unter Speichern:

![Die Einstellungen, Speichern, mit SmartIcon](Images/de_general.png)

- Ein Pixel ist da oder nicht: Pixel mit einer Deckkraft ab 128 werden deckend, die anderen verschwinden. Weiche Kanten und Schatten werden hart.
- Jedes Bild hat bis zu 256 Farben, eine davon ist die durchsichtige. Für Bildschirme mit wenigen Farben unter **Farben** weniger wählen.
- **Verläufe mit einem feinen Muster glätten** mischt benachbarte Farben, wenn ein Bild zu viele hat. Das verdeckt die Stufen in weichen Verläufen. Einfarbige Flächen bleiben sauber.

Ein **SmartIcon** ist ein GlowIcon, dessen Kanten und Schatten weich bleiben können: neben deckenden Pixeln hat es zwei halb durchsichtige Stufen mit 38 % und 63 % Deckkraft.

- Es lädt schneller als ein PNG-Icon und braucht weniger Speicher.
- Es braucht die `icon.library` 46.4 oder neuer von Peter Keunecke. Andere zeigen die halb durchsichtigen Pixel deckend und gräulich.
- Die halb durchsichtigen Farben sind grob abgestuft: 27 mit 38 % und 216 mit 63 % Deckkraft. Sie zählen zu den Farben des Bildes.
- In den Einstellungen legen drei Regler fest, ab welcher Deckkraft ein Pixel 38 %, 63 % oder ganz deckend wird. **icon.library** wählt die Bereiche, die diese Library selbst benutzt. Sie lassen sich nicht so einstellen, dass ein Icon sich beim Öffnen und erneuten Speichern ändert.

Die **Live-Vorschau** und ihr eigenes Fenster zeigen die Bilder so, wie sie im gewählten Format aussehen, eine halbe Sekunde nach der letzten Änderung. Der Name des Formats steht unter den Bildern. Die Fläche und die Bilder unten bleiben in voller Qualität.

Das Bild im Programm bleibt, wie es war: um die weichen Kanten zu behalten, es auch als Dual-PNG-Icon speichern.

![Das Fenster Icon-Info](Images/de_info.png)

Der Typ wird rechts im Feld **Icon-Info** gewählt. Standardprogramm (**Öffnen mit**), Stack und Merkmale (Tool Types) stehen im Fenster **Merkmale / Stack**. Das alles bleibt erhalten, wenn ein Icon geöffnet und wieder gespeichert wird.

- **Bilder in ein Icon einsetzen** (Menü Projekt) schreibt die beiden Bilder in ein anderes, vorhandenes Icon. Sein Typ, Standardprogramm, Stack, seine Merkmale und Position bleiben. So bekommt ein Programm am sichersten ein neues Icon.
- **PNG-Export** schreibt nur den aktuellen Zustand als PNG-Bild.
- Mit einem Schalter in den Einstellungen bleibt das alte Icon mit dem Zusatz `.bak` im Namen erhalten.

## Einstellungen

![Das Fenster Einstellungen](Images/de_settings.png)

Rechte Amiga-Taste P oder das Menü Einstellungen.

- **Anzeige:** ein Fenster auf der Workbench oder ein eigener Schirm im gewählten Modus. Ein neuer Schirm geht nach 15 Sekunden zurück, wenn er nicht bestätigt wird. Auch Schrift, Schriftgröße und Farben der Oberfläche stehen hier. Unter AmigaOS 3 haben auch die Fensterrahmen diese Farben; ohne das Häkchen sind es die des Systems.
- **Fläche:** Schachbrettmuster, Rasterlinien, Stärke von Anderen Zustand zeigen, Aufgabe der rechten Maustaste.
- **Speichern:** das Format der gespeicherten Icons mit Farben und Deckkraft, und Sicherungen.
- **Allgemein:** Größe und Typ eines neuen Icons, Schritte zurück, Sprache und das Merken der Einstellungen.

Die Einstellungen stehen in der Datei `PNGIconEditor.prefs` neben dem Programm.

Die Sprache ist Englisch, Türkisch oder Deutsch. **System** nimmt die aus den Voreinstellungen Locale, das kann auch Spanisch sein: sein Katalog und die Anleitung sind dabei. Weitere Sprachen lassen sich ergänzen, siehe `ReadMe` in der Schublade `Catalogs`.

## Als Icon ablegen

Rechte Amiga-Taste J oder **Als Icon ablegen** im Menü Projekt macht aus dem Programm ein Icon auf der Workbench, damit Platz für andere Fenster ist. Ein Doppelklick darauf holt es mit der Zeichnung und allen Rückgängig-Schritten zurück. Eine Datei, die darauf gezogen wird, wird geöffnet. Ein eigener Schirm ist so lange geschlossen. Unter AmigaOS 3 hat auch die Titelleiste einen Knopf dafür.

## Tasten

Die Tasten der Werkzeuge stehen in der Tabelle unter [Werkzeuge](#werkzeuge).

| Taste | Was sie tut |
|---|---|
| Tab, `1`, `2` | Normal und Aktiv |
| `+` `-` oder Mausrad | Zoom |
| `F` | In das Fenster einpassen |
| `#` | Pixelraster |
| `H` | Alpha zeigen |
| `S` | Auf der Workbench |
| `Y` | Protokoll |
| `N` | Neue Ebene |
| `J` | Auf beides, nur Farbe, nur Alpha zeichnen |
| `[` `]` | Pinsel kleiner, größer |
| `X` | Die beiden Farben tauschen |
| `U` | Gefüllte Formen |
| `F10` | Nur Zeichenfläche |
| Pfeiltasten | Auswahl um ein Pixel bewegen |
| Del, Esc | Löschen, Auswahl aufheben |

Mit der rechten Amiga-Taste oder Ctrl:

| Taste | Was sie tut |
|---|---|
| `N` `O` `S` | Neu, Öffnen, Speichern. Ctrl Shift S: Speichern als |
| `Z` `Y` | Rückgängig, Wiederholen |
| `X` `C` `V` | Schneiden, Kopieren, Einfügen |
| `A` `D` | Alles, nichts auswählen |
| `I` `E` | Import, Export |
| `F` `R` | Icon-Info, Größe |
| `L` `W` `U` | Farbe, Schatten / Kontur, Drehen / Skalieren |
| `B` `T` | Teil einfügen, Klicktest |
| `M` `P` | Farbe mischen, Einstellungen |
| `H` `K` `G` | Hilfe, Tastaturkürzel, dieses Handbuch |
| `J` | Als Icon ablegen |
| `Q` | Beenden |

In diesem Handbuch blättern die Pfeiltasten und das Mausrad, die Leertaste geht eine Seite weiter, Esc schließt es.

## ARexx

Der Port heißt `PNGICONEDITOR` (`PNGICONEDITOR.1` beim zweiten Exemplar). `Badge.rexx` in der Schublade `Rexx` ist ein Beispiel: es setzt ein Teil in die Ecke eines Icons. Das Programm starten, dann in einer Shell:

```
rx Badge.rexx SYS:Tools/Calculator.info Star RAM:Calculator.info
```

Koordinaten beginnen mit 0,0 in der linken oberen Ecke. Werte in Klammern dürfen fehlen.

| Befehl | Was er tut |
|---|---|
| `NEW [Größe] [Typ]` | Typ: EMPTY, DISK, DRAWER, TOOL, PROJECT, TRASHCAN |
| `OPEN Datei` | Öffnet ein Icon |
| `SAVE [Format]`, `SAVEAS Datei.info [Format]` | Speichert es. Format: PNG, GLOWICON oder SMARTICON, die letzten beiden mit bis zu 16 bis 256 Farben, z. B. `GLOWICON 64`; sonst das aus den Einstellungen |
| `EXPORT Datei [ALPHA]` | Schreibt den aktuellen Zustand als PNG oder seine Deckkraft als Grau |
| `IMPORT Datei [SCALE\|CANVAS\|NEW\|ALPHA]` | Lädt ein Bild; ALPHA: nur seine Helligkeit, als Deckkraft |
| `APPLY Datei [Format]` | Setzt die Bilder in ein anderes Icon ein |
| `STATE NORMAL\|SELECTED` | Wechselt den Zustand (SELECTED ist Aktiv) |
| `COPYSTATE NORMAL\|SELECTED` | Kopiert diesen Zustand auf den anderen |
| `SWAP` | Vertauscht die beiden Bilder |
| `SIZE Breite Höhe [SMOOTH\|SHARP\|CROP]` | Größe der Zeichenfläche |
| `EFFECT Name [Stärke]` | GLOW, DARKEN, BRIGHTEN, NEGATIVE, TINT, EDGELIGHT, PRESSED, OPENDRAWER, GLOWICON, DARKGLOW; Stärke 1 bis 100. Danach ist der Zustand Aktiv offen |
| `COLOR rrggbb[aa]`, `COLOR2 ...` | Erste und zweite Farbe |
| `BRUSH Größe`, `FILLED 0\|1`, `CORNER Radius` | Optionen der Werkzeuge |
| `DRAWON BOTH\|COLOR\|ALPHA` | Was die Werkzeuge ändern |
| `PIXEL x y`, `DOT x y`, `SPRAY x y`, `FILL x y` | Zeichnen an einer Stelle |
| `LINE x0 y0 x1 y1` | RECT, ROUNDRECT, ELLIPSE, GRADIENT ebenso |
| `CURVE x0 y0 x1 y1 x y` | Ihre Mitte geht durch x y |
| `TEXT x y Höhe "Text"` | Schreibt Text |
| `GETPIXEL x y` | Liefert die Farbe |
| `SELECT x y Breite Höhe`, `SELECT ALL\|NONE`, `WAND x y` | Auswählen |
| `MOVE x y`, `CUT`, `COPY`, `PASTE`, `CLEAR` | Arbeiten mit der Auswahl |
| `FLIP H\|V`, `ROTATE Grad [Breite%] [Höhe%]` | Spiegeln, drehen, skalieren |
| `ALIGN LEFT\|CENTER\|RIGHT TOP\|MIDDLE\|BOTTOM` | Richtet die Zeichnung oder die Auswahl aus; ein Wort oder beide |
| `ADJUST Farbton [Sättigung] [Helligkeit] [Kontrast]` | Ändert die Farben |
| `OPACITY Prozent [weicher Rand] [HARD]` | Ändert die Deckkraft, 0 bis 200 Prozent; weicher Rand 0 bis 16 |
| `SHADOW` | Mit den Werten des Fensters Schatten / Kontur |
| `PART Name [Größe]` | Ein Bild aus der Schublade Parts |
| `LAYER ...` | Arbeitet mit den Ebenen: `NEW [Name]`, `COPY`, `DELETE`, `UP`, `DOWN`, `MERGE`, `FLATTEN`, `NAME Name`, `OPACITY Prozent`; `SELECT`, `SHOW`, `HIDE` mit einer Nummer, 1 ist die unterste. `KEEP`: beim Speichern entsteht auch die Arbeitsdatei. Ein Skript bekommt eine neue Ebene nur mit `LAYER NEW` |
| `UNDO`, `REDO`, `TOFRONT`, `QUIT` | |
| `ICONIFY` | Legt das Fenster als Icon ab, jeder andere Befehl holt es zurück |
| `GET Wert` | VERSION, FILE, WIDTH, HEIGHT, STATE, CHANGED, TYPE, STACK, DEFTOOL, TOOLTYPES, COLOR, COLOR2, BRUSH, SELECTION, LAYERS, LAYER, ERROR |
| `SET TYPE\|STACK\|DEFTOOL\|TOOLTYPES Wert` | Zeilen der Merkmale werden durch `'0A'x` getrennt |

RC ist 0, oder 5, wenn es nichts zu liefern gibt, 10, wenn der Befehl misslang, 20, wenn er unbekannt ist. `GET ERROR` nennt den Grund. Befehle fragen nie nach: um eine Datei zu ersetzen oder Änderungen zu verwerfen, `FORCE` an das Ende des Befehls setzen.

## Installation

Was es braucht:

- 68020 oder besser, AmigaOS 3.0 oder neuer
- einen Bildschirm mit 15 Bit Farben oder mehr (CyberGraphX oder Picasso96)
- `freetype2.library` 2, liegt in der Schublade Libs bei
- um die Icons auf der Workbench zu sehen, eine `icon.library`, die PNG-Icons unterstützt, z. B. die von Peter Keunecke
- für andere Bildformate `picture.datatype` 43 und das Datatype des Formats

Das Icon **Install** starten. Es kopiert das Programm in eine gewählte Schublade, und die `freetype2.library` nach `LIBS:`, falls die vorhandene älter ist.

Von Hand: die Schublade PNGIconEditor irgendwohin kopieren; `Fonts`, `Parts`, `Images` und `Catalogs` müssen neben dem Programm bleiben. `Libs/freetype2.library` nach `LIBS:` kopieren, falls Version 2 noch fehlt. `freetype2.library.060` ist die Fassung für den 68060 und wird als `freetype2.library` kopiert.

Zum Entfernen die Schublade des Programms löschen. Die `freetype2.library` wird vielleicht auch von anderen Programmen benutzt.

## Wenn etwas nicht stimmt

- **Die Workbench zeigt das Icon nicht:** sie braucht eine `icon.library`, die PNG-Icons unterstützt, siehe [Installation](#installation). Oder das Icon als GlowIcon speichern, siehe [Speichern](#speichern). Ein Icon über 256 x 256 Pixel zeigt nicht jede `icon.library`: im Programm öffnen, dabei wird es kleiner, und speichern.
- **Das Programm verlangt 15 Bit Farben:** für die Workbench in den Voreinstellungen ScreenMode einen Modus mit 16, 24 oder 32 Bit wählen.
- **Der eigene Schirm ist nicht zu sehen, oder die Einstellungen sind durcheinander:** das Programm beenden und die Datei `PNGIconEditor.prefs` löschen.
- **Alt nimmt nichts von der Auswahl weg:** vielleicht fängt ClickToFront diesen Klick ab. Ctrl benutzen.
- **Um ein JPEG bleiben Flecken:** im Importfenster die Toleranz erhöhen.
- **Ein auf das Fenster gezogenes Icon öffnet nicht:** das geht nur, solange das Programm auf dem Schirm der Workbench läuft.

## Lizenzen

Die vollständigen Texte sind in der Schublade Licenses.

- Schrift Inter: SIL Open Font License 1.1, (c) The Inter Project Authors.
- freetype2.library: MIT License, (c) 2026 Serkan Dursun. Portions of this software are copyright (C) 2026 The FreeType Project (www.freetype.org). All rights reserved.
- libpng: PNG Reference Library License. zlib: zlib License.

Das Programm kommt ohne jede Gewähr. Kopien der Icons aufheben.
