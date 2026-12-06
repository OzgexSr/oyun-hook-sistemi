# Platform Kuralları, Ölçüler ve Güvenli Alanlar

> **Not:** Platform arayüzleri sık değiştiği için her platformun kendi doğrulama durumu ayrı belirtilir.

## 1. Dikey Video ve Kapak (`1080×1920`, `9:16`)

TikTok, Instagram Reels ve YouTube Shorts için ortak tuval `1080×1920` pikseldir *(Instagram `3:4` ızgara ve Shorts özel kapak doğrulaması: `2026-12`)*.

* **Platform Arayüz (UI) Güvenli Alanı:**
  * Üst boşluk: `y = 0..220` boş (üst sekmeler / durum çubuğu).
  * Sağ boşluk: `x = 920..1080` (`160 px`) boş (beğeni, yorum, kaydet, paylaş butonları).
  * Alt boşluk: `y = 1560..1920` (`360 px`) boş (kullanıcı adı, açıklama ve ses şeridi).
  * Sol nefes payı: `x = 0..100` (`100 px`).
* **Instagram Profil Izgarası (`3:4` dikey kırpma, Ocak 2025 sonrası güncel):**
  * Izgara görünümü `1080×1440` (`3:4`), yani `1080×1920` tuvalde **`y = 240..1680`** arası görünür.
* **Ortak Altın Güvenli Alan ve 3 Bantlı Yerleşim:**
  * Tüm ana başlıklar, rozetler ve görsel odak **`x = 100..920`**, **`y = 260..1500`** içinde tutulur.
  * **Üst bant (`y = 280..540`):** 2 ila 4 kelimelik dev kontrast başlık.
  * **Orta odak (`y = 540..1320`):** Oyunun en parlak, doygun, net yakın plan karesi.
  * **Alt rozet (`y = 1320..1470`):** Tek bir küçük rozet (`FREE STEAM DEMO`).
  * Rehber katmanı: `kapak/overlay-1080x1920.png`.
* **YouTube Shorts Özel Kapağı:**
  * YouTube masaüstü ve mobilde özel Shorts kapak yüklemesini destekler. Shorts kapaklarında yerel A/B testi olmadığı için kapak karşılaştırması `olcum/kayit.csv` üzerinden yapılır. `#Shorts` etiketi zorunlu değildir ancak eklemenin zararı yoktur.

## 2. Bilibili Yatay Video ve Kapak (`1920×1080`, `16:9`)

* **4:3 Ana Sayfa Kırpma Güvenli Alanı *(doğrulama bekliyor: bir sonraki Bilibili yükleme önizlemesinde teyit edilip tarih eklenecek)*:**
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

* **Aktif UTM şeması (mevcut trafik seviyesi):** `utm_source=<platform>&utm_medium=social&utm_campaign=<oyun>_2026wXX`
* **Neden `utm_content` şimdilik yok?** Steamworks dış trafik raporu yalnızca Steam'e giriş yapmış web ziyaretçilerini sayar ve minimum eşiğin altındaki UTM kombinasyonlarını rapordan çıkarır. Aylık ziyaret birkaç yüze ulaştığında hook/kapak kırılımı için `utm_content=<hook_id>_<kapak_id>` eklenir.
* **Emek dağılımı:** Beş platforma körlemesine eşit zaman ayırma. Aylık Steam UTM wishlist verisine göre en çok wishlist getiren 2 kanala ağırlık ver.
* **Diğer Kanallar (Yer Tutucu):** Reddit (`r/IndieGaming`, oyuna özel alt topluluklar), Discord duyuru şablonu ve tür içi yayıncı / içerik üretici listesi.

## 5. Paylaşım Saatleri ve Zamanlama (TR Saati)

* **Hafta içi akışı:**
  * Paket en geç **10:00**'a kadar hazırlanır ve `paket_kontrol.py` ile doğrulanır.
  * Yükleme ve zamanlama işlemleri **10:00–13:00** arasında kullanıcı ile birlikte yapılır.
* **Hafta sonu akışı:** Cumartesi ve Pazar paketleri **Cuma günü** hazırlanır, yüklenir ve aşağıdaki saatlere zamanlanır.
* **Platform yayın saatleri (yerleşik zamanlayıcılarla):**
  * **Bilibili:** `15:00` (`定时发布`)
  * **TikTok:** `18:00` (TikTok Studio zamanlayıcı)
  * **YouTube Shorts:** `18:00` (YouTube Studio zamanlayıcı)
  * **Instagram Reels:** `18:00` (Meta Business Suite zamanlayıcı)
  * **X:** `18:30` (X yerleşik zamanlayıcı)
* **İlk gün zamanlayıcı testi:** Her platformun zamanlayıcısı ilk gün denenir; çalışmayan platform kullanıcıya bildirilir ve o platformda paylaşım kullanıcının müsait saatinde anında yapılır.
* Her paylaşımın yayın saati `olcum/kayit.csv` içindeki `saat` sütununa kaydedilir.
