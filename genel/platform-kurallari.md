# Platform Kuralları, Ölçüler ve Güvenli Alanlar

> **Son doğrulama tarihi:** `2026-12` (Platform arayüzleri değiştiğinde bu tarih ve koordinatlar güncellenir.)

## 1. Dikey Video ve Kapak (`1080×1920`, `9:16`)

TikTok, Instagram Reels ve YouTube Shorts için ortak tuval `1080×1920` pikseldir.

* **Platform Arayüz (UI) Güvenli Alanı:**
  * Üst boşluk: `y = 0..220` boş (üst sekmeler / durum çubuğu).
  * Sağ boşluk: `x = 920..1080` (`160 px`) boş (beğeni, yorum, kaydet, paylaş butonları).
  * Alt boşluk: `y = 1560..1920` (`360 px`) boş (kullanıcı adı, açıklama ve ses şeridi).
  * Sol nefes payı: `x = 0..100` (`100 px`).
* **Instagram Profil Izgarası (`3:4` dikey kırpma, Ocak 2025 sonrası güncel):**
  * Izgara görünümü `1080×1440` (`3:4`), yani `1080×1920` tuvalde **`y = 240..1680`** arası görünür.
* **Ortak Altın Güvenli Alan (Tüm Dikey Platformlar İçin):**
  * Tüm ana başlıklar, rozetler ve görsel odak **`x = 100..920`**, **`y = 260..1500`** içinde tutulur.
  * Rehber katmanı: `kapak/overlay-1080x1920.png`.
* **YouTube Shorts Özel Kapağı:**
  * YouTube masaüstü ve mobilde özel Shorts kapak yüklemesini destekler. Shorts kapaklarında yerel A/B testi olmadığı için kapak karşılaştırması `olcum/kayit.csv` üzerinden yapılır. `#Shorts` etiketi zorunlu değildir ancak eklemenin zararı yoktur.

## 2. Bilibili Yatay Video ve Kapak (`1920×1080`, `16:9`)

* **4:3 Ana Sayfa Kırpma Güvenli Alanı:**
  * `1080` yükseklikte gerçek `4:3` genişliği `1440 px` eder → **`x = 240..1680`** ve **`y = 80..980`**.
  * Sağ alt köşe (`x = 1440..1680, y = 860..1080`) video süre etiketi için boş bırakılır.
  * Rehber katmanı: `kapak/overlay-1920x1080-bilibili.png`.
* **Kategori ve Etiketler:** Kategori (`分区`) her zaman `游戏`. Varsayılan 3 etiket (`短片`, `剪辑`, `原创`) silinip 6 çekirdek etiket eklenir (`独立游戏`, `单机游戏`, `Steam游戏` + oyuna özel 3 etiket).
* **Çince Steam Sayfası Koşulu:** Bilibili trafiğini yalnızca İngilizce bir mağaza sayfasına yönlendirmek dönüşümü düşürür. Bilibili'ye ağırlık vermeden önce mağaza açıklamasının Basitleştirilmiş Çince çevirisini hazırla; oyun içi Çince yoksa başlık veya açıklamada dürüstçe belirt.

## 3. X (Twitter) Kuralları

* **Karakter limiti:** Gönderi ve yorumlarda kesinlikle `< 280` karakter (URL'ler 23 karakter sayılır; güvenli metin hedefi `160–220` karakter).
* **Link yerleşimi A/B testi:** Linkli gönderilerin erişim kaybetmesi yaygın bir gözlem olduğundan, aynı formatta linki doğrudan gönderiye koymak ile ilk yanıta koymayı `olcum/kayit.csv` üzerinden test et.
* **Topluluk yorumları:** Normal devlog gönderilerinin altına spam link bırakma; önce geliştiricinin oyunundaki somut bir detayı öv. Kendi linkini yalnızca "drop your game" / promo başlıklarında paylaş.

## 4. Steam UTM ve Platform Emek Dağılımı

* **UTM şeması:** `utm_source=<platform>&utm_medium=social&utm_campaign=<oyun>_2026w49&utm_content=<hook_id>`
* **Düşük hacim eşiği uyarısı:** Steamworks dış trafik raporu yalnızca Steam'e giriş yapmış web ziyaretçilerini sayar ve minimum eşiğin altındaki UTM kombinasyonlarını gizler. Bu yüzden düşük trafikte `utm_content` değerini aşırı parçalama; haftalık kampanya veya platform bazlı temiz kodlar kullan.
* **Emek dağılımı:** Beş platforma körlemesine eşit zaman ayırma. Aylık Steam UTM wishlist verisine göre en çok wishlist getiren 2 kanala ağırlık ver.
* **Diğer Kanallar (Yer Tutucu):** Reddit (`r/IndieGaming`, oyuna özel alt topluluklar), Discord duyuru şablonu ve tür içi yayıncı / içerik üretici listesi.
