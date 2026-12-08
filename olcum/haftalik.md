# Haftalık Ölçüm ve İterasyon Özeti

Her Pazartesi 15 dakikalık değerlendirme ile doldurulur. Amaç üretilen içeriği **ölçmek ve sisteme geri beslemek**tir.

## Başlangıç Fazı Kuralı
* Her platformda **ilk ~10 video** yalnızca taban ortalamasını (baseline) oluşturur.
* Bu başlangıç fazı tamamlanmadan hiçbir hook `kazanan` veya `elendi` olarak işaretlenmez; tüm denemeler `denendi` durumunda kalır.

## Karar Kuralları (48–72 Saat Sonrası, Taban Ortalama Oluştuktan Sonra)
* **Shorts ana ölçütü:** YouTube Shorts için ana karar ölçütü `kalma_yuzde` ("İzlemeye devam edenler" oranı) değeridir; `ort_izlenen_yuzde` ve `aktif_izlenme` destekleyici metrik olarak okunur.
* **Ölçekle (`kazanan`):** Shorts'ta `kalma_yuzde` kendi platform ortalamasının 1,5 katı veya üzerindeyse ve `ort_izlenen_yuzde` ortalamanın altında değilse, aynı hook mekanizmasıyla 3 yeni video planla. `goruntulenme` tek başına kazanan sebebi değildir.
* **Tut (`denendi`):** Ortalamada kaldıysa tek bir değişkeni değiştir (aynı klip + farklı hook, veya aynı hook + farklı kapak).
* **Ele (`elendi`):** 2 farklı denemede de ortalamanın belirgin altında kaldıysa `hook-bankasi.csv` içinde `elendi` olarak işaretle.
* **Yapıyı karşılaştır:** En iyi 3 ve en kötü 3 videonun hook yapılarını (mekanizma, çerçeve, ilk kare, süre bandı) yan yana koy. Fark konu mu, açılış mı?
* **Birleştir:** İyi giden bir konu (ör. suşi) ile iyi giden bir giriş kalıbını (ör. kıyas) birleştirmek, ikisinden de iyi sonuç verebilir. Bunu bir sonraki haftanın 1 videosunda test et.

## Outlier Avı (Haftada 1, 10 dk)
* Tür içinden (cozy / cooking / indie dev) **kendi kanal ortalamasının 3 katı veya üzeri** izlenen 2–3 kısa video bul. Büyük hesabı değil outlier'ı incele: normalde 2 bin alan küçük hesap 50 bin aldıysa sebep kitle değil, fikirdir.
* Her biri için iskeleti çıkar: ilk kare, ekran yazısı, mekanizma (`genel/hook-mekanizmalari.md`), süre, kapanış / loop.
* Görüntüyü veya metni kopyalama; mekanizmayı kendi oyununa (`oyunlar/<oyun>.md`) taşı ve `hook-bankasi.csv` içine `taslak` olarak ekle (not sütununa kaynak linkini yaz).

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
* **Outlier Avından Gelen Taslaklar (`H0XX`):**
  * `...`
* **Steam UTM & Wishlist Özeti:**
  * En çok ziyaret / wishlist getiren kanal: `...`
* **Bu Hafta Öğrendiğim Tek Şey (Kurallara / Hook Bankasına Geri Yazılacak):**
  * `...`
