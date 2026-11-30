# Data Science Project 26 — EduPlatform Analytics

**Modül**: Power BI Temelleri (Module 301) • **Süre**: 3-4 saat
**Dersler**: Ders 3 (PowerBI Özellikleri II) sonrası — DAX

---

## 🎯 Proje Senaryosu

**EduPlatform** isimli online eğitim şirketinde **junior data analyst**'isin. CEO sabah toplantıda şöyle dedi:

> "Hangi kategoriler kazandırıyor? Hangi planlar daha kâr getiriyor? Hangi öğrenciler tamamlamadan vazgeçiyor? Bana bunları gösteren bir Power BI dashboard'u hazırla — DAX measure'larla."

Bu projede **Ders 3'te öğrendiğimiz DAX formüllerini** (COUNT, MIN, MAX, AVG, SUM, IF, DATEDIFF) kullanarak **calculated measure**'lar oluşturacaksın.

---

## 📊 Veri Setleri (3 tablo — Star Schema)

`veri-setleri/` klasöründe 3 CSV var:

| Dosya | Satır | Tip | Açıklama |
|-------|-------|-----|----------|
| `ogrenciler.csv` | 50 | Dim | Öğrenci profili (yaş, şehir, üyelik, plan) |
| `kurslar.csv` | 20 | Dim | Kurs katalogu (kategori, eğitmen, fiyat, süre) |
| `kayitlar.csv` | 500 | **Fact** | Kayıt tarihi, ödeme, tamamlanma, durum |

**İlişki Yapısı**:
```
ogrenciler ──→ kayitlar ←── kurslar
   (1:N)                       (1:N)
```

**İlişkileri kur**:
- `kayitlar[Ogrenci_ID]` ↔ `ogrenciler[Ogrenci_ID]` (Many → One)
- `kayitlar[Kurs_ID]` ↔ `kurslar[Kurs_ID]` (Many → One)

**Önemli alanlar**:
- `ogrenciler.Plan`: Free / Pro / Premium (Pro %20 indirim, Premium %50 indirim)
- `kayitlar.Durum`: Tamamlandı / Devam Ediyor / İptal / Süresi Doldu
- `kayitlar.Sertifika_Aldi`: Evet / Hayır
- `kurslar.Seviye`: Başlangıç / Orta / İleri

> **Not — Power BI Uygulama dersi:** Bu projenin verisi yukarıdaki 3 CSV'dir. Sıradaki **Power BI Uygulama** dersinde kullanılan Pazarcım verisi ayrıdır, bu projede gerekmez: [`pazarcim_siparisler.csv`, `pazarcim_musteriler.csv`, `pazarcim_urunler.csv`](https://github.com/Code2Work/power-bi-folder/tree/main/veri-setleri)

---

## 📋 Görevler — DAX Measure'lar + Dashboard

### 1. **DAX Measure'lar** — `kayitlar` tablosuna ekle

Aşağıdaki **6 measure** ve **2 calculated column**'u (7 ve 8) DAX ile yaz. 8. sütun `ogrenciler` tablosuna eklenir:

| # | Measure Adı | Formül (örnek) |
|---|-------------|----------------|
| 1 | `Toplam Kayit` | `COUNTROWS(kayitlar)` |
| 2 | `Toplam Gelir` | `SUM(kayitlar[Odeme_Tutari_TL])` |
| 3 | `Ortalama Kurs Fiyati` | `AVERAGE(kurslar[Fiyat_TL])` |
| 4 | `En Yuksek Odeme` | `MAX(kayitlar[Odeme_Tutari_TL])` |
| 5 | `En Dusuk Odeme` | `MIN(kayitlar[Odeme_Tutari_TL])` |
| 6 | `Tamamlanma Orani %` | `DIVIDE(CALCULATE(COUNTROWS(kayitlar), kayitlar[Durum]="Tamamlandı"), [Toplam Kayit]) * 100` |
| 7 | `Sertifika Veren mi?` (calc col on kayitlar) | `IF(kayitlar[Sertifika_Aldi]="Evet" && kayitlar[Tamamlanma_Yuzdesi]>=90, "Evet", "Hayır")` |
| 8 | `Üyelik Süresi (gün)` (calc col on ogrenciler) | `DATEDIFF(ogrenciler[Uyelik_Tarihi], TODAY(), DAY)` |

