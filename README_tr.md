# PNGIconEditor

[English](README.md) | **Türkçe** | [Deutsch](README_de.md) | [Español](README_es.md)

AmigaOS 3, AmigaOS 4 ve MorphOS için ikon düzenleyici.

Workbench'te bir ikonun iki resmi vardır: biri normalde, diğeri ikon seçiliyken görünür. PNGIconEditor ikisini yan yana çizer ve tek dosyada kaydeder: 24 bit renkli ve saydam **ikili PNG ikon**, **GlowIcon** ya da **SmartIcon** olarak.

![Ana pencere](screenshots/amigaos3_tr.png)

## Özellikler

- 1 ile 256 piksel arası tuval, başlamak için hazır çizimler
- Kalem, yumuşak fırça, sprey, doldurma, çizgi, eğri, şekiller, renk geçişleri, yazı, ayna
- Renk ve alfa kanalını birlikte ya da ayrı ayrı çizme, sayıyla yumuşak kenar
- Çerçeve, kement ya da sihirli değnekle seçim; serbestçe ölçekleme ve döndürme
- Seçili resmi tek tıkla üretme: Parıltı, Koyu Parıltı, Koyulaştır, Aydınlat ve diğerleri
- Her resim için 12 katmana kadar; katmanlar ikonun yanındaki çalışma dosyasında durur, rozet, gölge ya da yazı sonradan taşınabilir
- Bütün adımlar küçük resim olarak görünür, istenen adıma dönülür
- İkonun her biçimde Workbench'te nasıl duracağını kaydetmeden gösterir
- Workbench'te simge durumuna küçülür
- Önizleme, resmi kaydedileceği biçimde gösterir; SmartIcon için opaklık aralıkları ayarlanabilir, istenirse renk geçişleri yumuşatılır
- 28 hazır parça, gölge, kontur, renk ayarları
- PNG ve ikili PNG ikonları, AmigaOS 4 ikonlarını, SmartIcon, GlowIcon, NewIcon ve daha eskilerini açar
- Datatype'ı olan her resim biçimini içe aktarır
- İkonları resimleriyle gösteren kendi dosya penceresi
- Var olan bir ikona yeni resim koyar, araç türleri korunur
- ARexx kapısı
- Türkçe, İngilizce, Almanca ve İspanyolca; katalogla başka diller eklenebilir

## Ekran görüntüleri

| AmigaOS 4 | MorphOS |
|---|---|
| ![AmigaOS 4](screenshots/amigaos4.png) | ![MorphOS](screenshots/morphos.png) |

| Dosya penceresi | Hazır parçalar |
|---|---|
| ![Dosya penceresi](docs/Images/tr_files.png) | ![Hazır parçalar](docs/Images/tr_parts.png) |

| Katmanlar | Workbench'te görünüm |
|---|---|
| ![Katmanlar](docs/Images/tr_layers.png) | ![Workbench'te görünüm](docs/Images/tr_desk.png) |

## İndirme

| Sistem | Paket | Gerekenler |
|---|---|---|
| AmigaOS 3 | [PNGIconEditor.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor)) | 68020, AmigaOS 3.0, en az 15 bit renkli ekran |
| AmigaOS 4 | [PNGIconEditor_OS4.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_OS4.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_OS4)) | AmigaOS 4.1 |
| MorphOS | [PNGIconEditor_MorphOS.lha](https://github.com/Sdursun/PNGIconEditor/releases/latest/download/PNGIconEditor_MorphOS.lha) ([Aminet](https://aminet.net/package/gfx/edit/PNGIconEditor_MorphOS)) | MorphOS 3 |

Bütün sürümler [Releases](https://github.com/Sdursun/PNGIconEditor/releases) sayfasında.

AmigaOS 3'te Workbench'in PNG ikonları göstermesi için bunu destekleyen bir `icon.library` gerekir, örneğin Peter Keunecke'ninki.

## İkon paketi

**PNGIconPack** içinde Workbench için 114 ikon var: çekmeceler, diskler, programlar, ayarlar ve dosyalar. Her biri hem ikili PNG hem GlowIcon olarak bulunur. Ayrıca bir `icon.library`'nin saydamlığı nasıl gösterdiğini sınayan 40 ikon içerir. İkonlar yapay zeka yardımıyla yapıldı, istendiği gibi kullanılabilir ve değiştirilebilir. Ayrıntılar [readme](aminet/PNGIconPack.readme) dosyasında (İngilizce).

Download: [PNGIconPack.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/iconpack-1.0/PNGIconPack.lha)

![PNGIconPack](screenshots/iconpack.png)

### OS32 Dreams

**OS32 Dreams** içinde AmigaOS 3.2 ikonları için 48 yeni 3D resim var. Her birinin normal ve seçili hali, 96 x 96 ve 64 x 64 piksellik ikili PNG ikon olarak bulunur. Shell inci taşıyan bir deniz kabuğu, RAM çiplerden bir şehir, çöp kutusunun içinde ise bir kara delik var. Resimlerin hepsi yeni, yapay zeka yardımıyla yapıldı, istendiği gibi kullanılabilir ve değiştirilebilir. Ayrıntılar [readme](aminet/OS32Dreams.readme) dosyasında (İngilizce).

Download: [OS32Dreams.lha](https://github.com/Sdursun/PNGIconEditor/releases/download/os32dreams-1.0/OS32Dreams.lha)

![OS32 Dreams](screenshots/os32dreams.png)

## Belgeler

- Kılavuz: [English](docs/manual_en.md), [Türkçe](docs/manual_tr.md), [Deutsch](docs/manual_de.md), [Español](docs/manual_es.md)
- Paketlerin readme dosyaları: [AmigaOS 3](aminet/PNGIconEditor.readme), [AmigaOS 4](aminet/PNGIconEditor_OS4.readme), [MorphOS](aminet/PNGIconEditor_MorphOS.readme), [PNGIconPack](aminet/PNGIconPack.readme), [OS32Dreams](aminet/OS32Dreams.readme)

Bu depoda belgeler ve resimler var, kaynak kod yok.

(c) 2026 Serkan Dursun. Program hiçbir garanti vermez. Kullandığı parçaların lisansları [kılavuzda](docs/manual_tr.md#lisanslar) yazılıdır.
