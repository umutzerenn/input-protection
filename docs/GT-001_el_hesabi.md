# GT-001 — El Hesabı

> Kart 3 · input-protection · 11–12.12.2026 · **Rev C 16.12.2026:** M1 SOA grafiği, G1 2 → 1 A, G4 surge yükü ≤ 0.5 A, R_SNS 33 mΩ, TVS1/D4 ters seri, D5, iki aşamalı timer.
> 1. ve 2. bölüm ilk tasarım akımı olan 2 A ile yapılmıştır; 1 A'de sonuçlar daha rahattır.
> Her bölüm: **Neden** (hangi soru) → **Gerekli çünkü** (hangi G riske girer) → **Hesap** → **Karar**.

## Hesap haritası

| Blok | Soru | Gereksinim | Karar |
|---|---|---|---|
| Ters koruma tipi | Schottky yeterli mi? | G2 | MOSFET + kontrolcü |
| R_DS(on) bütçesi | FET'ler ne kadar iyi olmalı? | G2 | ≤ 37.5 mΩ/FET, hedef 10–15 mΩ |
| TVS1 | Surge'de iletebilir mi, soğukta? | G4, G5, G9 | SMCJ120A |
| M1 gerilim + SOA | M1 surge'ü sağ atlatır mı? | G4, G9 | IPB200N25N3 G, surge yükü ≤ 0.5 A |
| M2 | Negatif spike'ta yeterince hızlı kapanır mı? | G3, G5 | BSC070N10NS5 |
| D4 | SOURCE pini −40 V'u aşar mı? | G3, G5 | SMBJ28A (TVS1 ile ters seri), G3 −28 V |
| R_SNS | Kart hangi akımda kendini korur? | G1, G9 | 33 mΩ |
| VCC koruması | IC'nin besleme pini 100 V'u atlatır mı? | G4, G5 | D5 400 V + 2.2 kΩ 1206 + 68 V 1.5 W zener |
| FB bölücü | Çıkış her kartta ≤ 40 V mu? | G4 | 294 kΩ / 10 kΩ |
| C_TMR | Timer 50 ms'ye izin verip uzununu kesiyor mu? | G6, G9 | 1.5 µF |
| C_HGATE | Açılış akımı ≤ 1 A mi? | G7 | 6.8 nF / 100 V |
| EMI filtresi | 40 dB @ 400 kHz + kararlılık | G8 | 1.5 µH, 4 × 10 µF, 47 µF + 0.18 Ω |

## 1. Ters koruma — Schottky

- **Neden:** En basit ters koruma seri diyot. Yeterli mi?
- **Hesap:** P = 2 A × 0.5 V = **1 W**; düşüm 0.5 V > G2 (150 mV). SMB pakette θJA ≈ 80 °C/W → 85 °C ortamda ≈ 165 °C.
- **Karar:** MOSFET tabanlı (ideal diyot). Kayıp I²·R_DS(on).

## 2. R_DS(on) bütçesi (G2)

- 150 mV / 2 A = 75 mΩ toplam → seri 2 FET → **37.5 mΩ/FET**. Sıcakta ≈ 1.5× → 25 °C max ≤ 25 mΩ. Filtre, R_SNS, konnektör ve bakır da aynı bütçeden → hedef 10–15 mΩ/FET.

## 3. TVS1 — SMCJ120A (ilk seçim: çift yönlü SMCJ120CA)

- **Neden:** TVS spike'ı yutmalı, ama 50 ms'lik 100 V surge'de iletmemeli.
- **Hesap:** İletirse (V_BR = 40 V, kaynak 0.5 Ω) I = 120 A, E = 40 × 120 × 0.05 = **240 J** ≫ ~1–2 J → **V_RWM > 100 V**. Soğukta V_BR −%6.5: SMCJ100CA 103.8 V (%3.8 pay ❌), 110CA 114.1 V (%14), **120CA 124.4 V (%24)**.
- **Karar:** 120 V sınıfı (V_C 193 V); D4 ile ters seri bağlandığı için tek yönlü **SMCJ120A**. Gerilim sınıfı 250 V FET'i 110CA'da da gerektirdiğinden ek pay bedelsiz.

