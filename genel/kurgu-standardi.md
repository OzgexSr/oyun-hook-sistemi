# Kısa Video Kurgu ve Kapak Üretim Standardı

## 1. İki Dikey Versiyon ve Filigransız Master Akışı (KRİTİK)

* **TikTok'tan indirilen video yasak:** TikTok filigranlı videolar Instagram keşfet algoritması tarafından bastırılır ve TikTok kütüphanesindeki müziklerin lisansı diğer platformlara taşınmaz. **TikTok'tan indirilen videoyu hiçbir platformda kullanma.**
* **Her paket için dikey videonun iki versiyonu üretilir (`1080×1920`, filigransız):**
  1. `cozyplates_<tarih>_dikey_tiktok.mp4`: **Sadece ASMR ses efektleri, müzik yok.** Yalnızca TikTok'a yüklenir; müziği Özge TikTok uygulamasından ekler.
  2. `cozyplates_<tarih>_dikey_muzikli.mp4`: **ASMR ses efektleri + Bilibili videolarında kullanılan özgün telifsiz lofi müzik (`~ -14 LUFS`).** Instagram Reels, YouTube Shorts ve X'e bu dosya yüklenir.

## 2. Süre Bandı Testi (Hipotez Odaklı)

* `<5 sn` videoların TikTok keşfet filtresinde zayıf kalması test edilecek bir **hipotezdir**, değişmez kanun değildir.
* Tek bir süreye kilitlenmek yerine 3 farklı süre bandını test edip `olcum/kayit.csv` ile karşılaştır:
  * **Kısa döngü (`7–9 sn`):** Yüksek tamamlanma ve tekrar izlenme (loop) odaklı.
  * **Orta hikaye (`12–15 sn`):** Kontrast + kısa oynanış akışı.
  * **Mini devlog (`25–35 sn`):** Süreç/emek gösterimi, yoruma cevap veya öncesi/sonrası.
* **Döngü sonu (Loop):** Son kareyi ilk kareye görsel veya ses olarak bağlamak tekrar izlenme oranını artırır.

## 3. Render, Çerçeveleme ve Hook Yazısı Kuralları

* **0. karede tam görünür hook:** Hook yazısı videonun **0. karesinde** tam görünür olur; giriş (fade-in / slide-in) animasyonu kullanılmaz.
* **Bulanık kenarlık yasak (Tam ekran kırpma):** Kaynak klip yataysa dikey videoyu bulanık kenarlı (`blurred pillarbox`) yapma. Tam ekran `1080×1920` kırp; gerekirse kamera tabak veya sahne boyunca yumuşakça kaysın (pan).
* **Log ve yeniden deneme sınırı:** Her `ffmpeg` / Remotion render hata çıktısı `_Bot/logs/render_<tarih>.txt` dosyasına yazılır. Render başarısız olursa en fazla 1 kez tekrar denenir; yine olmazsa durulup log'un son 20 satırı kullanıcıya gösterilir.
* **Arka plan render:** Uzun render komutları arka planda çalıştırılır ve bitmesi beklenir; komut zaman sınırına takılmaz.

## 4. Unity ve DaVinci Resolve Hazırlığı

* **Unity kayıt düzeni:** Unity Recorder ile doğrudan `1080×1920`, `60 fps` dikey kayıt; tek tuşla UI gizleme; pazarlama/orbit kamera; yavaş çekim klipler için `Time.timeScale` kısayolu.
* **DaVinci Resolve şablonu:** `1080×1920` timeline, üst katmanda `kapak/overlay-1080x1920.png` (render öncesi kapatılır), ses yüksekliği hedefi **`-14 LUFS`**.
* **Gömülü altyazı / ekran yazısı:** Sesi kapalı izleyenler için kısa ekran yazısı (satır başına en fazla 6 kelime, en az 1,5 sn ekranda kalma) videonun içinde yer alır.

## 5. Kapak Okunabilirlik ve Marka Tutarlılığı

