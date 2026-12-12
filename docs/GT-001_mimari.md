# GT-001 — Mimari ve IC Seçimi (Rev C)

> Kart 3 · input-protection · Rev A 11.12.2026 · Rev B 12.12.2026 · **Rev C 12.12.2026**
> Rev B: blok sırası LTC4364 topolojisine göre düzeltildi · M2 100 V sınıfı · D4 (SOURCE kenetleme) · G3 −32 → −28 V · R_SNS ve EMI filtresi.
> **Rev C:** M1 IXFA80N25X3 → **IPB200N25N3 G** (NRND + LTspice modeli yok) · M2'nin ~30 mV regülasyonu G2'ye işlendi · HGATE seri 10 Ω · OV pini gerekçesi.

## Blok şeması

```
J1 ─► TVS1 ─► M1 ──●── M2 ─► R_SNS ─► L ──┬──┬──► J2 → Kart 2
     SMCJ120CA  surge │  ideal          15 mΩ  1.5µH│  │
     (çift yönlü)  (HGATE)│ (DGATE)                C  C_d+R_d
                      D4 SOURCE                4×10µF 47µF+0.18Ω
                    SMBJ30A
            └──────── U1 LTC4364-2 ────────┘
```

## Blok sırası ve gerekçeler

| Sıra | Blok | Gerekçe |
|---|---|---|
| 1 | TVS1 (çift yönlü) | Pasif, ns tepki → ±250 V spike'ı ilk karşılar. Çift yönlü: tek yönlü TVS ters bağlı aküde ileri iletip aküyü kısa devre eder; G5 negatif spike'ı da kapsar. |
| 2 | M1 — surge FET (HGATE) | 100 V / 50 ms surge'de lineer bölgede çıkışı ≤ 40 V'ta kenetler; açılışta inrush'ı sınırlar; aşırı akımda akımı sınırlar. |
| 3 | SOURCE düğümü + D4 | M1 ve M2'nin source'ları ortak (LTC4364 SOURCE pini). Ters girişte M1 body diyotu iletir, SOURCE eksiye iner; D4 bunu IC'nin −40 V sınırının üstünde tutar. |
| 4 | M2 — ideal diyot (DGATE) | Ters akımı bloklar (G3); hızlı negatif olayda µs-altı kapanır. |
| 5 | R_SNS | Akım sınırı ölçümü (LTC4364 SENSE–OUT). |
| 6 | EMI filtresi (L, C, C_d + R_d) | Buck'ın 400 kHz gürültüsünü baraya kaçırmaz (G8). Surge stopper arkasında C'ler ≤ 40 V görür. Middlebrook etkileşimi doğrudan filtre çıkışı ↔ buck girişi. |

**Ders (Rev B):** İlk kavramsal sırada "ters koruma FET'i önce" denmişti. LTC4364'ün typical application'ı sırayı belirledi: surge FET'i önde, ideal diyot arkada, source'lar ortak. Seçilen IC'nin topolojisi mimarinin bir parçasıdır.

## TVS — SMCJ120CA

**V_RWM > 100 V zorunlu.** TVS surge'de iletirse (ör. V_BR = 40 V, kaynak 0.5 Ω): I = 120 A → E = 40 × 120 × 0.05 = **240 J** ≫ SMC paket kapasitesi (~1–2 J).

V_BR sıcaklık katsayısı ≈ +%0.1/°C → −40 °C'de **%6.5 düşer**.

| Parça (Littelfuse SMCJ, 1500 W) | V_BR min @ 25 °C | @ −40 °C | 100 V surge payı | V_C @ I_PP |
|---|---|---|---|---|
| SMCJ100CA | 111 V | 103.8 V | %3.8 ❌ | 162 V |
| SMCJ110CA | 122 V | 114.1 V | %14 | 177 V |
| **SMCJ120CA** | 133 V | 124.4 V | **%24** | 193 V |

M1 gerilim sınıfı: pozitif spike'ta M1 kenetleme yaparken V_DS ≈ 193 − 40 ≈ 153 V; %80 derating ile 250 V sınıfı. (110CA ve 120CA aynı FET sınıfını gerektirdiğinden 120CA'nın ek payı bedelsiz.)

## Ters koruma topolojisi — değerlendirilen seçenekler

