# GT-001 — Tasarım Notu (Rev A)

> Kart 3 · input-protection · 16.12.2026
> 28 V araç barası ile Kart 2 (28v-buck-5v) arasındaki giriş koruma kartı.
> Ayrıntı: `GT-001_mimari.md` (Rev D) · `GT-001_el_hesabi.md` (Rev C) · simülasyonlar `docs/sim/`

## 1. Gereksinim – doğrulama matrisi

| # | Gereksinim | Sonuç | Kanıt | Durum |
|---|---|---|---|---|
| G1 | 18–32 V, 0–1 A sürekli | Akım sınırı en az 1.30 A | Hesap | ✅ |
| G2 | Düşüm ≤ 150 mV @ 1 A | En kötü ≈ 97 mV | Hesap; A1 (2 A, 15 mΩ, bobinsiz): 90.5 mV | ✅ |
| G3 | −28 V sürekli, V_OUT ≥ −0.5 V | V_OUT ≈ 0 V, SOURCE −27.5 V | A2 | ✅ |
| G4 | +100 V / 50 ms, çıkış ≤ 40 V, yük ≤ 0.5 A | 38.0 V tipik, 39.7 V en kötü | A3 + hesap | ✅ |
| G5 | ±250 V / 70 µs, ≤ 15 mJ | SOURCE −39.3 V (sınır −40 V) | A4 | ✅ dar pay, koşullu |
| G6 | Uzun surge'de kapanma + yeniden deneme | Surge başından ~113 ms sonra kapanma; kısa devrede ~20 ms | A5; yeniden deneme datasheet'ten | ✅ (yeniden deneme simsiz) |
| G7 | Kondansatör dolum akımı ≤ 1 A (≤ 100 µF) | 0.28 A tipik, 0.52 A en kötü | A6 + hesap | ✅ |
| G8 | ≥ 40 dB @ 400 kHz, Z_out tepe ≤ 10 Ω | 45.7 dB, 0.30 Ω | A7 | ✅ |
| G9 | −40…+85 °C, SOA + T_j 85 °C'de | T_j ≤ 100 °C; SOA payı 1.8× (Kart 2 yükünde) | Hesap + A3, A5 | ✅ |
| G10 | Parça sınıfı −40…+125 °C | U1 sıcaklık sınıfı ve tam parça kodları seçilecek | – | ⏳ GT-002 |
| G11 | ≤ 40 × 30 mm | – | – | ⏳ GT-003 |

## 2. Gereksinim değişiklikleri

| # | Eski → yeni | Gerekçe |
|---|---|---|
| G1 | 2 A → **1 A** | Kısa devrede M1'in SOA'sı daha büyük R_SNS istiyor. Kart 2 en çok 0.58 A çeker (18 V). |
| G2 | @ 2 A → **@ 1 A** | G1 ile birlikte. |
| G3 | −32 V → **−28 V** | −32 V ile TVS toleransları LTC4364'ün −40 V sınırına sığmıyor. |
| G4 | yük 2 A → surge'de **≤ 0.5 A** | 62 V'ta M1'in DC SOA'sı ~0.5 A (85 °C). Kart 2 surge'de 0.276 A çeker. |
| G5 | enerji tanımsız → **15 mJ** | MIL-STD-1275D. 1275E (2 J) Rev B hedefi. |
| G7 | "açılış akımı" → **kondansatör dolum akımı** | Yük akımından ayrı tanımlandı. |

## 3. Simülasyon özeti

