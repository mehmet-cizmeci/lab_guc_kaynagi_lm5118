# Montaj rehberi — tel köprüler ve soğutucu (Rev 3.2, tek taraflı kart)

Kart tek taraflı: bakırın tamamı **alt yüzde**. Üst yüzde yalnız tel köprüler var. Her köprünün iki ucu
aynı nette; telin izleyeceği yol **üst serigrafide çizili** (W numarası yanında).

## 1. Tel tipleri

| Tip | Tel | Delik | Ped | Adet | Toplam boy (uç payı dahil) |
|---|---|---|---|---|---|
| İnce | 0.5 mm tek damarlı bakır, PVC kılıflı (telefon / wire-wrap teli, AWG 24) | 0.6 mm | 1.2 mm | 6 | 13 cm (2 kart: 26 cm) |
| Kalın | 1.5 mm tek damarlı bakır (≈1.8 mm², AWG 15) + makaron (ısıyla daralan kılıf) | 1.6 mm | 2.8 mm | 2 | 6 cm (2 kart: 11 cm) |

**Ek teller (köprü listesinde W numarası yok):**

| Yer | Tel | Not |
|---|---|---|
| D1 anot bacakları 1 ↔ 3 (üst yüz) | 1.5 mm tek damarlı + makaron | Orta bacağa (2) değmeden; footprint pad 1–3 dahili bağlı |
| D2 anot bacakları 1 ↔ 3 (üst yüz) | 1.5 mm tek damarlı + makaron | Aynı |
| RJ1–RJ13 (alt yüz, SMD) | 0 Ω direnç: 2512 = 25121WJ0000T4E (RJ1–RJ6, RJ12), 1206 = RC3216J000CS (RJ7–RJ11, RJ13) | Aynı nette iki bakır adasını / izi birleştirir; alt yüze lehimlenir |

## 2. Montaj notları

1. **Önce tel köprüler**, sonra kısa parçalar (dirençler, kondansatörler), en son büyük parçalar (TO-247, klemens, toroid).
2. Her köprü **tek parça düz tel**: yatay, dikey ya da 45°; kıvrım yok, teller birbirini kesmez. Gergin ve karta yatık döşenir.
3. Kalın GND telleri **kısa ve karta yakın** olmalı (güç döngüsü). Makaron geçirin; uçlar alt yüzde pede lehimlenir.
4. **L1 toroidi 5–6 mm yalıtkan ara parça** (naylon ara parça / pul) üzerine silikonla yapıştırın; kartta toroid için delik yoktur. Altından tel köprüler geçer, toroid tellere değmemelidir.
5. Üstte teller birbirinin üzerinden geçebilir; bu yüzden ince tellerin hepsi kılıflı olmalı.
6. Montajdan sonra her köprüyü ölçün: uçlar arası direnç ≈ 0 Ω, komşu netlere kısa devre yok.

## 2a. Soğutucu (HS1) montajı — kural 4

Profil: **ARMA 981AS105** (Özdisan), 105 × 60 × 30 mm. Taban dikey; Q3, Q1, D1, Q2, D2 tablarına yaslanır, kanatlar kartın
alt kenarından ≈ 21 mm dışarı taşar. Soğutucu sol ucu kart x = 28 mm hizasında. Tablar farklı potansiyelde: **her parçaya
silikon ped (TO-247: HC-TO3P, TO-220: HC-TO220) + plastik burç (L-KLS8-0222-PTO-220A) + M3 vida**.

| Parça | Delik ekseni, soğutucu sol ucundan | Tab potansiyeli |
|---|---|---|
| Q3 (IRF2804, TO-220) | 6.1 mm | GİRİŞ– |
| Q1 (IRFP4310Z) | 23.7 mm | +12 V |
| D1 (MBR60200PT) | 41.7 mm | SW1 |
| Q2 (IRFP4310Z) | 61.7 mm | SW2 (≤60 V) |
| D2 (MBR60200PT) | 79.7 mm | ÇIKIŞ (≤60 V) |

1. Delik yüksekliğini parçayı karta oturtup soğutucuya yaslayarak işaretleyin; Ø2.5 delip M3 kılavuz çekin (taban ≈ 6 mm).
2. **Önce parçaları soğutucuya vidalayın** (ped + burç), sonra bacakları karta geçirip lehimleyin. TO-247 tabları
   Q3’ten ≈ 0.75 mm geride; bacaklar bu kadar esner, gerilmeden lehimlenir.
3. Her tabı soğutucuya karşı ölçün: **> 1 MΩ** (kısa devre yok). Soğutucu GND’ye bağlanmaz.
4. Soğutucuyu kutuya/şaseye sabitleyin; ağırlığı parça bacaklarına bindirmeyin. 300 W’ta **fan zorunlu** (J11 FAN 12V).

## 3. Köprü listesi

| Köprü | Net | Tip | Şekil | Yol boyu | Kesilecek tel | Uç 1 (x, y mm) | Uç 2 (x, y mm) | Not |
|---|---|---|---|---|---|---|---|---|
| W1 | GND | ince | düz, yatay | 10.2 mm | 20 mm | 22.60, 12.49 | 15.14, 19.38 | |
| W2 | GND | ince | düz, dikey | 8.3 mm | 18 mm | 37.00, 14.98 | 37.06, 23.24 | |
| W3 | /VREF | ince | düz, dikey | 9.6 mm | 20 mm | 43.10, 10.73 | 43.11, 20.30 | |
| W4 | /KAPAT | ince | düz, dikey | 14.1 mm | 24 mm | 60.42, 20.50 | 60.42, 34.56 | |
| W5 | GND | ince | düz, dikey | 3.8 mm | 14 mm | 62.84, 20.22 | 62.80, 23.98 | |
| W6 | GND | **kalın** | düz, yatay | 11.9 mm | 27 mm | 37.47, 63.17 | 49.22, 65.23 | |
| W7 | GND | **kalın** | düz, yatay | 13.1 mm | 28 mm | 49.54, 68.25 | 39.78, 76.93 | |
| W8 | /G1 | ince | düz, yatay | 24.1 mm | 34 mm | 47.27, 80.47 | 71.35, 80.47 | |

Koordinatlar KiCad kart koordinatıdır (sol üst köşe 0,0; x sağa, y aşağı).
