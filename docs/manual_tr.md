# PNGIconEditor 1.11

AmigaOS 3 için ikili PNG ikon düzenleyici. (c) 2026 Serkan Dursun

Workbench'te bir ikonun iki resmi vardır: biri normal dururken, biri tıklandığında görünür. PNGIconEditor ikisini yan yana çizer ve 24 bit renk ve saydamlıkla tek bir dosyaya, **ikili PNG ikona** kaydeder.

![Program penceresi](Images/tr_window.png)

Solda boy ve araçlar, ortada tuval, sağda önizleme ve renkler, altta ikonun iki durumu vardır. En alttaki satır, fare imlecinin altında ne varsa onu açıklar: bir düğmenin ne yaptığını merak edersen üstüne gelmen yeter.

## Bir ikon yapmak

1. **Yeni** düğmesine bas (sağ Amiga N). Boyu seç, sonra boş tuvale ya da hazır çizimlerden birine tıkla.
2. Soldaki araçlarla **Normal** durumu çiz. Yanlış giden her adımı **Geri Al** düzeltir.
3. Altta **Seçiliyi üret** satırındaki **Parıltı**'ya bas. Seçili resim, normal resimden kendiliğinden yapılır.
4. **Tıklama Testi**'ne bas: ikonun tıklanınca nasıl değişeceğini görürsün.
5. **Kaydet**'e bas ve bir ad ver, örneğin `RAM:Deneme.info`.

![Yeni ikon penceresi](Images/tr_new.png)

