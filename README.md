# Lab güç kaynağı — LM5118 buck-boost, 12 V girişten 0–60 V / 0–11 A, 300 W

**LM5118** denetleyicili, iki anahtarlı (eviren olmayan) **buck-boost** laboratuvar güç kaynağı kartı.
Tek bir **12 V** kaynaktan (ör. bilgisayar / sunucu güç kaynağı, akü) beslenir; çıkış gerilimi **0–60 V (CV)**,
akım sınırı **0–11 A (CC)** ön paneldeki iki pot ile ayarlanır. Giriş geriliminin altına da üstüne de çıkabildiği için
düşük gerilimli tek bir kaynaktan geniş aralıklı, ayarlı bir laboratuvar kaynağı yapmayı sağlar.
İki kanallı bir kaynak için aynı karttan iki adet kullanılır.

Kart **tek katmanlıdır** (bakırın tamamı alt yüzde); evde toner / fotorezist yöntemiyle basılabilir ya da tek katman
olarak sipariş edilebilir. Üst yüzde yalnızca 8 tel köprü vardır.

![3D görünüm](gorseller/kart_3d.png)

| | |
|---|---|
| Giriş | 12 V DC (10–14 V), kart başına ≥ 30 A kaynak |
| Çıkış | 0–60 V (CV), 0–11 A (CC) |
| Güç | en fazla ≈ 300 W (ör. 60 V × 5 A, 30 V × 10 A); uç noktalarda kısa süreli |
| Topoloji | iki anahtarlı buck-boost (Vin > Vout: buck, Vin ≈ / < Vout: buck-boost) |
| Anahtarlama | ≈ 128 kHz, emülasyonlu tepe akım modu |
| Güç parçaları | 2 × IRFP4310Z (TO-247), 2 × MBR60200PT (TO-247), el sarımı 10 µH toroid |
| Akım ölçme | 10 mΩ şönt + ×20 yükselteç, **IMON çıkışı 0,2 V/A** |
| Korumalar | giriş ters polarite (MOSFET), OVP ≈ 63 V, CC, hiccup, pot kopma kilidi, termostat, sigortalar, TVS |
| Kart | 150 × 98 mm, **tek katman** (alt yüz bakır), 1,6 mm FR4, ortak alüminyum soğutucu |
| Tasarım | KiCad 10 — şema, kart, karta özel kütüphaneler, Gerber, BOM ve montaj belgeleri bu depoda |
| Sürüm | **Rev 3.2** (Kasım 2026) — tasarım tamamlandı, tezgâh testi bekliyor |

> ⚠️ **Durum:** Kart DRC / ERC / şema–kart uyumu açısından hatasızdır, ancak **henüz üretilip test edilmemiştir**.
> Kompanzasyon ve snubber değerleri hesapla bulunmuş başlangıç değerleridir. İlk denemeyi mutlaka akım sınırlı bir kaynakla yapın.

---

