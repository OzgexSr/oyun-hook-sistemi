# Paylaşım Öncesi Puanlama, Eleme ve Üretim Kontrol Listesi

Kalıp bulmak kolaydır, zayıf olanı elemek fark yaratır. Her video, kapak ve metin yayınlanmadan önce şu 4 elemeden geçer:

## 1. Dörtlü Hook Eleme Testi

1. **Vaat Testi:** Okur veya izleyici "Bunu izlersem / tıklarsam ne hissedeceğim veya ne göreceğim?" sorusuna 1 saniyede cevap bulabiliyor mu? Bulamıyorsa hook değildir.
2. **İsim Testi:** Oyun adını ve logoyu gizle. Yazdığın cümle başka 50 oyunun altına da uyuyorsa fazla geneldir. Kendi oyununa özgü somut detayı (ör. *zero timers*, *sushi plating*, *rainy city cafe*, *winter cabin*) ekle.
3. **Virallik Denklemi:** `(Fayda x İlgi x Güvenilirlik) / Algılanan Emek`
   * *Güvenilirlik:* Tek geliştirici hikayesi, gerçek oynanış karesi, somut sayı ("1 year solo dev").
   * *Fayda / Duygu:* Stres atma, tatmin (ASMR), seçim yapma eğlencesi.
   * *Algılanan emek düşürme:* Kısa cümle, tek fikir, "Free Steam Demo" (ücretsiz deneme eşiği düşük).
4. **"AI Yazmış" İşaretleri Filtresi (KESİN YASAK):**
   * Uzun tire (`—`) veya yapay tire (`-`) kullanımı yok.
   * Klişe motivasyon/pazarlama kelimeleri ("immerse yourself", "unleash", "elevate", "game-changer", "ultimate") yok.
   * Sadece havalı dursun diye kurulmuş boş karşıtlık yok.
   * Birinci ağızdan doğal, kısa, günlük dil kullan.

## 2. Teknik ve Ticari Güvenlik Kontrol Listesi

* [ ] **Fiyat yok:** Hiçbir video, kapak veya metinde çıkış fiyatı (`$4.99`, `35元` vb.) geçmiyor.
* [ ] **Çıkış tarihi yok:** Yayıncı görüşmeleri nedeniyle kesinleşmemiş çıkış tarihi veya geri sayım yok; sadece **Free Steam Demo + Wishlist** vurgusu var.
* [ ] **Süre kontrolü:** Dikey video `>= 6 saniye` (TikTok `<5 sn` filtresine takılmaz), Bilibili yatay video `18–22 saniye`.
* [ ] **Kapak ve güvenli alan kontrolü:**
  * Dikey kapak `1080×1920`: Tüm yazılar ve rozetler **`x = 100..920`**, **`y = 300..1500`** güvenli alanında (IG `4:5` profil ızgarasında ve TikTok/Shorts UI butonlarının arkasında kesilme yok).
  * Bilibili kapağı `1920×1080`: Tüm yazılar **`x = 285..1635`** (`4:3` güvenli alan) içinde, sağ alt köşe boş.
* [ ] **Karakter ve yazım doğrulaması:** X metni `< 280` karakter, TikTok/Instagram/X metin kutularında sayaç (`>0`) fiilen güncellenmiş ve yayın öncesi boş olmadığı doğrulanmış.