> Hazır çizimlerin Seçili resmi de hazırdır. Çekmeceyi seç, üstüne [bir parça](#parçalar) koy: ikonun birkaç tıklamayla biter.

## Tuval

İki durumun boyu hep aynıdır, 1 ile 256 piksel arası. Workbench için en çok 46 ile 64 piksel arası, sık sık da 46 × 46 kullanılır.

- Soldaki düğmeler ve liste boyu değiştirir. Çizim varken program sorar: **Yumuşak** ya da **Keskin** ölçekle, veya **Kırp / Genişlet**.
- Fare tekerleği, `+` ve `-` yakınlaştırır. Orta fare düğmesi görünümü taşır. `F` tuvali pencereye sığdırır.
- `F10` ya da **Odak** yalnız tuvali bırakır.
- Başlık çubuğunda ikonun tam yolu durur; kaydedilmemiş değişiklik varsa sonunda `*` görünür. En alttaki satır boyutu, yakınlaştırmayı ve tuvaldeki durumun kaç renk kullandığını gösterir.
- **Geçmiş** (`Y`) bütün adımları küçük resimler olarak gösterir. Tıklayınca o adıma dönersin, sonra yine ileri gidebilirsin: yeni bir şey çizene kadar hiçbir adım kaybolmaz.

![Geçmiş penceresi](Images/tr_history.png)
- Damalı zemin saydam yerleri gösterir; ikona yazılmaz.

## Araçlar

![Araçlar paneli](Images/tr_tools.png)

Seçilen aracın ayarları, araçların altındaki panelde çıkar.

| Araç | Tuş | Ne yapar |
|---|---|---|
| Kalem | `B` | Piksel çizer. Boyu Araç Seçenekleri'nde |
| Fırça | `P` | Yumuşak kenarlı çizer. Yumuşaklığı ayarlanır |
| Silgi | `E` | Pikselleri saydam yapar |
| Sprey | `A` | Düğme basılı kaldıkça püskürtür |
| Damlalık | `I` | Tuvaldeki rengi alır. Sağ fare düğmesi her araçta aynı işi yapar |
| Doldur | `G` | Aynı renkteki bitişik pikselleri doldurur |
| Çizgi | `L` | Shift ile 0, 45 ve 90 derece |
| Eğri | `C` | Önce bir çizgi sürükle, sonra yeniden sürükleyip bük |
| Dörtgen, Yuvarlak | `R` `K` | Shift ile kare. Yuvarlak, köşeleri yuvarlak dörtgendir |
| Elips | `O` | Shift ile daire |
| Geçiş | `D` | Birinci renkten ikinciye geçer. **Daire, ortadan dışa** açıkken daireler halinde |
| Seç, Kement, Değnek | `M` `Q` `W` | [Seçim](#seçim) yapar |
| Taşı | `V` | Bu durumun bütün resmini taşır |
| Yazı | `T` | [Yazı](#yazı) yazar |

**Yatay ayna** ve **Dikey ayna** öbür yarıyı da çizer; simetrik ikonlarda işin yarısını yapar. **Dolu şekil** dörtgen ve elipslerin içini doldurur.

## Renkler

![Renkler paneli](Images/tr_colors.png)

- Soldaki renk alanı çizdiğin renk, sağdaki ikinci renktir. Sağdakine tıklamak ikisini takas eder (`X`), soldakine tıklamak yeni renk karıştırır.
- **A** opaklıktır: 255 tam, 0 saydam.
- **Çiz**, araçların neyi değiştireceğini seçer: **Hepsi**, yalnız **Renk** ya da yalnız opaklık (**Alfa**). `J` sırayla değiştirir, bkz. [Alfa](#alfa).
- Kutuya `#306082` gibi bir değer de yazabilirsin.
- **Değiştir**, resimdeki ikinci rengi birinciyle değiştirir.
- **İkon**, paleti açık ikonun renklerinden yapar. **Yükle**, `.hex` (Lospec) ve `.gpl` (GIMP) paletlerini okur.
- **Özel...** (sağ Amiga M) renk karıştırır. Alttaki sıra o renge uyanları gösterir: koyu ve açık tonlar, renk çemberindeki komşuları, üçte bir uzaktaki ikisi ve karşıt renk. Tıklayınca o rengi alırsın, **Palete** hepsini palete koyar, **Eski** renge tıklamak geri döner.

![Özel Renk penceresi](Images/tr_mixer.png)

## Alfa

Bir pikselin opaklığı onun alfa değeridir. Renkler panelindeki **Çiz** ile tek başına çizilebilir:

- **Alfa:** Araçlar opaklığı birinci rengin **A** değerine getirir, resimdeki renkler kalır. Bir gölgeyi hafifletmek için A'yı 128 yapıp fırçayla üzerinden geç. İkinci rengin A değeri farklıysa **Geçiş**, resmi yavaşça kaybettirir.
- **Renk:** Araçlar yalnız rengi değiştirir, yumuşak kenarlar yumuşak kalır.
- İkisinde de boş yerler boş kalır.
- **Alfa** seçiliyken silgi pikselleri yalnız gizler. Renkleri kalır; orada daha yüksek bir A ile çizince geri gelirler. İkon kapanınca bu olmaz: gizli renkler kaydedilmez.
- **Değiştir** o zaman ikinci rengi her opaklıkta bulur.

![Opaklık penceresi](Images/tr_opacity.png)

**Opaklık** (alt panelde ve Resim menüsünde) seçimi, seçim yoksa bütün resmi değiştirir:

- **Opaklık %** resmi zayıflatır ya da güçlendirir: 50 yarı yarıya, 200 iki kat.
- **Yumuşak** kenarları bu kadar pikselde içeri doğru yumuşatır.
- **Önce sert kenar** her pikseli ya tam görünür ya da görünmez yapar. **Yumuşak** ile birlikte bütün kenarlar aynı yumuşaklıkta olur.

Proje menüsündeki **Alfa Dışa Aktar**, açık durumun opaklığını gri bir PNG olarak yazar: beyaz tam, siyah saydam. Başka bir programda değiştirip **Alfa İçe Aktar** ile geri al. Her resim olur, parlaklığı opaklığa dönüşür; resim tuvale ölçeklenir. Boş yerler boş kalır.

**Alfayı göster** (`H`) opaklığı gri gösterir: beyaz tam, siyah saydam. Taşıma, yapıştırma, yazı, parçalar ve etkiler her zaman ikisiyle birlikte çalışır.

## Seçim

**Seç** bir çerçeve çizer, **Kement** elle çevrelediğin alanı, **Değnek** tıkladığın rengi seçer. Değnek için **Tolerans**, rengin ne kadar farklı olabileceğidir.

- Shift seçime ekler, Ctrl seçimden çıkarır.
- Taşımak için seçimin içinden sürükle; ok tuşları bir piksel kaydırır.
- Kopyala, Kes, Yapıştır, Çevir, Döndür, Renk ve Gölge / Kontur seçimi değiştirir. Seçim yoksa bütün resmi değiştirirler.
- Esc seçimi bitirir.
- **Ortala** çizimi ya da seçili olanı tuvalin ortasına koyar. Düzen menüsündeki **Hizala** bir kenara da yaslar. Çizimin çevresindeki boş pikseller sayılmaz.

![Seçimin tutamaçları](Images/tr_handles.png)

**Seç** aracında seçimin tutamaçları vardır. Beyazlar ölçekler, Shift oranı korur. Sarı olan döndürür, Shift ile 15 derecelik adımlarla. Resim her seferinde ilk piksellerden yapılır, denerken bozulmaz.

Aynı işi sayılarla yapmak için **Döndür / Ölçekle** (sağ Amiga U):

![Döndür ve ölçekle penceresi](Images/tr_turn.png)

## Parçalar

![Parçalar penceresi](Images/tr_parts.png)

**Parçalar** (sağ Amiga B) ikona eklenecek 28 küçük resim gösterir: oklar, işaretler, amblemler. Tıkladığın parça seçim olarak gelir; yerine sürükle, tutamaçlarla büyüt.

- **Boy %** parçanın tuvale göre boyudur.
- **Birinci rengin tonlarıyla** açıksa parça senin rengini alır.
- **Seçimi parça olarak sakla** kendi parçanı ekler. `Parts` çekmecesine koyduğun her PNG de listeye girer.

> Parça yalnız açık olan duruma gelir. İki durumda da istiyorsan önce normal resmi bitir, sonra Seçiliyi ondan üret.

## Katmanlar

![Katmanlar paneli](Images/tr_layers.png)

Katmanlarla ikonun parçaları birbirinden ayrı durur: çekmece, üstündeki işaret, gölgesi, bir yazı. Her birini sonradan taşır, değiştirir ya da gizlersin; altındaki resimde delik kalmaz. Panel, **Canlı Önizleme**'nin yanındaki **Katmanlar** sekmesindedir. Normal ve Seçili durumların katmanları ayrıdır, her birinde en çok 12 tane olur.

- Bir katmana tıklayınca o seçilir: araçlar yalnız orada çizer; Renk, Gölge, Opaklık ve ötekiler yalnız o katmanı değiştirir.
- İkinci tıklama üstündekini seçer. Sonra sürükle ya da tutamaçlarla boyutla ve döndür.
- Adın önündeki kutu katmanı gizler ve yeniden gösterir.
- Listede en üstteki katman en önde durur. Düğmeler yeni katman açar (`N`), çoğaltır, siler, yukarı ve aşağı taşır, alttakiyle birleştirir.
- **Opaklık** bütün katmanı zayıflatır. Çizimin kendisi değişmez.
- Yazı, parça, yapıştırdığın resim ve gölge kendi katmanına gelir. İstemezsen **Katman** menüsünden kapat. **Yeniden Adlandır** ve **Hepsini Birleştir** de o menüdedir.

> **Normal → Seçili** katmanları da kopyalar. Bir etki ise Seçili resmi görünen bütün katmanlardan üretir ve tek katmana koyar.

İkon dosyasında katman olmaz, yalnız bitmiş resim olur. Katmanlı bir çizimi ilk kez kaydederken program sorar:

- **İkisini kaydet** ikonu ve yanına bir çalışma dosyası yazar: `Test.info` ve `Test.pie`. Ondan sonra **Kaydet** ikisini birden yazar.
- **Yalnız ikonu** bitmiş resmi yazar. Çizimi kapatınca katmanlar kaybolur.

Çalışma dosyası olan bir ikonu açarken program katmanları isteyip istemediğini sorar. İkonu kullanmak ya da başkasına vermek için yalnız `.info` yeter.

> Katmanları birleştirip kaydedersen çalışma dosyasında da tek katman kalır.

## Normal ve Seçili

![İkonun iki durumu](Images/tr_states.png)

- Tuvalin üstündeki sekmeler, Tab, `1` ve `2` durumu değiştirir.
- **Normal → Seçili** ve **Seçili → Normal** bir resmi öbürüne kopyalar, **Takas** yerlerini değiştirir.
- **Diğer durumu göster**, karşılaştırmak için öbür resmi saydam gösterir.
- **Ayrı pencere**, önizlemeyi kendi penceresinde açar. Orada tıklayınca Seçili görünür.

**Diğer...** bütün etkileri güç ayarı ve önizlemeyle gösterir:

![Seçiliyi üret penceresi](Images/tr_fx.png)

| Etki | Sonuç |
|---|---|
| Parıltı | Çizimin çevresinde parlak bir çizgi |
| Koyu Parıltı | Biraz koyulaşır, çevresine parlak bir çizgi gelir: seçili ikonların alışılmış görünümü |
| Koyulaştır, Aydınlat | Daha az ya da daha çok ışık |
| Negatif | Karşıt renkler |
| Tek renk | Resim bir rengin tonlarına döner |
| Kenar ışığı | Kenarların içinde ışık |
| Basılı düğme | Küçülür ve koyulaşır, basılmış gibi |
| Açık çekmece | Ön yüz öne yatar, arkasında kâğıtlar görünür |
| GlowIcon | Koyulaşır; çevresinde beyaz, sarı ve altın rengi sert halkalar, AmigaOS 3.5 ikonlarındaki gibi |

> Etki Seçili resmin yerine geçer. Elle çizdiğin bir Seçili varsa **Geri Al** onu geri getirir.

## Workbench'te görünüm

![Workbench'te Görünüm penceresi](Images/tr_desk.png)

**Workbench'te Gör...** (`S`) ikonun gerçekte nasıl görüneceğini gösterir: sistem diskindeki ikonların yanında, arkasında kendi Workbench duvar kâğıdınla. Böylece her biçimin çizimi nasıl değiştirdiğini kaydetmeden görürsün.

- **İkili PNG** bütün renkleri ve yumuşak kenarları korur.
- **SmartIcon** ve **GlowIcon** en çok 256 renklidir; GlowIcon'un kenarları serttir.
- **Smart, 256 renk**, SmartIcon'un saydamlık bilmeyen bir ekranda ya da icon.library ile görünüşüdür: yumuşak kenarlar gri olur.
- Bir ikona tıklayınca Seçili hâli görünür. **İki kat büyük** kenarları daha iyi gösterir.

**Gerçek Workbench'te göster** pencereyi gizler ve ikonları oraya koyar. Onlara tıkla, sürükle; birine çift tıklayınca program geri gelir. Hiçbir yere kaydedilmezler.

## Yazı

![Yazı penceresi](Images/tr_text.png)

Yazı aracıyla tuvalde yazının başlayacağı yere tıkla. Yazı Inter ile ya da **Başka font** ile seçtiğin bir TrueType veya OpenType fontla yazılır. Yerleşen yazı bir seçimdir: başka yere tıklamadan önce sürükle, gölge ya da kontur ver. Küçük piksel ikonlar için **Yumuşak kenar**'ı kapat.

## Renk, gölge ve kontur

![Gölge ve kontur penceresi](Images/tr_shadow.png)

- **Renk** (sağ Amiga L): ton, doygunluk, parlaklık ve karşıtlık.
- **Gölge / Kontur** (sağ Amiga W): çizimin arkasında yumuşak bir gölge ya da çevresinde bir çizgi.

Seçim varsa yalnız onu değiştirirler. **İki durum** açıkken normal ve seçili resim birlikte değişir.

## Açma ve içe aktarma

**Aç**, PNG resimlerini, ikili PNG ikonları, AmigaOS 4 ikonlarını ve eski ikonları da (NewIcons, OS 3.5, 4 ve 8 renk) yükler. Peter Keunecke'nin `icon.library`'sinin yaptığı SmartIcon'ların yarı saydam renkleri de korunur. 256 x 256 pikselden büyük ikonlar küçültülür, program önce sorar. Proje menüsündeki **Son Açılanlar** son sekiz dosyayı tutar.

Programın kendi dosya penceresi vardır. Açılan ve kaydedilen her şey için bu pencere gelir:

![Dosya açma penceresi](Images/tr_files.png)

- **Solda** diskler durur. Adın altındaki çizgi diskin ne kadar dolu olduğunu gösterir.
- **Sağda** dosyalar durur, başta büyük simgelerle. Boy ve tarihle liste ya da küçük simgeler de seçilebilir: sağ üstteki üç düğme ya da sağ Amiga ile `1`, `2`, `3`. Pencere seçimini hatırlar. İkonlar ve PNG resimleri kendi görüntüleriyle görünür.
- **Üstte** Geri, Üst çekmece, yol ve Yeni çekmece vardır. Yola her şey yazılabilir, `FONTS:` gibi bir atama da.
- Listede Ad, Boy ya da Tarih başlığına tıklamak dosyaları sıralar, ikinci tıklama sırayı tersine çevirir.
- Çift tıklama çekmeceyi ya da dosyayı açar. Ok tuşları seçer, Return açar, ad boşken Backspace üst çekmeceye gider, Esc vazgeçer.

**İçe Aktar**, datatype'ı olan her resmi (ILBM, GIF, JPEG...) yükler:

![Resim içe aktarma penceresi](Images/tr_import.png)

1. Resimde saydamlık yoksa önizlemede zemine tıkla: o renk saydam olur.
2. JPEG'de kenarda lekeler kalırsa **Tolerans**'ı artır.
3. **Yalnız kenardan içeri doğru** açıkken çizimin içindeki aynı renk korunur.
4. **Tuvale sığdır**, **Tuvali değiştir** ya da **Yeni ikon** ile bitir.

Program Workbench'te çalışıyorsa ikon ve resimler pencereye de bırakılabilir.

## Kaydetme

**Kaydet**, ayarlarda seçilene göre ikili PNG ikon, GlowIcon ya da SmartIcon yazar. Başka biçimdeki bir ikonun yerine yazmadan önce sorar.

**GlowIcon**, AmigaOS 3.5 ve sonrasının ikonudur. PNG desteği olmadan da, başka sistemlerde de görünür. Ayarlarda, Kaydetme sekmesinden seçilir:

![Ayarlar, Kaydetme sekmesi, SmartIcon seçili](Images/tr_general.png)

- Bir piksel ya vardır ya yoktur: opaklığı 128 ve üstü olanlar tam görünür, ötekiler kaybolur. Yumuşak kenarlar ve gölgeler sertleşir.
- Her resimde en çok 256 renk olur, biri saydam renktir. Az renkli ekranlar için **Renkler** ile azalt.
- **Renk geçişlerini ince noktalarla yumuşat**, renkler sığmayınca komşu renkleri karıştırır. Böylece yumuşak geçişlerdeki basamaklar görünmez olur. Tek renkli alanlar temiz kalır.

**SmartIcon**, kenarları ve gölgeleri yumuşak kalabilen bir GlowIcon'dur: tam görünen piksellerin yanında %38 ve %63 opaklıkta iki yarı saydam düzeyi vardır.

- PNG ikondan hızlı yüklenir ve daha az bellek ister.
- Peter Keunecke'nin `icon.library` 46.4 ya da sonraki sürümünü gerektirir. Başkaları yarı saydam pikselleri opak ve grimsi gösterir.
- Yarı saydam renkler kabadır: %38 opaklıkta 27, %63 opaklıkta 216 renk vardır. Bunlar resmin renklerinden sayılır.
- Ayarlardaki üç sürgü, bir pikselin hangi opaklıktan başlayarak %38, %63 ya da tam dolu olacağını belirler. **icon.library** düğmesi bu kütüphanenin kendi aralıklarını seçer. Aralıklar, açılıp yeniden kaydedilen bir ikonu değiştirecek biçimde ayarlanamaz.

**Canlı Önizleme** ve ayrı penceresi, resimleri seçilen biçimde nasıl görüneceklerse öyle gösterir; son değişiklikten yarım saniye sonra yenilenir. Biçimin adı resimlerin altında yazar. Tuval ve alttaki resimler tam kalitede kalır.

Programdaki resim değişmez: yumuşak kenarları saklamak istersen onu ikili PNG olarak da kaydet.

![İkon Bilgisi penceresi](Images/tr_info.png)

Tür sağdaki **İkon Bilgisi** panelinden seçilir. Varsayılan araç, yığın ve araç türleri **Araç Türleri / Yığın** penceresindedir. Bir ikon açılıp yeniden kaydedilince hepsi korunur.

- **Resimleri İkona Koy** (Proje menüsü) iki resmi var olan başka bir ikona yazar. O ikonun türü, varsayılan aracı, yığını, araç türleri ve yeri değişmez. Bir programın ikonunu yenilemenin en güvenli yolu budur.
- **PNG Ver** yalnız açık durumu PNG resmi olarak yazar.
- Ayarlardaki bir seçenekle eski ikon, adına `.bak` eklenerek saklanır.

## Ayarlar

![Ayarlar penceresi](Images/tr_settings.png)

Sağ Amiga P ya da Ayarlar menüsü.

- **Görünüm:** Workbench'te pencere ya da seçtiğin modda kendi ekranı. Yeni ekran onaylanmazsa 15 saniye sonra geri döner. Arayüzün fontu, boyu ve renkleri de burada. AmigaOS 3'te pencere çerçeveleri de bu renklerdedir; işareti kaldırınca sistemin çerçeveleri gelir.
- **Tuval:** damalı zemin, ızgara çizgileri, Diğer durumu göster'in gücü, sağ fare düğmesinin işi.
- **Kaydetme:** kaydedilen ikonların biçimi, renkleri ve opaklığı, yedekler.
- **Genel:** yeni ikonun boyu ve türü, geri alma adımları, dil ve ayarları hatırlama.

Ayarlar programın yanındaki `PNGIconEditor.prefs` dosyasındadır.

Dil İngilizce, Türkçe ya da Almancadır. **System**, Locale ayarındaki dili alır, bu İspanyolca da olabilir: kataloğu ve kılavuzu programla gelir. Başka diller de eklenebilir, `Catalogs` çekmecesindeki `ReadMe` dosyasına bak.

## Simge durumuna küçültme

Sağ Amiga J ya da Proje menüsündeki **Simge Durumuna Küçült**, programı Workbench'te bir simgeye çevirir, böylece öteki pencerelere yer açılır. Simgeye çift tıklayınca çizim ve bütün geri alma adımlarıyla geri gelir. Üstüne bırakılan dosya açılır. Program kendi ekranındaysa o ekran bu sırada kapanır. AmigaOS 3'te başlık çubuğunda da bunun düğmesi vardır.

## Tuşlar

Araçların tuşları [Araçlar](#araçlar) bölümündeki tabloda.

| Tuş | İşi |
|---|---|
| Tab, `1`, `2` | Normal ve Seçili |
| `+` `-` ya da tekerlek | Yakınlaştırma |
| `F` | Pencereye sığdır |
| `#` | Piksel ızgarası |
| `H` | Alfayı göster |
| `S` | Workbench'te Gör |
| `Y` | Geçmiş |
| `N` | Yeni katman |
| `J` | Hepsini, yalnız rengi, yalnız alfayı çiz |
| `[` `]` | Fırçayı küçült, büyüt |
| `X` | İki rengi takas et |
| `U` | Dolu şekil |
| `F10` | Yalnız tuval |
| Ok tuşları | Seçimi bir piksel kaydır |
| Del, Esc | Temizle, seçimi bitir |

Sağ Amiga ya da Ctrl ile:

| Tuş | İşi |
|---|---|
| `N` `O` `S` | Yeni, Aç, Kaydet. Ctrl Shift S: Farklı Kaydet |
| `Z` `Y` | Geri Al, Yinele |
| `X` `C` `V` | Kes, Kopyala, Yapıştır |
| `A` `D` | Tümünü seç, seçimi kaldır |
| `I` `E` | İçe aktar, PNG ver |
| `F` `R` | İkon Bilgisi, Boyutla |
| `L` `W` `U` | Renk, Gölge / Kontur, Döndür / Ölçekle |
| `B` `T` | Parça ekle, Tıklama Testi |
| `M` `P` | Renk karıştır, Ayarlar |
| `H` `K` `G` | Yardım, kısayollar, bu kılavuz |
| `J` | Simge durumuna küçült |
| `Q` | Çıkış |

Bu kılavuzda: ok tuşları ve tekerlek kaydırır, boşluk bir sayfa ilerler, Esc kapatır.

## ARexx

Portun adı `PNGICONEDITOR` (ikinci kopya için `PNGICONEDITOR.1`). `Rexx` çekmecesindeki `Badge.rexx` bir örnektir: bir ikonun köşesine parça koyar. Programı başlat, sonra bir Shell'de:

```
rx Badge.rexx SYS:Tools/Calculator.info Star RAM:Calculator.info
```

Koordinatlar sol üst köşede 0,0 ile başlar. Köşeli ayraçtaki değerler yazılmayabilir.

| Komut | İşi |
|---|---|
| `NEW [boy] [tür]` | Tür: EMPTY, DISK, DRAWER, TOOL, PROJECT, TRASHCAN |
| `OPEN dosya` | İkonu açar |
| `SAVE [biçim]`, `SAVEAS dosya.info [biçim]` | Kaydeder. Biçim: PNG, GLOWICON ya da SMARTICON; son ikisinin yanına en çok kaç renk olacağı yazılabilir (16 ile 256), örneğin `GLOWICON 64`. Yazılmazsa ayarlardaki geçerlidir |
| `EXPORT dosya [ALPHA]` | Açık durumu PNG olarak yazar; ALPHA ile yalnız opaklığını gri olarak |
| `IMPORT dosya [SCALE\|CANVAS\|NEW\|ALPHA]` | Resim yükler; ALPHA ile yalnız parlaklığını, opaklık olarak |
| `APPLY dosya [biçim]` | Resimleri başka bir ikona koyar |
| `STATE NORMAL\|SELECTED` | Durumu değiştirir |
| `COPYSTATE NORMAL\|SELECTED` | Bu durumu öbürüne kopyalar |
| `SWAP` | İki resmi takas eder |
| `SIZE en boy [SMOOTH\|SHARP\|CROP]` | Tuvalin boyu |
| `EFFECT ad [güç]` | GLOW, DARKEN, BRIGHTEN, NEGATIVE, TINT, EDGELIGHT, PRESSED, OPENDRAWER, GLOWICON, DARKGLOW; güç 1 ile 100. Sonra Seçili durum açıktır |
| `COLOR rrggbb[aa]`, `COLOR2 ...` | Birinci ve ikinci renk |
| `BRUSH boy`, `FILLED 0\|1`, `CORNER yarıçap` | Araçların ayarları |
| `DRAWON BOTH\|COLOR\|ALPHA` | Araçların neyi değiştireceği |
| `PIXEL x y`, `DOT x y`, `SPRAY x y`, `FILL x y` | Bir noktada çizer |
| `LINE x0 y0 x1 y1` | RECT, ROUNDRECT, ELLIPSE, GRADIENT aynı biçimde |
| `CURVE x0 y0 x1 y1 x y` | Ortası x y noktasından geçer |
| `TEXT x y yükseklik "yazı"` | Yazı yazar |
| `GETPIXEL x y` | Rengi verir |
| `SELECT x y en boy`, `SELECT ALL\|NONE`, `WAND x y` | Seçer |
| `MOVE x y`, `CUT`, `COPY`, `PASTE`, `CLEAR` | Seçimle çalışır |
| `FLIP H\|V`, `ROTATE derece [en%] [boy%]` | Çevirir, döndürür, ölçekler |
| `ALIGN LEFT\|CENTER\|RIGHT TOP\|MIDDLE\|BOTTOM` | Çizimi ya da seçimi hizalar; tek sözcük ya da ikisi birden |
| `ADJUST ton [doygunluk] [parlaklık] [karşıtlık]` | Renk ayarı |
| `OPACITY yüzde [yumuşak kenar] [HARD]` | Opaklığı değiştirir, yüzde 0 ile 200, yumuşak kenar 0 ile 16 arası |
| `SHADOW` | Gölge / Kontur penceresindeki değerlerle |
| `PART ad [boy]` | Parts çekmecesindeki bir resim |
| `LAYER ...` | Katmanlarla çalışır: `NEW [ad]`, `COPY`, `DELETE`, `UP`, `DOWN`, `MERGE`, `FLATTEN`, `NAME ad`, `OPACITY yüzde`; `SELECT`, `SHOW`, `HIDE` bir numarayla, 1 en alttakidir. `KEEP`: kaydetme çalışma dosyasını da yazar. Betikte yeni katman yalnız `LAYER NEW` ile açılır |
| `UNDO`, `REDO`, `TOFRONT`, `QUIT` | |
| `ICONIFY` | Pencereyi simge durumuna küçültür, başka her komut geri getirir |
| `GET değer` | VERSION, FILE, WIDTH, HEIGHT, STATE, CHANGED, TYPE, STACK, DEFTOOL, TOOLTYPES, COLOR, COLOR2, BRUSH, SELECTION, LAYERS, LAYER, ERROR |
| `SET TYPE\|STACK\|DEFTOOL\|TOOLTYPES değer` | Araç türlerinde satırlar `'0A'x` ile ayrılır |

RC 0'dır; verecek bir şey yoksa 5, komut başarısızsa 10, bilinmiyorsa 20 olur. Nedenini `GET ERROR` verir. Komutlar soru sormaz: bir dosyanın yerine yazmak ya da değişiklikleri atmak için komutun sonuna `FORCE` ekle.

## Kurulum

Gerekenler:

- 68020 ya da üstü, AmigaOS 3.0 ya da yenisi
- en az 15 bit renkli bir ekran (CyberGraphX ya da Picasso96)
- `freetype2.library` 2, Libs çekmecesinde
- ikonları Workbench'te görmek için PNG ikonları destekleyen bir `icon.library`, örneğin Peter Keunecke'ninki
- diğer resim biçimleri için `picture.datatype` 43 ve o biçimin datatype'ı

**Install** ikonunu başlat. Programı seçtiğin çekmeceye, seninki daha eskiyse `freetype2.library`'yi de `LIBS:` içine kopyalar.

Elle kurmak için PNGIconEditor çekmecesini istediğin yere kopyala; `Fonts`, `Parts`, `Images` ve `Catalogs` programın yanında kalmalı. Sürüm 2 sende yoksa `Libs/freetype2.library`'yi `LIBS:` içine kopyala. `freetype2.library.060` ise 68060 için derlenmiştir ve `freetype2.library` adıyla kopyalanır.

Programı kaldırmak için çekmecesini sil. `freetype2.library`'yi başka programlar da kullanıyor olabilir.

## Sorun çözme

- **Workbench ikonu göstermiyor:** PNG ikonları destekleyen bir `icon.library` gerekir, bak [Kurulum](#kurulum). Ya da ikonu GlowIcon olarak kaydet, bak [Kaydetme](#kaydetme). 256 x 256 pikselden büyük bir ikonu her `icon.library` göstermez: programda aç, küçülür, sonra kaydet.
- **Program "en az 15 bit renkli" ekran istiyor:** Workbench'i ScreenMode'da 16, 24 ya da 32 bitlik bir moda al.
- **Kendi ekranı görünmüyor ya da ayarlar karıştı:** programı kapat, `PNGIconEditor.prefs` dosyasını sil.
- **Alt ile seçimden çıkarılmıyor:** ClickToFront o tıklamayı alıyor olabilir. Ctrl kullan.
- **JPEG'in çevresinde lekeler kalıyor:** içe aktarırken Tolerans'ı artır.
- **Pencereye bırakılan ikon açılmıyor:** bu yalnız program Workbench ekranındayken olur.

## Lisanslar

Tam metinler Licenses çekmecesinde.

- Inter fontu: SIL Open Font License 1.1, (c) The Inter Project Authors.
- freetype2.library: MIT License, (c) 2026 Serkan Dursun. Portions of this software are copyright (C) 2026 The FreeType Project (www.freetype.org). All rights reserved.
- libpng: PNG Reference Library License. zlib: zlib License.

Program hiçbir garanti verilmeden sunulur. İkonlarının yedeğini al.
