# GT-001 — El Hesabı

> Kart 3 · input-protection · 11–12.12.2026 · **rev 12.12.2026 akşam:** M1 → IPB200N25N3 G, M2 30 mV regülasyonu, HGATE seri 10 Ω
> Her bölüm: **Neden** (hangi soru) → **Gerekli çünkü** (hangi G riske girer) → **Hesap** → **Karar**.

## Hesap haritası

| Blok | Soru | Gereksinim | Karar |
|---|---|---|---|
| Ters koruma tipi | Schottky yeterli mi? | G2 | MOSFET + kontrolcü |
| R_DS(on) bütçesi | FET'ler ne kadar iyi olmalı? | G2 | ≤ 37.5 mΩ/FET, hedef 10–15 mΩ |
| TVS | Surge'de iletebilir mi, soğukta? | G4, G5, G9 | SMCJ120CA |
| M1 gerilim + SOA | M1 surge'ü sağ atlatır mı? | G4, G9 | IPB200N25N3 G (SOA kontrolü yeniden yapılacak) |
| M2 | Negatif spike'ta yeterince hızlı kapanır mı? | G3, G5 | BSC070N10NS5 |
| D4 | SOURCE pini −40 V'u aşar mı? | G3, G5 | SMBJ30A, G3 −28 V |
| R_SNS | Kart hangi akımda kendini korur? | G1, G9 | 15 mΩ |
| VCC koruması | IC'nin besleme pini 100 V'u atlatır mı? | G4, G5 | 2.2 kΩ 1206 + 68 V 1.5 W zener |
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

## 3. TVS — SMCJ120CA

- **Neden:** TVS spike'ı yutmalı, ama 50 ms'lik 100 V surge'de iletmemeli.
- **Hesap:** İletirse (V_BR = 40 V, kaynak 0.5 Ω) I = 120 A, E = 40 × 120 × 0.05 = **240 J** ≫ ~1–2 J → **V_RWM > 100 V**. Soğukta V_BR −%6.5: SMCJ100CA 103.8 V (%3.8 pay ❌), 110CA 114.1 V (%14), **120CA 124.4 V (%24)**.
- **Karar:** SMCJ120CA (V_C 193 V). Gerilim sınıfı 250 V FET'i 110CA'da da gerektirdiğinden ek pay bedelsiz.

## 4. M1 — surge FET (IPB200N25N3 G; ilk seçim IXFA80N25X3)

**Roller:**

| Olay | M1 | M2 |
|---|---|---|
| Normal (28 V, 2 A) | tam açık | tam açık |
| +100 V surge | **lineer**, V_DS 62 V, 2 A → **124 W** | tam açık |
| +spike (193 V) | lineer/kısa, V_DS ≈ 155 V | tam açık |
| Negatif spike / ters | body diyot iletir | **kapalı**, V_DS ≲ 80 V |
| Açılış | **lineer**, 28 V → 0 | tam açık |

