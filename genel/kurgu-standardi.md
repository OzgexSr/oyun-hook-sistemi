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

## 4. Kapak Okunabilirlik ve Marka Tutarlılığı

* **%25 Boyut Testi:** Kapağı kaydetmeden önce %25 ölçekte (telefon akış boyutu) kontrol et. Başlık bu boyutta bir bakışta okunmuyorsa metni kısalt.
* **Marka Tutarlılığı:** Tek başlık fontu, tek rozet stili ve Steam kapsülüyle aynı renk paletini kullan ki oyuncu Steam'e geçtiğinde oyunu anında tanısın. Çince kapaklar için açık lisanslı tek bir font (ör. **Noto Sans SC**) sabitle.
* **Video içi temiz kapak karesi:** TikTok kapağı videodan kare seçerek yapıldığında yazısız, odak noktası merkezde en az 1 temiz kare planla.
