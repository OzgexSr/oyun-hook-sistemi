# Paylaşım Öncesi Puanlama, Eleme ve Kontrol Listesi

## 1. Dörtlü Hook Eleme Testi

1. **Vaat Testi:** İzleyici "Bunu izlersem veya tıklarsam ne alacağım?" sorusuna 1 saniyede cevap bulabiliyor mu? Bulamıyorsa hook değildir.
2. **İsim Testi:** Oyun adını ve logoyu kapat. Cümle başka 50 oyunun altına da uyuyorsa fazla geneldir. Kendi oyununa özgü somut detayı ekle.
3. **Virallik Denklemi:** `(Fayda x İlgi x Güvenilirlik) / Algılanan Emek`
   * *Güvenilirlik:* Solo-dev emeği, somut sayı, gerçek oynanış karesi.
   * *Fayda:* Duygu, rahatlama, merak tatmini veya seçim eğlencesi.
   * *Algılanan emek:* Kısa cümle, tek fikir, ücretsiz demo ("Free Steam Demo").
   * **Dört soruluk hızlı kapı:** *Kime? Ne alacak? Neden ben? Ne kadar kolay?* Dördüne de 1 saniyede cevap yoksa hook'u yeniden yaz.
   * **Sayının büyüklüğü emeği değiştirir:** "43 decorations" ödev gibi durur, "one plate, 7 seconds" kolay gibi. Emek kanıtında büyük sayı (`40 tries`, `1 year`), izleyiciden beklenen işte küçük sayı (`7 seconds`, `1 click`) kullan.
4. **"AI Yazmış" İşaretleri Filtresi:**
   * Cümleleri bağlamak için uzun tire (`—`) veya yapay tire (`-`) kullanma *(doğal İngilizce bileşik kelimeler hariç: ör. `solo-dev` gerektiğinde kullanılabilir ama sade tut)*.
   * Klişe pazarlama kelimeleri (*immerse yourself, unleash, elevate, game-changer, ultimate*) yasak.
   * Sadece havalı dursun diye kurulmuş boş karşıtlık yok; her vaat ilk 2 saniyede görüntüyle kanıtlanır.
   * "X and Y. That's the difference." kalıbı (iki önerme + "fark bu") yok.
   * Motivasyon posteri / vaaz tonu yok ("You deserve to slow down."). Ne yaptığını göster, ne hissetmesi gerektiğini söyleme.
   * Tanıdık boş kelime yığını yok: *journey, vibe check, next level, 100%*.

## 2. Belirsiz Hook'u Düzeltme (5 Adım)

1. Yazmadan önce sor: bu klipte tek söylemek istediğim ne?
2. Tanım isteyen her kelimeyi somut bir şeyle değiştir: "relaxing" yerine "no timers", "pretty" yerine "cherry blossom petals on salmon".
3. Tek gönderide tek fikir.
4. İzleyiciye ne yapması gerektiğini söyleme; gözlem olarak kur ("I can't stop decorating this one plate" > "You need to try this").
5. Akılda kalan, oyuna özgü bir detayla bitir.

## 3. Aynı Fikri Üç Çerçevede Yaz

Her paket için 3 hook'tan en az biri farklı çerçevede olsun. Yabancı birinin duracağını seç.

| Çerçeve | Cozy Plates örneği |
|---|---|
| **Kazanç** | "One plate, zero timers, the calmest 7 seconds of your day." |
| **Kayıp** | "Cooking games that rush you are stealing your free time." |
| **Ders** | "I removed every timer from my cooking game. Here's what players did instead." |

## 4. Merak Döngüsü Açmanın 5 Yolu

Soru sor · bilgiyi ertele ("wait for the last petal") · zor bir şeyi sadeleştir · izleyicinin kafasına gir (zihin okuma) · gerilim kur (sos taşacak mı?).

## 5. Tıklama Yemi Nerede Başlar?

Güçlü hook yem değildir. **Tutulmayan söz yemdir.** Kapakta / ilk satırda verilen söz videoda gösterilmiyorsa hook elenir, ne kadar izlenirse izlensin.

## 6. Yayın Öncesi Teknik Kontrol Listesi

* [ ] Oyun kartındaki yasak ifadeler (`oyunlar/<oyun>.md`) metin, başlık ve kapakta geçmiyor.
* [ ] Dikey kapak (`1080×1920`): `kapak/overlay-1080x1920.png` ile kontrol edildi; tüm yazılar `x = 100..920`, `y = 260..1500` içinde ve %25 boyutta okunuyor.
* [ ] Bilibili kapağı (`1920×1080`): `kapak/overlay-1920x1080-bilibili.png` ile kontrol edildi; tüm yazılar `x = 240..1680` (`4:3` güvenli alan) içinde, sağ alt köşe boş.
* [ ] İki filigransız dikey versiyon üretildi (`_dikey_tiktok.mp4` ve `_dikey_muzikli.mp4`, ses seviyesi `~ -14 LUFS`).
* [ ] X gönderi ve yorumları `< 280` karakter; TikTok/Instagram/X metin kutularında karakter sayacı `> 0` doğrulanmadan yayın butonuna basılmadı.
* [ ] Hook dört soruluk hızlı kapıdan geçti; en az 3 alternatif yazıldı ve en az biri farklı çerçevede.
* [ ] Kapak alt yarısı kapatıldığında hâlâ konuyu anlatıyor, kapakta en çok 3 öğe var, kapak yazısı başlığı tekrar etmiyor (`kurgu-standardi.md` §5).
* [ ] Görüntünün tamamı gerçek oyun kaydı; üretken yapay zekâ görseli / videosu yok (`AGENTS.md` §3).
* [ ] Gönderi, `hook_id` ve `kapak_id` ile `olcum/kayit.csv` tablosuna işlendi.

> §1 hızlı kapı ve ek AI işaretleri, §2–§5: [avenoxai/hook-kutuphanesi](https://github.com/avenoxai/hook-kutuphanesi) `kontrol/puanlama.md` (CC BY 4.0) dosyasından uyarlandı; örnekler Cozy Plates için yeniden yazıldı.