- **Gerilim:** V_C / 0.8 = 193 / 0.8 = 241 V → **250 V**. Gerilim sınıfı ihtiyaca yakın seçilir (R_DS(on) ≈ V_DS^2.5; 500 V parça ≈ 5.7× kötü).
- **Hangi olay boyutlandırıyor:** Surge 120 W × 50 ms = **6 J** ≫ inrush ½CV² = ½ × 100 µF × 28² = **39 mJ**.
- **İlk seçim IXFA80N25X3 için yapılan SOA (yöntem kaydı):** FBSOA (Fig. 14) yalnız 25 µs / 100 µs / 1 ms; 1 ms @ 60 V ≈ 40 A; ~150 V'ta Spirito kırılması. 50 ms için Z_th(JC) (Fig. 15, tek darbe) **0.27 K/W** → P_izin = (150 − 85) / 0.27 = **240.7 W** vs 124 W → ~2× pay; T_j ≈ 118 °C.
- **Değişiklik:** IXFA80N25X3 **NRND** + LTspice modeli yok → **IPB200N25N3 G** (250 V, ≤ 20 mΩ, T_j,max 175 °C, FBSOA'da 10 ms ve DC eğrileri, Infineon Level 3 modeli).
- **IPB200N25N3 G SOA kontrolü — BEKLEMEDE (Umut yapacak):**
  - Düzeltme çarpanı: (175 − 25) / (175 − 85) = **1.67** → P_grafik ≥ 124 W × 1.67 ≈ **207 W** → 62 V'ta **≈ 3.3 A** (25 °C grafiğinde, 50 ms için 10 ms ile DC arası; güvenli taraf DC).
  - Z_th(JC) @ 50 ms ve @ 143 ms (timer en yavaş) okunacak → P_izin = (175 − 85) / Z_th.
  - Simülasyonda: `Zthtype=1` (Z_th max), `dRdson=1` (R_DS(on) max), Tcase = 85 V (= 85 °C) ile A3'te T_j doğrudan izlenecek.
- **Sınırlamalar:** (1) Z_th(JC) kılıfı sabit varsayar → GT-003'te M1 altına geniş bakır + via. (2) Z_th yöntemi Spirito sıcak noktalarını görmez → pay. (3) Fault timer süreyi sınırlar.

## 5. M2 — ideal diyot FET (BSC070N10NS5)

- **Gerilim:** LTC4364 topolojisinde M2 en fazla ≈ V_OUT (40 V) + |SOURCE| (40 V) ≈ 80 V görür → **100 V**.
- **Kriter = kapanma hızı:** DGATE ters akımda 130 mA ile çekilir → t ≈ Q_G / I. 1.5 mΩ'luk FET (Q_G ≈ 170 nC) → **1.3 µs**; kapanana kadar ~68 V birkaç mΩ + on nH üzerinden boşalır (di/dt ~1.4 A/ns → yüzlerce A). BSC070N10NS5 (Q_G 30 nC) → **0.23 µs**.
- **FOM:** R_DS(on) × Q_G ≈ sabit (aynı teknoloji) → düşük Q_G için R_DS(on)'dan bilinçli taviz. 2 A'de 7 mΩ → 14 mV.
- Alternatif (aynı footprint): BSC085N10NS5 (8.5 mΩ, 26 nC).

## 6. D4 — SOURCE negatif kenetleme (SMBJ30A) ve G3 revizyonu

- **Neden:** Ters girişte M1 body diyotu iletir, SOURCE eksiye iner; LTC4364 SOURCE abs. max −40 V.
- **Pencere:** Ters bağlı akü sürekli → D4 susmalı (iletirse akü kısa devre olur). Negatif spike → V_C < 40 V.
- −32 V ile: V_BR,min (soğuk) > 32 V ve V_C < 40 V → SMBJ30A soğukta 31.1 V ❌, SMBJ33A V_BR,max 40.6 V ❌.
- **Karar:** G3 = −28 V (ters bağlı akünün nominal değeri) → SMBJ30A (soğukta 31.1 V > 28 V ✅). V_C < 40 V → A4 sim'inde doğrulanacak.

## 7. R_SNS — akım sınırı (15 mΩ)

- **Neden:** Normal yükte kapanmamalı, kısa devrede M1'i korumalı.
- Datasheet ΔV_SNS (−40…125 °C): **43 / 50 / 57 mV**; foldback (OUT 0–1.5 V): **18 / 25 / 32 mV**.

| | 15 mΩ | 20 mΩ |
|---|---|---|
| I_LIM,min | 2.87 A | 2.15 A (%7.5 pay ❌) |
| I_LIM,max | 3.8 A | 2.85 A |
| Kısa devre I_max (foldback) | 2.13 A | 1.6 A |
| Kısa devre P (32 V) | 68 W | 51 W |

- **Karar:** 15 mΩ, %1, 1206. Kısa devre 68 W < surge 124 W. Kayıp 2² × 0.015 = 60 mW.

## 8. VCC koruması

- **Neden:** VCC çalışma 4–80 V, abs. max 100 V; TVS sonrası giriş 193 V'a çıkabilir.
- Surge: I_R4 = (100 − 68) / 2.2 kΩ = **14.5 mA** → P_R4 = 0.465 W (50 ms, 23 mJ) → darbe kapasitesi açısından yeterli. **Asıl sınır gerilim:** spike'ta R4 uçlarında 193 − 68 = 125 V > 0603 max çalışma gerilimi (50–75 V) → **1206 pulse-proof**.
- D1: P = 68 V × 14.5 mA ≈ **1 W** (50 ms, tekrarlayabilir) → **68 V 1.5 W SMA zener**.
- **Karar:** R4 = 2.2 kΩ 1206 pulse-proof · C1 = 0.1 µF 100 V · D1 = 68 V 1.5 W SMA (ör. 1SMA5945BT3G).
- **Ders:** Dirençte üç sınır: sürekli güç, darbe enerjisi, gerilim.

## 9. FB bölücü — kenetleme gerilimi

- **Neden:** G4: çıkış **her kartta** ≤ 40 V; ayrıca normal 32 V'ta kenetlemeye girmemeli.
- V_FB = 1.22 / 1.25 / 1.28 V. Nominal 40 V → 310 kΩ (E96 309k) → WCA max **41.6 V ❌**.
- Kısıt: 1 + 1.01·R_üst / 9.9k ≤ 40 / 1.28 → R_üst ≤ 296.5 kΩ → **294 kΩ**.
- **294k / 10k (%1):** V_CLAMP **36.4 / 38.0 / 39.7 V** → G4 ✅, 32 V üstünde 4.4 V pay ✅.

## 10. C_TMR — fault timer

- **Mekanizma:** Arızada TMR pini akımla dolar (V = I·t/C); eşikte M1 kapanır. Akım (V_CC − OUT) ile artar → timer M1 enerjisini yaklaşık ölçer.
- Datasheet: I_TMR(UP) (aşırı gerilim) **1.3/2.2/3 µA @ 0.5 V**, **40/50/60 µA @ 75 V**; V_TMR(G) **1.32/1.35/1.38 V**.
- **Tuzak:** V_CC, D1 ile 68 V'ta kenetli → surge'de timer ΔV = 68 − 38 = **30 V** görür, M1'in gerçek V_DS'i 62 V. Timer stresi yaklaşık yarı görür → SOA gerçek V_DS ile kontrol edildi.
- I_TMR @ 30 V (doğrusal ara değer; datasheet grafiğiyle doğrulanacak): **16.6 / 21.1 / 25.6 µA**.
- 50 ms'de kapanmama: C ≥ 25.6 µA × 0.05 s / 1.32 V = **0.97 µF**; X7R tolerans + sıcaklık (−%15) → nominal ≥ 1.14 µF → **1.5 µF**.
- Uçlar: en hızlı **66 ms** ✅ · en yavaş **143 ms** → M1 124 W @ 143 ms; IPB200N25N3 G için SOA payı Bölüm 4'teki kontrolle birlikte doğrulanacak.

## 11. C_HGATE — inrush

- M1 açılışta source follower: dV/dt = I_HGATE / C_HGATE → I_inrush = C_OUT × I_HGATE / C_HGATE. I_HGATE = 10 / 20 / 30 µA.
- G7 (100 µF, ≤ 1 A): C ≥ 100 µF × 30 µA / 1 A = 3 nF → tolerans ile ≥ 3.5 nF. Datasheet alt sınırı **6.8 nF** bağlayıcı.
- 6.8 nF: en kötü I_inrush **0.52 A** ✅; en yavaş rampa 1.28 V/ms → 28 V'a ≈ 22 ms.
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
- **L:** I_sat ≥ I_LIM,max / 0.8 = 3.8 / 0.8 ≈ 5 A; DCR ≤ 20 mΩ; ekranlı; gerilim sınıfı ≥ 40 V. **Coilcraft XGL4020-152MEC** (1.5 µH, DCR ≤ 14.3 mΩ, I_sat 5.3 A @ %20, 0–80 V, 4 × 4 × 2.1 mm). Elenen XFL4020-152: I_sat sıcakta ~3.5 A, çalışma gerilimi 0–20 V.
- **C_d:** 39.7 / 63 = %63 → 63 V. **Panasonic EEH-ZC1J470P** (hibrit polimer, 47 µF, 63 V, ESR 40 mΩ @ 100 kHz, −55…125 °C, AEC-Q200).
- **R_d:** 0.22 − 0.04 = **0.18 Ω**, %1, 0805.

## 13. G2 bütçesi (2 A, 25 °C, en kötü)

| Eleman | Değer | Düşüm |
|---|---|---|
| M1 (IPB200N25N3 G) | 20 mΩ max | 40 mV |
| M2 (ideal diyot) | **regülasyon ≈ 30 mV** (R_DS(on) değil) | 30 mV |
| R_SNS | 15 mΩ | 30 mV |
| L1 | 14.3 mΩ | 29 mV |
| **Toplam** | | **≈ 129 mV** ✅ (≤ 150) |

**M2 notu:** LTC4364 ideal diyot FET'ini tam açmaz; SENSE–SOURCE düşümünü ~30 mV'ta regüle eder. Böylece ters akım başlamadan (akım yön değiştirmeden) tepki verebilir. M2'nin bütçeye maliyeti R_DS(on) × I (≈ 14 mV) değil, sabit ≈ 30 mV. (A1 simülasyonunda fark edildi.)

**A1 simülasyonu (tipik, 27 °C, filtre bobini hariç):** 90.5 mV. Fixture FET'leriyle 232 mV, yalnız M2 değişince 202 mV — FET seçiminin etkisi.

Konnektör + bakır için ≈ 20 mV pay.

## 14. Küçük kararlar

| Konu | Karar |
|---|---|
| FLT | Open-drain konnektöre; pull-up alıcı kartta (Kart 2 PG kararıyla aynı). Kart üstü 100 kΩ DNP. |
| J1 | 2 pin, ≥ 5 A, ≥ 250 V, polarize |
| J2 | VIN, GND, FLT — Kart 2 J1 ile aynı aile |
| U1 paketi | MSOP-16 |
| UV / OV | Kullanılmıyor: UV → VCC (Kart 2'nin UVLO'su var), OV → GND (OV tetiklenirse M1 kapanır = kesme → G4'ü bozar) |
| Girişte HF seramik | 100 nF / 250 V / 1206, J1 dibinde |

## 15. Bilinen sınırlamalar (tasarım notuna)

1. M1 SOA (IPB200N25N3 G) yeniden kontrol edilecek; Z_th yöntemi kılıfı sabit varsayar ve Spirito'yu görmez; GT-003'te bakır alanı.
2. Timer V_CC kenetli olduğu için M1 V_DS'ini ~yarı görür.
3. I_TMR @ 30 V doğrusal ara değer; datasheet grafiğiyle doğrulanmalı.
4. D4 (SMBJ30A) V_C < 40 V spike akımında sim ile doğrulanmalı; spike kaynak empedansı standarttan kontrol edilmeli.
5. L1 I_sat sıcakta ~4.2 A vs I_LIM,max 3.8 A → ince pay.
6. Tedarik: M2, L1, C_d Özdisan'da stoksuz (prototip yok); M1 (IPB200N25N3 G) durumu teyit edilecek.
7. G2 payı ince: en kötü 129 mV / 150 mV (konnektör + bakır ≈ 20 mV pay).