## 4. M1 — surge FET (IPB200N25N3 G; ilk seçim IXFA80N25X3)

**Roller:**

| Olay | M1 | M2 |
|---|---|---|
| Normal (28 V) | tam açık | ~30 mV'ta regüle |
| +100 V surge | **lineer**, V_DS 62 V; 2 A'de 124 W, **0.5 A'de 31 W** | iletimde |
| +spike (en çok 193 V) | lineer/kısa, V_DS ≲ 165 V | iletimde |
| Negatif spike / ters | body diyot iletir | **kapalı**, V_DS ≲ 80 V |
| Açılış | **lineer**, 28 V → 0 | iletimde |

- **Gerilim:** V_C / 0.8 = 193 / 0.8 = 241 V → **250 V**. Gerilim sınıfı ihtiyaca yakın seçilir (R_DS(on) ≈ V_DS^2.5; 500 V parça ≈ 5.7× kötü).
- **Hangi olay boyutlandırıyor:** Surge 120 W × 50 ms = **6 J** ≫ inrush ½CV² = ½ × 100 µF × 28² = **39 mJ**.
- **İlk seçim IXFA80N25X3 için yapılan SOA (yöntem kaydı):** FBSOA (Fig. 14) yalnız 25 µs / 100 µs / 1 ms; 1 ms @ 60 V ≈ 40 A; ~150 V'ta Spirito kırılması. 50 ms için Z_th(JC) (Fig. 15, tek darbe) **0.27 K/W** → P_izin = (150 − 85) / 0.27 = **240.7 W** vs 124 W → ~2× pay; T_j ≈ 118 °C.
- **Değişiklik:** IXFA80N25X3 **NRND** + LTspice modeli yok → **IPB200N25N3 G** (250 V, ≤ 20 mΩ, T_j,max 175 °C, FBSOA'da 10 ms ve DC eğrileri, Infineon Level 3 modeli).
- **IPB200N25N3 G, adım 1 — T_j hesabı (2 A):** 62 V × 2 A = 124 W; 85 + 124 × 0.5 K/W (R_θJC max) = **147 °C** < 175 °C, pay 28 °C. Tek başına "geçer" diyor.
- **Adım 2 — SOA grafiği (62 V, T_C = 25 °C; ekran görüntüsünden ölçüldü, ±%10):** T_C = 85 °C çarpanı (175 − 85) / (175 − 25) = **0.6**.

| Eğri | 25 °C | 85 °C | 2 A | 0.5 A |
|---|---|---|---|---|
| 10 ms | ~2.5 A | ~1.5 A | ❌ | ✅ |
| 50 ms (tahmin) | ~0.9 A | ~0.5 A | ❌ | sınır |
| DC | ~0.84 A | **~0.5 A** | ❌ | sınır |

- Eğriler sabit güçten dik düşüyor (62 V'ta DC yalnız ~50 W): **hot spot** bölgesi. T_j hesabı bunu görmez.
- **Karar:** M1 kalır, **G4 yükü surge'de ≤ 0.5 A**. Kart 2 surge'de 10.5 W / 38 V = **0.276 A** çeker → DC sınırına göre **1.8× pay**, süreden bağımsız. 0.5 A'de T_j = 85 + 31 × 0.5 = **100.5 °C**. Reddedilen seçenek: 62 V / 50 ms'de ≥ 3.3 A veren 250 V linear FET (pahalı, gerçek yük gerektirmiyor).
- **Surge başlangıcı:** V_DS ~70 V'a çıkar ve çıkış 28 → 38 V dolarken ~94 µF × 2.9 V/ms ≈ 0.27 A (en kötü ~0.5 A) eklenir; ~3 ms'lik bu süre için SOA sınırı ~2.6 A (85 °C, tahmin) ✅.
- **Sınırlamalar:** (1) Z_th(JC) kılıfı sabit varsayar → GT-003'te M1 altına geniş bakır + via. (2) SOA değerleri grafikten okunmuştur, 50 ms eğrisi yoktur. (3) Fault timer süreyi sınırlar.

## 5. M2 — ideal diyot FET (BSC070N10NS5)

- **Gerilim:** LTC4364 topolojisinde M2 en fazla ≈ V_OUT (40 V) + |SOURCE| (40 V) ≈ 80 V görür → **100 V**. (A4 sim: 66.9 V.)
- **Kriter = kapanma hızı:** DGATE ters akımda 130 mA ile çekilir → t ≈ Q_G / I. 1.5 mΩ'luk FET (Q_G ≈ 170 nC) → **1.3 µs**; kapanana kadar ~68 V birkaç mΩ + on nH üzerinden boşalır (di/dt ~1.4 A/ns → yüzlerce A). BSC070N10NS5 (Q_G 30 nC) → **0.23 µs**.
- **FOM:** R_DS(on) × Q_G ≈ sabit (aynı teknoloji) → düşük Q_G için R_DS(on)'dan bilinçli taviz. 2 A'de 7 mΩ → 14 mV.
- Alternatif (aynı footprint): BSC085N10NS5 (8.5 mΩ, 26 nC).

## 6. D4 — negatif kenetleme (SMBJ28A) ve G3 revizyonu

- **Neden:** Ters girişte M1 body diyotu iletir, SOURCE girişi izler; LTC4364 SOURCE abs. max −40 V.
- **Pencere:** Ters bağlı akü sürekli → D4 susmalı. Negatif spike → SOURCE > −40 V.
- −32 V ile standart toleranslar sığmıyor → **G3 = −28 V** (ters bağlı akünün nominal değeri).
- **Bağlantı:** D4 tek başına SOURCE'ta çalışmaz (bkz. mimari Rev D) → girişte TVS1 ile ters seri.
- **SMBJ28A:** V_BR 31.1–34.4 V. −40 °C'de 29.1 V > 28 V ✅ (pay %4). 85 °C'de en çok 36.5 V.
- **Spike akımı:** 15 mJ (MIL-STD-1275D) ve 100 Ω kaynak varsayımıyla tepe ≈ (250 − 38) / 100 ≈ 2.1 A → giriş ≈ −(36.5 + 0.8 + 2.1 × 0.83) ≈ **−39 V**. Sim: −39.3 V, 1.9 A.
- **Sınır:** D4 akımı ~3.2 A'i, yani kaynak direnci ~65 Ω'un altını geçerse −40 V aşılır.

## 7. R_SNS — akım sınırı (33 mΩ)

- **Neden:** Normal yükte kapanmamalı, kısa devrede M1'i korumalı.
- Datasheet ΔV_SNS (−40…125 °C): **43 / 50 / 57 mV**; foldback (OUT 0–1.5 V): **18 / 25 / 32 mV**.

| R_SNS | I_LIM,min | I_LIM,max | Sert kısa devre max | Sonuç |
|---|---|---|---|---|
| 15 mΩ (ilk seçim) | 2.87 A | 3.80 A | 2.13 A | ❌ yumuşak kısa devrede SOA |
| 20 mΩ | 2.15 A | 2.85 A | 1.60 A | ❌ SOA sınırında |
| **33 mΩ** | **1.30 A** | **1.73 A** | **0.97 A** | ✅ |
| 40 mΩ | 1.08 A | 1.43 A | 0.80 A | ❌ açılışta yükü kesebilir |

- **En zor durum yumuşak kısa devredir:** V_OUT foldback sınırının (~1.5 V) hemen üstünde kalır, akım yarıya inmez, V_DS ≈ 28–30 V. Timer aşırı akımda hızlı dolduğu için süre en kötü ~26 ms; bu sürede M1 sınırı ~2.8 A (85 °C, grafikten tahmin) > 1.73 A ✅.
- **Alt uç:** açılışta inrush 0.52 A + Kart 2 ~0.63 A ≈ 1.15 A < 1.30 A ✅.
- **Bedel:** **G1 2 A → 1 A.** Kart 2 en çok 0.58 A (18 V), UVLO kenarında 0.71 A çeker.
- **Karar:** 33 mΩ, %1, 1206. Kayıp 1 A'de 33 mW.

## 8. VCC koruması

- **Neden:** VCC çalışma 4–80 V, abs. max 100 V; TVS sonrası giriş 193 V'a çıkabilir.
- Surge: I_R4 = (100 − 68) / 2.2 kΩ = **14.5 mA** → P_R4 = 0.465 W (50 ms, 23 mJ) → darbe kapasitesi açısından yeterli. **Asıl sınır gerilim:** spike'ta R4 uçlarında 193 − 68 = 125 V > 0603 max çalışma gerilimi (50–75 V) → **1206 pulse-proof**.
- D1: P = 68 V × 14.5 mA ≈ **1 W** (50 ms, tekrarlayabilir) → **68 V 1.5 W SMA zener**.
- **Ters akü (sürekli):** D1 ileri iletir → R4'te 27.3 V, 12.4 mA, **0.34 W** > 0.25 W ❌ → girişten R4'e seri **D5**. Ters gerilim en kötü 28 − (−193) = 221 V (D4 sonrası gerçek ~70 V) → **400 V** silikon.
- **Karar:** D5 = 400 V / 1 A SMA (aday S1G) · R4 = 2.2 kΩ 1206 pulse-proof · C1 = 0.1 µF 100 V · D1 = 68 V 1.5 W SMA (ör. 1SMA5945BT3G).
- **Ders:** Dirençte üç sınır: sürekli güç, darbe enerjisi, gerilim. Her parça **bütün** olaylarda (surge, spike, ters akü) kontrol edilir.

## 9. FB bölücü — kenetleme gerilimi

- **Neden:** G4: çıkış **her kartta** ≤ 40 V; ayrıca normal 32 V'ta kenetlemeye girmemeli.
- V_FB = 1.22 / 1.25 / 1.28 V. Nominal 40 V → 310 kΩ (E96 309k) → WCA max **41.6 V ❌**.
- Kısıt: 1 + 1.01·R_üst / 9.9k ≤ 40 / 1.28 → R_üst ≤ 296.5 kΩ → **294 kΩ**.
- **294k / 10k (%1):** V_CLAMP **36.4 / 38.0 / 39.7 V** → G4 ✅, 32 V üstünde 4.4 V pay ✅.

## 10. C_TMR — fault timer (iki aşamalı)

- **Mekanizma:** Arızada TMR pini akımla dolar; 1.25 V'ta FLT düşer, 1.35 V'ta M1 kapanır.

| Olay | Akım | 1.25 → 1.35 V |
|---|---|---|
| Aşırı gerilim | 2 µA + 0.644 µA/V × (V_CC − V_OUT − 0.5) | sabit 5 µA (3–7) |
| Aşırı akım | 10 µA + 3.36 µA/V × (V_CC − V_OUT − 0.5) | aynı hızla devam |

- **Tuzak:** V_CC, D1 ile ~68 V'ta kenetli → timer 30 V görür, M1'in gerçek V_DS'i 62 V. Bu yüzden SOA gerçek V_DS ile kontrol edildi.
- **Surge (1.5 µF, ΔV = 30 V → tipik 20.7 µA):** 1.25 V'a 91 ms + uyarı süresi. Sim: kısmanın başlamasından ~110 ms sonra kapanma. Tolerans uçları (C −%15/+%10, akım ve eşik uçları): **~74 ms … ~195 ms**.
- **Alt sınır:** ≥ 50 ms ✅. 1.2 µF'ta ~59 ms, 1.0 µF'ta ~49 ms ❌.
- **Üst sınır:** M1 surge'de DC SOA'sına göre onaylı (Bölüm 4), süre kısıt değildir.
- **Kısa devre (32 V giriş):** ~107 µA → 1.5 µF × 1.35 V / 107 µA ≈ **19 ms** (sim 19.4 ve 21.6 ms).
- **Soğuma (-2 sürümü):** 63 × C_TMR × 1.2 V / 2 µA = **~57 s**, sonra otomatik yeniden deneme. 1.2 µF yalnız 11 s kazandırır, erken kapanma payını yer → **1.5 µF** kalır.

## 11. C_HGATE — inrush

- M1 açılışta source follower: dV/dt = I_HGATE / C_HGATE → I_inrush = C_OUT × I_HGATE / C_HGATE. I_HGATE = 10 / 20 / 30 µA.
- G7 (100 µF, ≤ 1 A): C ≥ 100 µF × 30 µA / 1 A = 3 nF → tolerans ile ≥ 3.5 nF. Datasheet alt sınırı **6.8 nF** bağlayıcı.
- 6.8 nF: tipik 94 µF × 2.9 V/ms = **0.27 A** (sim 0.279 A); en kötü I_inrush **0.52 A** ✅; en yavaş rampa 1.28 V/ms → 28 V'a ≈ 22 ms.
- Gerilim sınıfı: HGATE ≈ SOURCE + 12 V ≈ 44 V → **100 V**.
- **Karar:** 6.8 nF X7R 100 V 0603 + **seri 10 Ω** (datasheet fixture'ındaki R4; gate kondansatörünün arızada M1 kapanmasını yavaşlatma etkisini sınırlar).

## 12. EMI filtresi

### 12.1 Negatif giriş direnci ve Middlebrook
- Buck sabit güç çeker: I = P / V → dV/dI = −V² / P → **negatif artımsal direnç**. LC filtre + negatif direnç = osilatör.
- |R_in| = V² / P: 18 V → **30.9 Ω** (en kritik), 32 V → 97.5 Ω.
- Hedef: |Z_out,filtre|_tepe ≤ ⅓ × 30.9 ≈ **10 Ω**.

### 12.2 Rezonans ve değerler
- 2. derece: f₀ üstünde 40 dB/dekad → 400 kHz'te 40 dB için **f₀ ≤ 40 kHz**; hedef ~30 kHz.
- C = 22 µF → L = 1 / ((2π·30 kHz)² × 22 µF) = **1.28 µH** → **1.5 µH** (f₀ ≈ 27.7 kHz).
- Z₀ = √(L/C) = **0.241 Ω**. Sönümsüz: R_kayıp ≈ 13 mΩ → Q ≈ 18.5 → tepe ≈ 4.5 Ω; DC bias ile C ≈ 11 µF → ≈ 8.9 Ω → sınırda. Daha iyi bileşen = daha yüksek Q = daha kötü kararlılık → **sönümleme şart**.

### 12.3 Sönümleme (paralel R_d–C_d, Erickson optimumu)
| n = C_d/C | C_d | R_d,opt | Tepe | Toplam C (+ Kart 2) |
|---|---|---|---|---|
| 4 | 88 µF | 0.15 Ω | 0.21 Ω | 117 µF ❌ G7 |
| **2** | **47 µF** | **≈ 0.22 Ω** | **≈ 0.34 Ω** | 76 µF ✅ |

- C_d tipi: alüminyum elektrolitiğin ESR'ı −40 °C'de 5–10× artar → **hibrit polimer** + ayrı R_d (sıcaklıkla kararlı).

### 12.4 Parçalar
- **C:** çıkış max 39.7 V → 50 V'ta %79, 100 V'ta %40 → **100 V**. 10 µF/100 V/1210 en kötü: 10 × 0.6 (DC bias) × 0.85 (sıcaklık) = 5.1 µF. Asıl gereksinim f₀ ≤ 40 kHz: **4 adet** → 20.4 µF, L −%20 = 1.2 µH → f₀ ≈ 32 kHz ✅. G7: 0 V'ta 40 + 47 + 6.7 = 93.7 µF ≤ 100 ✅.
- **L:** (15 mΩ dönemine göre) I_sat ≥ I_LIM,max / 0.8 = 3.8 / 0.8 ≈ 5 A; 33 mΩ ile I_LIM,max 1.73 A, pay çok rahat; DCR ≤ 20 mΩ; ekranlı; gerilim sınıfı ≥ 40 V. **Coilcraft XGL4020-152MEC** (1.5 µH, DCR ≤ 14.3 mΩ, I_sat 5.3 A @ %20, 0–80 V, 4 × 4 × 2.1 mm). Elenen XFL4020-152: I_sat sıcakta ~3.5 A, çalışma gerilimi 0–20 V.
- **C_d:** 39.7 / 63 = %63 → 63 V. **Panasonic EEH-ZC1J470P** (hibrit polimer, 47 µF, 63 V, ESR 40 mΩ @ 100 kHz, −55…125 °C, AEC-Q200).
- **R_d:** 0.22 − 0.04 = **0.18 Ω**, %1, 0805.

### 12.5 Doğrulama (A7, C = 20.4 µF)

| | R_d = 0.18 Ω | Söndürme kolu yok |
|---|---|---|
| Z_out tepe | **0.30 Ω** (−10.4 dBΩ, ~20 kHz) | 5.1 Ω (+14.2 dBΩ, ~29 kHz) |
| 400 kHz kaçak | **−45.7 dB** | −45.7 dB |

L + C gürültüyü bastırır, R_d salınımı söndürür. L −%20 ile kaçak ≈ −43.8 dB (hesap).

## 13. G2 bütçesi (1 A, 25 °C, en kötü)

| Eleman | Değer | Düşüm |
|---|---|---|
| M1 (IPB200N25N3 G) | 20 mΩ max | 20 mV |
| M2 (ideal diyot) | **regülasyon ≈ 30 mV** (R_DS(on) değil) | 30 mV |
| R_SNS | 33 mΩ | 33 mV |
| L1 | 14.3 mΩ | 14 mV |
| **Toplam** | | **≈ 97 mV** ✅ (≤ 150) |

**M2 notu:** LTC4364 ideal diyot FET'ini tam açmaz; SENSE–SOURCE düşümünü ~30 mV'ta regüle eder. Böylece ters akım başlamadan (akım yön değiştirmeden) tepki verebilir. M2'nin bütçeye maliyeti R_DS(on) × I (≈ 14 mV) değil, sabit ≈ 30 mV. (A1 simülasyonunda fark edildi.)

**A1 simülasyonu (tipik, 27 °C, filtre bobini hariç, 2 A ve 15 mΩ ile):** 90.5 mV. R_SNS ve G1 değişince tekrar koşulmadı; yukarıdaki en kötü durum hesabı geçerlidir. Fixture FET'leriyle 232 mV, yalnız M2 değişince 202 mV — FET seçiminin etkisi.

Konnektör + bakır için ≈ 50 mV pay.

## 14. Küçük kararlar

| Konu | Karar |
|---|---|
| FLT | Open-drain konnektöre; pull-up alıcı kartta (Kart 2 PG kararıyla aynı). Kart üstü 100 kΩ DNP. |
| J1 | 2 pin, ≥ 5 A, ≥ 250 V, polarize |
| J2 | VIN, GND, FLT — Kart 2 J1 ile aynı aile |
| U1 paketi | MSOP-16 |
| UV / OV | Kullanılmıyor: UV → VCC (Kart 2'nin UVLO'su var), OV → GND (OV tetiklenirse M1 kapanır = kesme → G4'ü bozar) |
| Girişte HF seramik | 100 nF / 250 V / 1206, J1 dibinde |
| Şematik isimleri | Sim'deki referanslar fixture'dan gelir (ör. R3 = R_SNS, C1 = C_HGATE); GT-002'de yeniden verilecek |

## 15. Bilinen sınırlamalar

Güncel liste: `GT-001_tasarim_notu.md`, "Bilinen sınırlamalar".
