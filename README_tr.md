# PNGIconEditor

[English](README.md) | **Türkçe** | [Deutsch](README_de.md)

AmigaOS 3, AmigaOS 4 ve MorphOS için ikon düzenleyici.

Workbench'te bir ikonun iki resmi vardır: biri normalde, diğeri ikon seçiliyken görünür. PNGIconEditor ikisini yan yana çizer ve tek dosyada kaydeder: 24 bit renkli ve saydam **ikili PNG ikon**, **GlowIcon** ya da **SmartIcon** olarak.

![Ana pencere](screenshots/amigaos3_tr.png)

## Özellikler

- 1 ile 256 piksel arası tuval, başlamak için hazır çizimler
- Kalem, yumuşak fırça, sprey, doldurma, çizgi, eğri, şekiller, renk geçişleri, yazı, ayna
- Renk ve alfa kanalını birlikte ya da ayrı ayrı çizme, sayıyla yumuşak kenar
- Çerçeve, kement ya da sihirli değnekle seçim; serbestçe ölçekleme ve döndürme
- Seçili resmi tek tıkla üretme: Parıltı, Koyu Parıltı, Koyulaştır, Aydınlat ve diğerleri
- 28 hazır parça, gölge, kontur, renk ayarları
- PNG ve ikili PNG ikonları, AmigaOS 4 ikonlarını, SmartIcon, GlowIcon, NewIcon ve daha eskilerini açar
- Datatype'ı olan her resim biçimini içe aktarır
- İkonları resimleriyle gösteren kendi dosya penceresi
- Var olan bir ikona yeni resim koyar, araç türleri korunur
- ARexx kapısı
- Türkçe, İngilizce ve Almanca; katalogla başka diller eklenebilir

## Ekran görüntüleri

| AmigaOS 4 | MorphOS |
|---|---|
| ![AmigaOS 4](screenshots/amigaos4.png) | ![MorphOS](screenshots/morphos.png) |

| Dosya penceresi | Hazır parçalar |
|---|---|
| ![Dosya penceresi](docs/Images/tr_files.png) | ![Hazır parçalar](docs/Images/tr_parts.png) |

## İndirme

| Sistem | Paket | Gerekenler |
|---|---|---|
| AmigaOS 3 | [PNGIconEditor.lha](https://aminet.net/package/gfx/edit/PNGIconEditor) (Aminet) | 68020, AmigaOS 3.0, en az 15 bit renkli ekran |
| AmigaOS 4 | [PNGIconEditor_OS4.lha](https://aminet.net/package/gfx/edit/PNGIconEditor_OS4) (Aminet) | AmigaOS 4.1 |
| MorphOS | [PNGIconEditor_MorphOS.lha](https://aminet.net/package/gfx/edit/PNGIconEditor_MorphOS) (Aminet) | MorphOS 3 |

AmigaOS 3'te Workbench'in PNG ikonları göstermesi için bunu destekleyen bir `icon.library` gerekir, örneğin Peter Keunecke'ninki.

## İkon paketi

**PNGIconPack** içinde Workbench için 114 ikon var: çekmeceler, diskler, programlar, ayarlar ve dosyalar. Her biri hem ikili PNG hem GlowIcon olarak bulunur. Ayrıca bir `icon.library`'nin saydamlığı nasıl gösterdiğini sınayan 40 ikon içerir. İkonlar yapay zeka yardımıyla yapıldı, istendiği gibi kullanılabilir ve değiştirilebilir. Ayrıntılar [readme](aminet/PNGIconPack.readme) dosyasında (İngilizce).

![PNGIconPack](screenshots/iconpack.png)

## Belgeler

- Kılavuz: [English](docs/manual_en.md), [Türkçe](docs/manual_tr.md), [Deutsch](docs/manual_de.md)
- Paketlerin readme dosyaları: [AmigaOS 3](aminet/PNGIconEditor.readme), [AmigaOS 4](aminet/PNGIconEditor_OS4.readme), [MorphOS](aminet/PNGIconEditor_MorphOS.readme), [PNGIconPack](aminet/PNGIconPack.readme)

Bu depoda belgeler ve resimler var, kaynak kod yok.

(c) 2026 Serkan Dursun. Program hiçbir garanti vermez. Kullandığı parçaların lisansları [kılavuzda](docs/manual_tr.md#lisanslar) yazılıdır.