| | Topoloji | Sonuç | Gerekçe |
|---|---|---|---|
| — | Seri Schottky | ❌ | 2 A × 0.5 V = 1 W; düşüm G2'yi 3× aşar; 85 °C ortamda ~165 °C. |
| B | LT4363 + pasif P-FET/zener | ❌ | 250 V P-FET'in en iyisi IRFI9634GPBF, R_DS(on) = 1 Ω → 2 A'de 2 V, 4 W. P-kanal R_DS(on) dezavantajı yüksek gerilimde büyür. |
| C | LT4363 + back-to-back N-FET (ortak gate) | ❌ | Negatif spike'ta FET'ler açıkken çıkış C'leri ters yönde boşalır (yüzlerce A); LT4363 akım sınırı yalnız ileri yönde. |
| D | GND hattında N-FET (low-side) | ❌ | Ters polaritede kart GND'si şasiye göre yüzer → PG/FLT ile bağlı MCU zarar görür, koruma sinyal hattından delinir. |
| **A** | **LTC4364-2** (surge stopper + ideal diyot) | ✅ | Tek IC, iki N-FET; ideal diyot ters akımı hızlı algılayıp keser. -2: otomatik yeniden deneme (G6). |

## IC karşılaştırması

| Kriter | LT4363 | LTC4380 | **LTC4364** | LM74800-Q1 |
|---|---|---|---|---|
| Surge kenetleme (G4) | ✅ | ✅ | ✅ | ❌ aşırı gerilimde **keser** |
| Yük için ters polarite (G3) | ❌ ek FET | ❌ ek FET | ✅ ideal diyot | ✅ |
| Fault timer (G6) | ✅ | ✅ | ✅ | — |

- "Reverse input protection to −60 V" ifadesi **IC pinlerini** korur, yükü değil.
- Kesme (cutoff) ≠ kenetleme (clamp): G4 yükün beslenmeye devam etmesini ister.

## G3 revizyonu: −32 V → −28 V

LTC4364 SOURCE pini abs. max −40 V. D4, ters bağlı akü sürekli durumunda **susmalı** (iletirse akü M1 body diyotu + D4 üzerinden kısa devre olur), negatif spike'ta SOURCE'u −40 V'tan önce yakalamalı. −32 V ile pencere (soğukta V_BR,min > 32 V ve V_C < 40 V) standart TVS toleranslarına sığmıyor. Ters bağlı akünün nominal değeri 28 V → **G3 = −28 V**, D4 = SMBJ30A.

## Seçilen ana parçalar

| Ref | Parça | Not |
|---|---|---|
| TVS1 | SMCJ120CA | çift yönlü, 1500 W |
| U1 | LTC4364-2 (MSOP-16) | otomatik yeniden deneme; UV → VCC, OV → GND |
| M1 | **Infineon IPB200N25N3 G** | 250 V, ≤ 20 mΩ, D2PAK, T_j 175 °C, LTspice Level 3 modeli |
| M2 | BSC070N10NS5ATMA1 | 100 V, 7 mΩ, Q_G 30 nC, SuperSO8 |
| D4 | SMBJ30A | SOURCE negatif kenetleme (V_C < 40 V sim'de doğrulanacak) |
| R_SNS | 15 mΩ, %1, 1206 | I_LIM 2.87–3.8 A |
| L1 | Coilcraft XGL4020-152MEC | 1.5 µH, 80 V |
| C | 4 × 10 µF / 100 V / X7R / 1210 | |
| C_d + R_d | Panasonic EEH-ZC1J470P + 0.18 Ω | sönümleme kolu |

## M1 değişikliği (Rev C)

| | IXFA80N25X3 (Rev B) | **IPB200N25N3 G (Rev C)** |
|---|---|---|
| R_DS(on) max | 16 mΩ | 20 mΩ (G2: +8 mV) |
| T_j,max | 150 °C | **175 °C** |
| FBSOA eğrileri | 25 µs – 1 ms | **10 ms + DC** dahil |
| LTspice modeli | yok | **var** (Level 3, Tj/Tcase termal düğümleri) |
| Yaşam döngüsü | **NRND** (yeni tasarımda önerilmez) | aktif (teyit edilecek) |

Gerekçe: NRND parça savunma ürünlerinin uzun destek süresiyle bağdaşmaz; ayrıca surge/SOA davranışını simülasyonda kalıp sıcaklığıyla görebilmek için üretici modeli gerekli.

## OV pini neden kullanılmıyor

Fixture'da OV ≈ 60 V'ta tetikleniyor. OV tetiklenince M1 kapanır → **kesme**. G4 ise surge boyunca yükün beslenmeye devam etmesini (**kenetleme**) ister. Bu yüzden OV → GND. Uzun aşırı gerilimde kapanmayı fault timer (G6) zaten sağlıyor: "önce kenetle, FET ısınırsa kes".

Hesap ayrıntıları: `GT-001_el_hesabi.md`.