* **%25 Boyut Testi:** Kapağı kaydetmeden önce %25 ölçekte (telefon akış boyutu) kontrol et. Başlık bu boyutta bir bakışta okunmuyorsa metni kısalt.
* **Marka Tutarlılığı:** Tek başlık fontu, tek rozet stili ve Steam kapsülüyle aynı renk paletini kullan ki oyuncu Steam'e geçtiğinde oyunu anında tanısın. Çince kapaklar için açık lisanslı tek bir font (ör. **Noto Sans SC**) sabitle.
* **Video içi temiz kapak karesi:** TikTok kapağı videodan kare seçerek yapıldığında yazısız, odak noktası merkezde en az 1 temiz kare planla.
* **Alt yarı testi:** Kapağın alt yarısını kapat. Kalan kısım hâlâ konuyu (hangi yemek, hangi duygu) anlatıyor mu? Anlatmıyorsa odak karesini yukarı taşı.
* **En çok 3 öğe:** Kapakta en fazla 3 görsel öğe (ör. tabak + 2–4 kelimelik başlık + tek rozet). Fazlası telefonda kaybolur.
* **Kapak yazısı başlığı tekrar etmez:** Başlık "bana ne var" sorusunu cevaplar, kapak onu görsel olarak doğrular (`genel/psikoloji.md` §4).
* **Referans topla, mekanizmayı taşı:** Her ay tür içinden 10–15 iyi performans gösteren kapak topla; görüntüyü değil, çalışma sebebini (kontrast, merak, renk bloğu) kendi oyununa taşı.
* **Stillerin raf ömrü var:** Herkesin kopyaladığı kapak stili zayıflar. Kazanan stil de 4–6 haftada bir varyasyonla tazelenir.

## 6. Açılış Sırası: Kanıt, Vaat, Plan

* **Kanıt (0–2 sn):** En güzel / en tatmin edici kare. "Neden izleyeyim" sorusunun cevabı.
* **Vaat:** Ekran yazısı veya ilk satır: bu videodan ne alacağım (rahatlama, merak cevabı, seçim).
* **Plan:** Videonun geri kalanı vaadi adım adım tutar.
* **Seslendirme / konuşma kullanılırsa** ilk kelime yarım saniyeden önce gelir; "Hi guys, in this video" yok. Kayıt başındaki nefesi ve boşluğu kes, video cümlenin ortasında başlıyormuş gibi olsun.
* **Emek göster:** Mini devlog bandında süreci göster (kaç saat, kaç deneme), yalnız sonucu değil.

## 7. Yardımcı Araçlar ve Görüntü Kuralı

* **Görüntü kuralı (KESİN):** Tüm görüntü gerçek oyun kaydıdır. Higgsfield, Seedance, Topview, Kling vb. ile **üretken yapay zekâ görseli veya videosu kullanılmaz.** Steam AI beyanımız "yapay zekâ yalnızca kod desteği için kullanıldı" şeklindedir; Steam sayfasına giren materyalde AI görüntü kullanılırsa beyan güncellenmek zorundadır. Yapay zekâ yalnızca kurgu, kod ve metin tarafında kullanılır.
* **Önerilen açık kaynak araçlar** (Avenox'un 250 repo incelemesinden seçildi; ayrıntı yerel çalışma klasöründe, repo dışı: `_Bot/AVENOX_REPO_SECIMI.md`):
  * [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0): HTML/CSS sahnelerini MP4'e çevirir. Kinetik vurgu yazısı, CTA son kartı ve kapak karesi render etmek için. *(Kinetik yazı yalnızca 0. kareden sonraki vurgu ve CTA kartlarında kullanılır; 0. karedeki ana hook sabit ve tam görünürdür, bkz. §3.)*
  * [claude-motion-design](https://github.com/howseen-ai/claude-motion-design): müziğin vuruş haritasını çıkarır; lofi kesimlerini vuruşa oturtmak için.
  * [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics): kinetik yazı ritmi ve "riskli yerleri insana dinlet" adımı.
  * [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill): kırpma, 9:16, altyazı işlerini standartlaştırmak için.
  * Repolar olduğu gibi kurulmaz; yalnızca işe yarayan parça alınır, fontlar ve renkler oyun kartındaki paletle kalır. `onetake` ticari lisans istediği için kullanılmaz.

> §5 alt yarı / 3 öğe / referans / raf ömrü ve §6: [avenoxai/hook-kutuphanesi](https://github.com/avenoxai/hook-kutuphanesi) (CC BY 4.0) `KAYNAKLAR.md` kapak notları ve `hooklar/kisa-video.md` dosyasından uyarlandı.
