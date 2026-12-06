# Paylaşım Öncesi Puanlama, Eleme ve Kontrol Listesi

## 1. Dörtlü Hook Eleme Testi

1. **Vaat Testi:** İzleyici "Bunu izlersem veya tıklarsam ne alacağım?" sorusuna 1 saniyede cevap bulabiliyor mu? Bulamıyorsa hook değildir.
2. **İsim Testi:** Oyun adını ve logoyu kapat. Cümle başka 50 oyunun altına da uyuyorsa fazla geneldir. Kendi oyununa özgü somut detayı ekle.
3. **Virallik Denklemi:** `(Fayda x İlgi x Güvenilirlik) / Algılanan Emek`
   * *Güvenilirlik:* Solo-dev emeği, somut sayı, gerçek oynanış karesi.
   * *Fayda:* Duygu, rahatlama, merak tatmini veya seçim eğlencesi.
   * *Algılanan emek:* Kısa cümle, tek fikir, ücretsiz demo ("Free Steam Demo").
4. **"AI Yazmış" İşaretleri Filtresi:**
   * Cümleleri bağlamak için uzun tire (`—`) veya yapay tire (`-`) kullanma *(doğal İngilizce bileşik kelimeler hariç: ör. `solo-dev` gerektiğinde kullanılabilir ama sade tut)*.
   * Klişe pazarlama kelimeleri (*immerse yourself, unleash, elevate, game-changer, ultimate*) yasak.
   * Sadece havalı dursun diye kurulmuş boş karşıtlık yok; her vaat ilk 2 saniyede görüntüyle kanıtlanır.

## 2. Yayın Öncesi Teknik Kontrol Listesi

* [ ] Oyun kartındaki yasak ifadeler (`oyunlar/<oyun>.md`) metin, başlık ve kapakta geçmiyor.
* [ ] Dikey kapak (`1080×1920`): `kapak/overlay-1080x1920.png` ile kontrol edildi; tüm yazılar `x = 100..920`, `y = 260..1500` içinde ve %25 boyutta okunuyor.
* [ ] Bilibili kapağı (`1920×1080`): `kapak/overlay-1920x1080-bilibili.png` ile kontrol edildi; tüm yazılar `x = 240..1680` (`4:3` güvenli alan) içinde, sağ alt köşe boş.
* [ ] Filigransız temiz master kullanıldı; ses seviyesi dengeli (`~ -14 LUFS`).
* [ ] X gönderi ve yorumları `< 280` karakter; TikTok/Instagram/X metin kutularında karakter sayacı `> 0` doğrulanmadan yayın butonuna basılmadı.
* [ ] Gönderi, `hook_id` ve `kapak_id` ile `olcum/kayit.csv` tablosuna işlendi.
