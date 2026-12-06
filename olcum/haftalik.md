# Haftalık Ölçüm ve İterasyon Özeti

Her Pazartesi 15 dakikalık değerlendirme ile doldurulur. Amaç üretilen içeriği **ölçmek ve sisteme geri beslemek**tir.

## Başlangıç Fazı Kuralı
* Her platformda **ilk ~10 video** yalnızca taban ortalamasını (baseline) oluşturur.
* Bu başlangıç fazı tamamlanmadan hiçbir hook `kazanan` veya `elendi` olarak işaretlenmez; tüm denemeler `denendi` durumunda kalır.

## Karar Kuralları (48–72 Saat Sonrası, Taban Ortalama Oluştuktan Sonra)
* **Shorts ana ölçütü:** YouTube Shorts için ana karar ölçütü `kalma_yuzde` ("İzlemeye devam edenler" oranı) değeridir; `ort_izlenen_yuzde` ve `aktif_izlenme` destekleyici metrik olarak okunur.
* **Ölçekle (`kazanan`):** `kalma_yuzde` (Shorts için ana ölçüt), `ort_izlenen_yuzde` veya `goruntulenme` kendi platform ortalamanın `1,5x` üzerindeyse aynı hook mekanizmasıyla 3 yeni video planla.
* **Tut (`denendi`):** Ortalamada kaldıysa tek bir değişkeni değiştir (aynı klip + farklı hook, veya aynı hook + farklı kapak).
* **Ele (`elendi`):** 2 farklı denemede de ortalamanın belirgin altında kaldıysa `hook-bankasi.csv` içinde `elendi` olarak işaretle.

---

## Hafta Şablonu: `2026-W49`

* **En İyi 3 Video (Neden Tuttu?):**
  1. `...`
  2. `...`
  3. `...`
* **En Kötü 3 Video (Neden Zayıf Kaldı?):**
  1. `...`
  2. `...`
  3. `...`
* **Steam UTM & Wishlist Özeti:**
  * En çok ziyaret / wishlist getiren kanal: `...`
* **Bu Hafta Öğrendiğim Tek Şey (Kurallara / Hook Bankasına Geri Yazılacak):**
  * `...`