### 2. **Dashboard** — DAX measure'larını görselleştir

Tek sayfada şu görseller olsun:

1. **4 KPI Kartı** (üst sıra):
   - Toplam Kayıt
   - Toplam Gelir
   - Ortalama Kurs Fiyatı
   - Tamamlanma Oranı %

2. **Bar Chart** — Kategori bazlı toplam gelir
   - X: kurslar.Kategori, Y: Toplam Gelir

3. **Line Chart** — Aylık kayıt trendi
   - X: kayitlar.Kayit_Tarihi (ay), Y: Toplam Kayıt

4. **Donut Chart** — Plan dağılımı
   - Dilimler: ogrenciler.Plan (Free/Pro/Premium)

5. **Stacked Bar** — Şehir × Plan → öğrenci sayısı
   - Y: ogrenciler.Sehir, Stack: ogrenciler.Plan
   - Değer: öğrenci sayısı (kayıt sayısı değil). `ogrenciler` tablosundan Ogrenci_ID → Count (Distinct)

6. **Tablo Görsel** — En çok kayıt yaptıran 5 kurs
   - Sütunlar: Kurs Adı, Kategori, Toplam Kayıt, Toplam Gelir, Tamamlanma Oranı
   - Tüm kurslar değil, ilk 5 görünsün: tabloyu seç → Filters paneli → Kurs_Adi → Filter type: **Top N** →
     Top **5** → By value: `Toplam Kayit` → Apply filter. Tabloyu da Toplam Kayit'a göre azalan sırala
   - Slicer seçili değilken 6 satır görmen normal: 4. sırada 28 kayıtla eşit üç kurs var, Top N eşitlerin hepsini gösterir

7. **Funnel** — Kayıt durumu hunisi
   - Toplam Kayıt → Devam Eden → Tamamlanan → Sertifika Alan
   - Her aşama için bir measure yaz, örneğin:
     `Devam Eden = CALCULATE([Toplam Kayit], kayitlar[Durum]="Devam Ediyor")`.
     4 measure'ı sırayla Values alanına ekle, Category boş kalsın

8. **Bar Chart** — Plana göre öğrenci başına kayıt
   - Premium öğrencilerin daha çok kurs aldığı buradan görünsün
   - Planlardaki öğrenci sayıları farklı olduğu için toplam kayıt bunu göstermez. Toplam Kayit'ı, kayıt
     yaptıran farklı öğrenci sayısına bölen bir measure yaz (`DIVIDE` ve `DISTINCTCOUNT` ile)
   - X: ogrenciler.Plan, Y: yazdığın measure

### 3. **Slicer'lar** — En az 2 tane filtre

- Kategori (kurslar.Kategori) — dropdown
- Plan (ogrenciler.Plan) — buton listesi
- (Opsiyonel) Tarih (kayitlar.Kayit_Tarihi) — date range

---

## 📦 Proje Kurulumu

```bash
git clone <your-fork-url>
cd data-science-project-26
```

Power BI Desktop'a yükleme:
1. **Get Data → Text/CSV** → 3 CSV'yi tek tek yükle
2. Transform Data → tipleri doğrula (Tarih → Date, Tutar/Yuzde → Number)
3. **Model view** → 3 tablo arası ilişkileri kur (yukarıdaki star schema)
4. **Modelling tab → New Measure** ile measure'ları, **New Column** ile 7 ve 8'i yaz
5. **Report view** → görselleri yerleştir