## İçindekiler
- [Devre](#devre)
- [Korumalar](#korumalar)
- [Bağlantılar](#bağlantılar)
- [Kart ve montaj](#kart-ve-montaj)
- [Üretim dosyaları](#üretim-dosyaları-uretim)
- [Malzeme listesi ve maliyet](#malzeme-listesi-ve-maliyet)
- [İlk çalıştırma](#ilk-çalıştırma)
- [Kullanım notları ve sınırlar](#kullanım-notları-ve-sınırlar)
- [KiCad](#kicad)
- [Lisans](#lisans)

---

## Devre

Şemanın PDF'i: [uretim/lab_guc_kaynagi_lm5118_sema.pdf](uretim/lab_guc_kaynagi_lm5118_sema.pdf)

### Güç katı
- **Q1** buck anahtarı, **D1** serbest dolaşım diyotu, **L1** 10 µH bobin, **Q2** boost anahtarı, **D2** çıkış diyotu.
  LM5118 giriş çıkıştan yeterince yüksekken yalnız buck olarak, yakın ya da düşükken buck-boost olarak çalışır.
- **Frekans:** RT = 47 kΩ → ≈ 128 kHz, D<sub>max</sub> ≈ 0,95 (60 V / 11 V için gereken D ≈ 0,85).
- **Akım algılama (LM5118):** 2 × 10 mΩ paralel (RS1, RS2 = 5 mΩ), D1 anot yolunda; RG = 147 Ω → kazanç ≈ 8,7.
  Buck-boost tepe akım sınırı ≈ 50 A'dır; bu yalnız **donanım koruması**dır, normal akım sınırlama CC döngüsüyle yapılır.
- **Eğim kompanzasyonu:** C<sub>ramp</sub> = 1 nF C0G.
- **Kondansatörler:** girişte 6 × 1000 µF / 35 V düşük empedanslı elektrolitik + 9 × 4,7 µF seramik;
  çıkışta 6 × 220 µF / 100 V + 7 × 2,2 µF / 100 V seramik. Snubber: 10 Ω 2 W + 1 nF 1 kV C0G (her iki anahtar düğümünde).
- **L1:** iki adet KT130-26 (sarı/beyaz demir tozu) toroid üst üste yapıştırılır; **10 tur, 3 × 1,5 mm emaye tel paralel**
  (≈ 10–13 µH, 38 A'da geçirgenlik ≈ %65). Kartta toroid için delik yoktur: toroid, altından geçen tel köprülere değmemesi için 5–6 mm yalıtkan ara parça
  (ör. naylon ara parça / pul) üzerine yatay olarak silikonla yapıştırılır.

### Gerilim ayarı (CV)
FB düğümüne akım enjeksiyonu ile yapılır:

```
Vout = 1,23 + Rtop · ( 1,23 / Rbot + (1,23 − Vctl) / Rinj )
Rtop = 20 kΩ (2 × 10 kΩ 1206), Rinj = 806 Ω, Rbot = 820 Ω
Vctl = 0 V      → Vout ≈ 61,6 V   (LM5118'in kendi FB bölücüsünün yedek sınırı)
Vctl = 2,495 V  → Vout ≈ 0 V
```

V potu (J7) TL431 referansından (2,495 V) beslenir; tampon op-amp üzerinden Vctl'yi üretir.

### Akım sınırı (CC)
- Çıkış eksi hattında 10 mΩ şönt (RS3) ve ×20 kazançlı fark yükselteci → **IMON = 0,2 V/A** (J10'dan dışarı verilir).
- CC integratörü, ölçülen akım I potu (J8) ile ayarlanan değeri (en fazla ≈ 11 A) aşınca bir diyot üzerinden LM5118'in
  COMP pinini aşağı çeker; bu sırada kırmızı **CC** LED'i (D9) yanar. Yeşil LED (D10) besleme göstergesidir.

### Yardımcı besleme
- LM5118'in VCC'si kendi iç regülatöründen gelir (VCCX → GND, veri sayfası önerisi; 12 V girişte kayıp ≈ 0,15 W).
- Op-amp'ler ve kilit devresi giriş beslemesinden filtrelenmiş V12A hattıyla beslenir.

### Kompanzasyon (başlangıç değerleri)
| Döngü | Parçalar | Değer | Hedef |
|---|---|---|---|
| CV (LM5118 COMP) | R17 / C34 / C35 | 1,5 MΩ / 1 nF / 22 pF | buck-boost sağ yarı düzlem sıfırının ≈ 1/4'ü, ≈ 1–1,5 kHz |
| CC integratörü | R42 / R43 / C47 | 10 kΩ / 3,9 kΩ / 220 nF | CC sıfırı ≈ 185 Hz |

Basamak yük testinde aşırı salınım varsa CV'de R17'yi, CC'de R43'ü düşürün; C34 / C47'yi büyütün.

---

## Korumalar
- **Giriş ters polarite:** giriş eksi hattında N-MOSFET **Q3** (40 V, birkaç mΩ, TO-220). Normal bağlantıda kanal tam açılır
  (≈ 28 A'da 1,5–2 W, ortak soğutucuda); ters bağlantıda kesimde kalır ve kart hiç akım çekmez.
  Not: kart GND'si ile giriş eksisi arasında birkaç on mV fark olur; **giriş eksisini kasaya bağlamayın**.
- **Giriş TVS:** 1.5SMCJ16A (D4), yük atma darbelerine karşı 35 V kondansatörleri ve LM5118'i korur.
- **OVP:** 33 V + 30 V zener zinciri FB'ye bağlıdır; geri besleme direnci kopsa bile çıkış ≈ 63 V'ta kırpılır.
  Güç yarı iletkenleri ve çıkış kondansatörleri 100 V'luktur.
- **Pot kopma kilidi (4 telli bağlantı):** potun kritik uçlarına ikinci bir **kontrol teli** gider.
  - J7 (V pot): 1 REF, 2 REF-K, 3 SÜRGÜ, 4 GND — 1 ve 2 potun aynı ucuna ayrı tellerle lehimlenir.
  - J8 (I pot): 1 REF, 2 SÜRGÜ, 3 GND, 4 GND-K — 3 ve 4 potun aynı ucuna ayrı tellerle lehimlenir.
  - Herhangi bir telin kopması, konnektörün çıkması ya da potun takılı olmaması **KAPAT** hattını yükseltir; Q4 LM5118'in
    UVLO pinini GND'ye çeker ve çıkış kapanır. Sorun giderilince yumuşak başlatmayla geri gelir.
    Sürgü teli koparsa gerilim ayarı minimuma, akım sınırı 0'a düşer. Açılışta referans oturana kadar çıkış kapalı tutulur.
- **Termal kilit:** J9'a soğutucudaki NC termostat (ör. KSD9700, 70 °C) bağlanır; açınca çıkış kapanır.
  Termostat kullanılmıyorsa J9'a jumper takın.
- **UVLO ≈ 10,4 V** ve hiccup modu (LM5118). **ON/OFF (J5):** kısa devre edilince çıkış kapanır.
- **Sigortalar:**
  - **F1 = 30 A mini bıçak, 32 V** (giriş). 300 W'ta giriş ≈ 30 A olduğundan uzun süre > 250 W çalışmada sigorta ısınabilir.
  - **F2 = 15 A mini bıçak, ≥ 58 V DC** (çıkış, ör. Littelfuse 0997015.WXN). **Standart 32 V mini sigorta kullanmayın**:
    60 V DC'de arkı kesemez. F2 yalnız dönüştürücü arızasında kabloyu korur; normal aşırı yükü CC sınırı keser.
  - Çıkışa ters bağlanan bir kaynağın akımı D3 + F2 üzerinden geçer, F2 atar.

---

## Bağlantılar
| Konnektör | Görev | Pinler |
|---|---|---|
| **J1** GİRİŞ 12V | ana besleme, Degson DG78H 13 mm bariyer klemens (M4) | 1 = +12 V, 2 = GİRİŞ− |
| **J2** ÇIKIŞ 0-60V | çıkış, Degson DG78H (gövde kart kenarından ≈ 4,5 mm taşar) | 1 = ÇIKIŞ+, 2 = ÇIKIŞ− |
| **J7** V POT | gerilim potu, 3,81 mm takılabilir klemens | 1 REF, 2 REF-K, 3 SÜRGÜ, 4 GND |
| **J8** I POT | akım potu, 3,81 mm takılabilir klemens | 1 REF, 2 SÜRGÜ, 3 GND, 4 GND-K |
| **J5** ON/OFF | çıkışı kapatma girişi | kısa devre = kapalı |
| **J6** SYNC | iki kartı aynı frekansta çalıştırma | iki kartın SYNC uçları birleştirilir |
| **J9** TERMOSTAT | NC termostat | kullanılmıyorsa jumper |
| **J10** IMON 0.2V/A | akım ölçüm çıkışı (panel ölçeri, mikrodenetleyici) | IMON, GND |
| **J11** FAN 12V | soğutucu fanı | +12 V, GND |

- Giriş kablosu **≥ 4 mm²**; kaynak / akü tarafına ayrıca **35 A kablo sigortası** takın.
- Pot: 10 kΩ lineer, tek tur (ayar çözünürlüğü ≈ 0,22 V/° ve 40 mA/°) ya da hassas ayar için 10 tur.

---

## Kart ve montaj

| Üst yüz (THT parçalar, tel köprüler) | Alt yüz (bakır, SMD parçalar) |
|---|---|
| ![Üst yüz](gorseller/kart_ust.png) | ![Alt yüz](gorseller/kart_alt.png) |

- Bakır yalnız **alt yüzde**. SMD parçalar (0603 el lehimine uygun pedler, güç parçaları 1206 / 1210 / 2512) alt yüzde,
  delikli parçalar üst yüzdedir. Kartta **via yoktur**.
- **Tel köprüler:** üst yüzde 8 tel (W1–W8; 6 ince sinyal / GND teli, 2 kalın GND teli). Her telin yolu üst serigrafide çizilidir.
  Ayrıca D1 ve D2'nin anot bacakları (1 ↔ 3) üst yüzden kısa, kılıflı bir telle birleştirilir.
- **0 Ω köprüler:** alt yüzde 13 adet SMD 0 Ω direnç (RJ1–RJ13) iki bakır adasını birleştirir.
- **Ortak soğutucu:** ARMA 981AS105 (105 × 60 × 30 mm) profiline Q3, Q1, D1, Q2, D2 bağlanır. **Tabların hepsi farklı
  potansiyeldedir** (GİRİŞ−, +12 V, SW1, SW2, ÇIKIŞ): her parçaya silikon ped + plastik burç takın, montajdan sonra her tabın
  soğutucuya direncini ölçün (**> 1 MΩ**). Soğutucu GND'ye bağlanmaz; ağırlığı parça bacaklarına bindirmeyin.
- Güç dönüş yollarının lehim maskesi açıktır; lehim ve bakır telle kalınlaştırılabilir (35 µm bakır 30 A için incedir).
- Tel köprü listesi, koordinatlar, soğutucu delik ölçüleri ve montaj sırası: **[docs/MONTAJ.md](docs/MONTAJ.md)**

**Montaj sırası:** önce tel köprüler → küçük SMD parçalar (alt yüz) → küçük THT parçalar → güç parçaları soğutucuya
vidalanır, sonra karta lehimlenir → elektrolitikler, klemensler, toroid.

---

## Üretim dosyaları (`uretim/`)
| Dosya | İçerik |
|---|---|
| `lab_guc_kaynagi_lm5118_gerber.zip` | Gerber (B.Cu, B.Mask, B.Paste, B/F.Silkscreen, Edge.Cuts) + delik dosyası — tek katman sipariş için |
| `gerber/` | aynı dosyalar açık hâlde |
| `lab_guc_kaynagi_lm5118_sema.pdf` | şema |
| `baski_alt_bakir_1-1.pdf` | evde baskı için 1:1 alt bakır (A4) |
| `baski_alt_maske_1-1.pdf` | 1:1 alt lehim maskesi açıklıkları |
| `montaj_ust.pdf`, `montaj_alt_smd.pdf` | montaj çizimleri (üst yüz THT, alt yüz SMD) |
| `BOM.csv` | malzeme listesi: değer, üretici, **Özdisan** ve **LCSC** stok kodları, footprint, yüz, 1 / 2 kart adedi (`;` ayraçlı) |
| `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv` | montajlı (dizgili) sipariş için LCSC kodlu BOM ve parça konum dosyası (üst + alt yüz) |
| `konum_alt_kicad.csv`, `konum_ust_kicad.csv` | KiCad parça konum (dizgi) dosyaları |
| `lab_guc_kaynagi_lm5118-drl_map.pdf` | delik haritası |

Gerber dosyalarında **F.Cu basılmaz**: kart tek katmanlıdır. Sipariş verirken "1 layer" seçin.
Evde üretimde 1:1 PDF'leri kullanın; üst yüz serigrafisi (`montaj_ust.pdf`) tel köprülerin yolunu gösterir.

**Montajlı sipariş (JLCPCB vb.):** `BOM_JLCPCB.csv` ve `CPL_JLCPCB.csv` LCSC kodu olan 136 parçayı kapsar. LCSC kodu
netleşmeyen D3 (S3B), D10 (yeşil LED), sigortalar F1 / F2, toroid L1, soğutucu ve tel köprüler listede yoktur; bunlar elle takılır.
Sipariş önizlemesinde parça yönlerini (özellikle diyot, transistör ve entegreler) kontrol edin; gerekirse dönüş açısını düzeltin.

---

## Malzeme listesi ve maliyet
Tam liste: [uretim/BOM.csv](uretim/BOM.csv) — 56 kart üstü kalem ve 5 mekanik kalem (soğutucu, izolasyon pedleri, burçlar, karşı fiş).

**Başlıca parçalar ve örnek stok kodları (Kasım 2026):**

| Görev | Parça | Özdisan stok kodu | LCSC kodu |
|---|---|---|---|
| Denetleyici (U1) | LM5118MH | LM5118MHX/NOPB | C1519428 |
| Buck / boost anahtarı (Q1, Q2) | IRFP4310Z | IRFP4310ZPBF | C2916 |
| Diyotlar (D1, D2) | MBR60200PT | MBR60200PT_T0_00001 | C2988035 |
| Ters polarite MOSFET (Q3) | IRF2804 | IRF2804PBF | C2610 |
| Op-amp (U3, U4) | LM2904B | LM2904BIDR | C1849422 |
| Referans (U2) | TL431A | TL431AIDBZR | C963380 |
| Şöntler (RS1–RS3) | 10 mΩ 2 W 2512 | PE2512DKE7W0R01L | C192580 |
| Giriş kondansatörü (×6) | 1000 µF 35 V | PKLH-035V102MH200-T/A5.0 | C346962 |
| Çıkış kondansatörü (×6) | 220 µF 100 V | PKLH-100V221MH250-T/A5.0 | C437639 |
| Toroid (×2) | KT130-26 | KT130-26A | — |
| Klemens (J1, J2) | 13 mm 2P, 40 A | DG78H-A-02P-13-00AH | C707721 |
| Soğutucu (HS1) | 105 × 60 × 30 mm | 981AS105 AL.SOĞUTUCU | — |

**Şemadaki değer ↔ BOM'daki muadil:** maliyet için iki parça BOM'da fiyat/performans muadiliyle verilmiştir; kart değişmez.

| Şemada | BOM'da | Not |
|---|---|---|
| OPA2171 (U3, U4) | LM2904B | aynı SO-8 dizilimi, 36 V; Vos 3 mV maks → IMON ofseti en kötü ≈ 0,15 A |
| IRFB7430 (Q3) | IRF2804 | 40 V, 2,3 mΩ maks; 30 A'de ≈ 2 W, ortak soğutucuda |

Bazı değerler stok durumuna göre muadildir (ör. 4,7 µF 1206 kondansatör 1210 pede, 12,5 mm elektrolitikler 16 mm / P7,5 pede
bacaklar açılarak takılır); ayrıntı `BOM.csv` "Not" sütunundadır.

**Kart dışında gerekenler (yerel temin):** 2 × 10 kΩ lineer pot + düğme, 60–80 mm 12 V fan, NC termostat 70 °C (isteğe bağlı),
mini bıçak sigortalar (30 A 32 V ve 15 A ≥ 58 V DC), ≈ 4 m 1,5 mm emaye tel (L1), M3 vida / somun / pul (soğutucu), M4 kablo
pabuçları, 2,54 mm dişi dupont kablolar, 5–6 mm yalıtkan ara parça + nötr silikon (toroid), termal macun, tel köprüler için 0,5 mm kılıflı
ve 1,5 mm tek damarlı tel.

**Örnek maliyet (Kasım 2026):** kart üzerindeki malzemeler 1 kart için Özdisan'dan **≈ 38 USD** (KDV hariç),
LCSC'den **≈ 36 USD** (kargo ve gümrük hariç). PCB, pot, fan, sigortalar ve kasa dahil değildir.
Stok kodları örnek olarak verilmiştir; sipariş öncesi stok ve fiyatı tedarikçiden kontrol edin.
LCSC'deki LM5118 stoğu az ve fiyatı liste fiyatının çok altında olabilir; ilk açılışı mutlaka akım sınırlı yapın.

---

## İlk çalıştırma
1. Montajdan sonra her tel köprüyü ve 0 Ω köprüyü ölçün (≈ 0 Ω, komşu netlere kısa devre yok). Her tabın soğutucuya
   direncinin **> 1 MΩ** olduğunu kontrol edin.
2. Potları ve J9 jumper'ını (ya da termostatı) takın. Potlar takılı değilse çıkış **kapalı kalır** (kopma kilidi).
3. Önce **akım sınırlı bir laboratuvar kaynağıyla 12 V / 0,5 A** verin. Yüksüz akım birkaç on mA olmalıdır; yeşil LED yanar.
4. TL431 referansının 2,49 V olduğunu ölçün. V potunu çevirdiğinizde çıkış 0–60 V arasında değişmelidir.
5. Yükü kademeli artırın. HO / LO kapı sinyallerini ve SW1 / SW2 düğümlerini osiloskopla izleyin.
   Çınlama fazlaysa snubber değerlerini (10 Ω + 1 nF'tan başlayarak) ve gerekirse kapı dirençlerini (3,3 Ω → 4,7 Ω) ayarlayın.
6. Basamak yük testiyle CV ve CC kompanzasyonunu doğrulayın (bkz. [Kompanzasyon](#kompanzasyon-başlangıç-değerleri)).
7. Akım sınırını küçük bir değere ayarlayıp çıkışı kısa devre ederek CC'yi deneyin; kırmızı CC LED'i yanmalıdır.
8. Tam güce geçmeden önce soğutucuya fanı bağlayın. 300 W'ta toplam kayıp ≈ 40 W'tır (Q2 en kötü ≈ 15 W).

---

## Kullanım notları ve sınırlar
- **300 W uç noktadır**, sürekli çalışma için ≈ 250 W hedefleyin; kondansatör ve parça sıcaklıklarını ölçün. Fan zorunludur.
- 12 V tarafında 300 W'ta **≈ 30 A** akar: kablo kesiti, klemens sıkılığı ve kaynak kapasitesi buna göre olmalı.
  İki kanal için kaynak ≈ 60 A verebilmelidir.
- İki kanal aynı 12 V kaynaktan beslenirse **çıkış eksileri ortak olur**: kanalları **seri bağlamayın** (120 V için ayrı, izole
  kaynaklar gerekir). Çıkış eksisi şönt üzerinden geçer, şaseye bağlanmaz.
- Yazılımsal güç (W) sınırı yoktur; 60 V × 11 A gibi aşırı ayarlarda LM5118'in tepe akım koruması devreye girer (hiccup).
- Simülasyon ve gerçek ölçüm henüz yapılmadı. Ölçüm sonuçları ve olası düzeltmeler sonraki sürümlerde eklenecektir.

---

## KiCad
- KiCad 10 ile `lab_guc_kaynagi_lm5118.kicad_pro` dosyasını açın (KiCad 7/8 bu dosyaları açamaz).
- Karta özel footprint'ler ve 3D modeller `kutuphane/lab_psu.pretty` ve `kutuphane/lab_psu.3dshapes` altındadır; proje
  kütüphane tablosu (`fp-lib-table`) bunları otomatik bulur. Semboller şemaya gömülüdür; diğer parçalar KiCad'in standart
  kütüphanelerindendir.
- Tasarım kuralları `lab_guc_kaynagi_lm5118.kicad_dru` içindedir: hat ≥ 0,5 mm (yalnız LM5118'in 0,65 mm adımlı pinlerinde
  0,4 mm), dolgu–yol ≥ 1,0 mm, tam (termalsiz) dolgu bağlantıları.
- **DRC 0 hata / 0 uyarı / 0 bağlantısız, ERC 0, şema–kart uyumu tam** (Rev 3.2).

## Sürüm geçmişi
- **Rev 3.2** (Kasım 2026): tek katman üretim sürümü — 13 adet 0 Ω SMD köprü, 8 üst yüz tel köprüsü, ortak soğutucu
  (ARMA 981AS105), güç dönüşlerinde maske açıklıkları, serigrafi düzenlemesi.
- Rev 2.x: iki katmanlı ara sürümler (Degson bariyer klemensler, 4 telli pot kopma kilidi, termostat girişi, giriş TVS,
  mini bıçak sigortalar, 0603 SMD standardı).

## Lisans
Bu donanım tasarımı **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P v2)** ile lisanslanmıştır, bkz. [LICENSE](LICENSE).

> **Uyarı:** Kartta 60 V DC'ye kadar gerilim ve 30 A'e varan akım bulunur. Tasarım olduğu gibi, hiçbir garanti olmaksızın
> paylaşılmıştır; kurulum ve kullanım sorumluluğu kullanıcıya aittir.

İzan Mekatronik — https://www.izanmekatronik.com.tr