| Sim | Dosya | Koşul | Sonuç |
|---|---|---|---|
| A1 | `A1_drop_ourFETs.asc` | 28 V, 2 A, 15 mΩ | Düşüm 90.5 mV (fixture FET'leri: 232 mV) |
| A2 | `A2_reverse.asc` | −28 V sürekli | V_OUT −1.5 µV · SOURCE −27.46 V · R4 akımı 1 nA |
| A3 | `A3_surge_L0.asc` | 100 V / 50 ms, 0.5 Ω, 76 Ω yük | V_OUT 38.03 V · V_DS 70.3 V · T_j 97.6 °C |
| A4 | `A4_spike.asc` | ±250 V, 15 mJ, 100 Ω | + : V_OUT 29.1 V · − : SOURCE −39.3 V, V_GS 13.0 V, M2 V_DS 66.9 V |
| A5a | `A5_timer.asc` | 100 V / 160 ms | Kapanma 138 ms'de · TMR 1.35 V · T_j 99.8 °C |
| A5b | `A5_short.asc` | 32 V, 2.5 Ω kısa devre | 1.54 A · 21.6 ms'de kapanma · T_j 98.4 °C |
| A6 | `A6_inrush.asc` | 28 V ani takma, 94 µF | 0.279 A · 12.5 ms'de dolma · T_j 86.5 °C |
| A7 | `A7_filter.asc` | AC, C = 20.4 µF | −45.7 dB @ 400 kHz · Z_out tepe 0.30 Ω |

### A2 — Ters polarite
![A2](img/A2_reverse.png)

### A3 — Surge
![A3](img/A3_surge.png)

### A4 — Negatif spike
![A4](img/A4_spike_neg.png)

### A5 — Fault timer ve kısa devre
![A5a](img/A5_timer.png)
![A5b](img/A5_short.png)

1.33 Ω ile yapılan ilk koşuda çıkış foldback'te 1.02 V'ta kilitlendi (0.78 A, T_j 92.4 °C). En zor kısa devre tam kısa devre değil, foldback sınırının hemen üstüdür.

### A6 — Açılış
![A6](img/A6_inrush.png)

### A7 — EMI filtresi
![A7](img/A7_filter.png)

Söndürme kolu çıkarılınca tepe 0.30 Ω'dan 5.1 Ω'a çıkar, 400 kHz zayıflaması değişmez: L + C bastırır, R_d söndürür.

## 4. Simülasyonların yakaladığı hatalar

| Bulgu | Nasıl ortaya çıktı? | Düzeltme |
|---|---|---|
| R4 sürekli ters aküde 0.34 W | A2 hesap haritası | Seri diyot D5 |
| M1 2 A surge yükünde SOA dışında (T_j hesabı "geçer" diyordu) | A3 öncesi SOA grafiği | Surge yükü ≤ 0.5 A |
| 15 mΩ ile yumuşak kısa devre M1'i aşıyor | Kısa devre SOA'sı | R_SNS 33 mΩ, G1 1 A |
| D4 SOURCE'ta tek başına iletir | A4 kurulumu | TVS1 + D4 ters seri, girişte |
| Timer tek değil iki aşamalı | A5a, 13 ms fark | Süre aralığı ~74–195 ms |

## 5. Termal ve SOA (T_C = 85 °C)

| Durum | M1 gücü | T_j | SOA |
|---|---|---|---|
| Normal, 1 A | 20 mW | ~85 °C | – |
| Surge, 0.5 A | 31 W | 97.6 °C (sim) | DC sınırı ~0.5 A: 0.5 A'de paysız, Kart 2 yükünde (0.276 A) 1.8× |
| Yumuşak kısa devre, 1.54 A | ~43 W, ~22 ms | 98.4 °C (sim) | ~2.8 A sınırına karşı en kötü 1.73 A |
| Açılış | ~8 W tepe | 86.5 °C (sim) | rahat |

T_j değerleri kılıfın 85 °C'de kaldığını varsayar; GT-003'te M1'in altına bakır alanı ve via gerekir.

## 6. Bilinen sınırlamalar

1. **Negatif spike payı dar:** SOURCE −39.3 V, sınır −40 V. 100 Ω kaynak direnci varsayımdır; ~65 Ω'un altında sınır aşılır.
2. **A4 −250 V koşusu tamamlanmadı:** Çözücü spike'ın 8. µs'sinde durdu. Değerler tepe (~5 µs) geçtikten sonra ham veriden okundu.
3. **MIL-STD-1275E kapsam dışı:** 2 J'lük spike TVS1 ve D4'ü aşar.
4. **Surge yükü ≤ 0.5 A:** Daha çok çeken yük için M1 uygun değildir. Surge sırasında çıkış aşırı yüklenirse akım 1.73 A'e çıkabilir; bu iki arıza birlikte kapsam dışıdır.
5. **Yeniden deneme ~57 s sürer** ve simüle edilmedi. Bu sürede Kart 2 enerjisizdir.
6. **FET modeli:** A3–A6'da Infineon Level 0 elektrik modeli + üreticinin termal ağı (R_θJC max) kullanıldı; ayrıntılı Level 3 modeli yakınsamadı. Hot spot modellenmez, SOA grafikten kontrol edildi.
7. **SOA değerleri grafik okumasıdır**; 50 ms ve ~20 ms değerleri eğriler arası tahmindir.
8. **R4, 200 ms'den uzun süren 100 V girişte** sürekli ~0.46 W görür; bu süre kapsam dışıdır.
9. **Filtre simi parazitsizdir** (MLCC ESR/ESL, yerleşim). MIL-STD-461 CE102 sınırına karşı doğrulama yapılmadı.
10. **A3'te çıkışta 22 µF vardı**; gerçek ~94 µF'ın surge başındaki ek akımı hesapla kontrol edildi.
11. **Ani ters takma** (hızlı −28 V kenarı) ayrıca simüle edilmedi; A4'ün −250 V kenarı daha hızlı ve daha derindir, ama TVS'ler A2'de yoktu.

## 7. GT-002'ye devredilenler

- Referans isimleri: sim'deki adlar fixture'dan gelir, şematikte yeniden verilecek.
- U1 tam parça kodu: LTC4364-2, MSOP-16, −40…+125 °C veya üstü.
- D5 parça seçimi (400 V / 1 A SMA), M1 ve diğer parçaların yaşam döngüsü ve Özdisan durumu.
- FLT open-drain, J2'ye; kart üstü 100 kΩ pull-up DNP.