> ### ⚠️ ÖNEMLİ — Fiyat kolonlarını yüklerken
>
> CSV'deki fiyatlar **nokta ondalıklı** (`278.0`). Power BI **Türkçe** ayardaysa noktayı binlik ayraç
> sanabilir ve `278.0` **`2780`** olur: bütün TL rakamları 10 kat büyür.
>
> **Doğru yükleme:** Transform Data → `kayitlar`da `Odeme_Tutari_TL`, `kurslar`da `Fiyat_TL` kolonunu seç →
> sağ tık → **Change Type → "Using Locale..."** → Data Type: `Decimal Number`,
> Locale: **English (United States)** → OK. Power BI "Change Column Type" diye sorarsa **Replace current** seç
>
> Sayılar hâlâ büyükse sütun daha önce tam sayıya çevrilmiştir: Applied Steps'te ilk **Changed Type** adımını seç,
> fiyat kolonlarını **Text** yap (**Replace current**), sonra son adımı seçip Using Locale adımını tekrarla.
>
> **Kontrol:** Filtre yokken Toplam Gelir **247.316 TL**, Ortalama Kurs Fiyatı **664,55 TL** çıkmalı.

---

## 📤 Submission — Pumble'dan .pbix ve Ekran Görüntüsü Gönder

1. **Dashboard'u tek sayfada topla**
2. **Tüm dashboard'un ekran görüntüsünü al** (`dashboard.png`)
3. **Pumble'dan Burak Alparslan'a özel mesaj (DM) olarak `.pbix` dosyanla birlikte gönder**
   (measure'lar ve ilişkiler `.pbix`'ten kontrol ediliyor)
4. Mesaj formatı:
   ```
   DS-26 Submission
   Repo: <senin GitHub fork URL'in>
   Ek: proje26.pbix, dashboard.png
   ```
5. Eğitmen kontrol edip "geçti" işaretler — Kaizu'da skor 100 görünür

---

## ✅ Başarı Kriterleri

**Geçmek için şart:**
- [ ] 6 measure ve 2 calculated column doğru yazılmış (isimler birebir aynı olmak zorunda değil)
- [ ] Star schema ilişkileri kurulmuş
- [ ] Sayılar doğru — Toplam Gelir 247.316 TL, Ortalama Kurs Fiyatı 664,55 TL
- [ ] 4 KPI kartı, görevlerdeki 7 görsel ve 2 slicer (Kategori ve Plan) var
- [ ] Tabloda Top 5 filtresi var (eşitlik yüzünden 6 satır görünebilir)
- [ ] Şehir × Plan grafiği kayıt değil, öğrenci sayısı gösteriyor
- [ ] Premium öğrencilerin daha çok kurs aldığı, öğrenci başına kayıt grafiğinden anlaşılıyor

**Öneri** (geçmeyi etkilemez):
- [ ] Funnel'ın 4 aşaması ayrı measure'larla kurulmuş
- [ ] Tamamlanma Oranı kartında koşullu biçimlendirme, bookmark, tarih slicer'ı

> **Not:** Kategori slicer'ı Plan donut'ını ve Şehir × Plan grafiğini değiştirmeyebilir. Bu grafikler
> `ogrenciler` tablosundan geliyorsa ilişkiler tek yönlü olduğu için bu normal, düzeltmen gerekmez.

---

## 💡 İpuçları

- **Tarih hiyerarşisi**: Power BI Kayit_Tarihi'nden otomatik Year/Quarter/Month hiyerarşisi yapar — line chart drill-down olarak kullan
- **CALCULATE**: Filter context değiştirmek için kritik. Tamamlanma oranı için şart.
- **Conditional formatting**: KPI kartlarında eşik koy — Tamamlanma %80'in altındaysa kırmızı
- **Bookmark**: Kategori filtresi için bookmark ekle (Programlama / Veri Bilimi / Tasarım vb.)

---

## 🚫 Dikkat

- `veri-setleri/` içindeki CSV'leri değiştirme
- `.pbix` dosyasını commit etmene gerek yok (.gitignore'da exclude)
- DAX measure'larını **doğru naming** ile yaz (yukarıdaki tabloya yakın)
- İlişkiler **otomatik** algılanmazsa Modelling → Manage Relationships'ten manuel kur
