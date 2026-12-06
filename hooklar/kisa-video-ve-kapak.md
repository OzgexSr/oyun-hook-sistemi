# Kısa Video ve Kapak Hook Sistemi (Oyunlar İçin)

Kısa oyun videosunda hook yalnızca bir cümle değildir: **ilk 0,5 saniyedeki hareket, ekrandaki metin ve kapak karesi** birlikte çalışır.

## 1. İlk Yarım Saniye Kuralı

* Boş ekran, logo girişi, yavaş fade-in veya "Selam, oyunum..." girişi yok.
* Video, eylemin tam ortasından başlar (sos dökülürken, tabağa parça otururken, oda mevsim değiştirirken).
* **Açılış sırası:** `Kanıt (0–2 sn, oyunun en iştah açıcı/dikkat çekici karesi)` → `Vaat / Kontrast (2–5 sn)` → `CTA (son 1,5–2 sn: Free Steam Demo + Wishlist)`.
* **Süre eşiği:** TikTok/Reels/Shorts dikey videoları mutlaka **6–9 saniye** aralığında olsun (`<5 sn` videolar TikTok keşfet filtresine takılabiliyor).

## 2. Oyunlar İçin 10 Temel Hook Mekanizması

| # | Mekanizma | Oyunda Nasıl Çalışır? | Cozy Plates Örneği | Diğer Oyunlara Uyarlama |
|---|---|---|---|---|
| 1 | **Zihin okuma** | Oyuncunun bildiği bir hissiyatı ona geri söyler. | "Other cooking games gave me anxiety so I removed all timers." | "Ever quit a [tür] game because of [can sıkan mekanik]?" |
| 2 | **Ortak düşman** | Türdeki sevimsiz bir alışkanlığa karşı oyuncuyla aynı safta durur. | "No timers. No angry customers. Just plating." | "Zero pay-to-win. Zero grind. Just [çekirdek zevk]." |
| 3 | **Ödünç kanıt (Emek)** | Harcanan zamanı, tek geliştirici emeğini veya somut sayıyı gösterir. | "I spent 1 year solo developing a game just about plating food." | "300 hours later, this [mekanik] finally feels right." |
| 4 | **Merak boşluğu** | İzleyicide cevapsız bir soru veya bekleme hissi bırakır. | "Wait for the cherry blossom petals at the end..." | "Wait until you see what happens when you mix these two." |
| 5 | **Kıyas (1 mi 2 mi)** | İzleyiciyi yoruma zorlayan iki güçlü görsel seçenek sunar. | "Winter cabin or rainy city cafe? Comment 1 or 2!" | "Build A or Build B? Which one survives longer?" |
| 6 | **Ters hüküm** | Türün klişesinin tam tersini savunur. | "A cooking game where you literally cannot lose." | "A boss fight where attacking is the worst mistake." |
| 7 | **Hikaye girişi (Sahne)** | Tek cümlelik samimi geliştirici sahnesi açar. | "I was burned out after work, so I built a tiny rainy cafe." | "I accidentally broke the physics engine and kept it as a feature." |
| 8 | **Etiketleme** | Hedef oyuncu kitlesine doğrudan seslenir. | "Games to play when your brain is completely fried." | "If you loved [benzer his], this tiny indie is for you." |
| 9 | **Sonucu göster, sonra anlat** | En güzel bitmiş sahneyi ilk 1 saniyede gösterir. | Bitmiş 4K suşi tabağı → nasıl dizildiğinin hızlı klibi. | Final boss / tam kurulu üs → 1. günden nasıl büyüdüğü. |
| 10 | **Bedel / Kaçırma hissi** | Mevcut alışkanlığın stresini hissettirir, rahatlamayı sunar. | "Stop letting cooking games stress you out." | "Stop wasting hours on bloated menus." |

## 3. Oyun Videolarında Kapak (Thumbnail) Formülü ve Güvenli Alanlar

* **Dikey Kapak (`1080×1920`, `9:16` · TikTok / Instagram Reels / YouTube Shorts):**
  * **Platform UI Güvenli Alanı (kesilme ve buton çakışmasını önler):**
    * Üst boşluk: `y = 0..220` boş bırakılır (üst bar / Takip Edilenler & Sizin İçin sekmeleri).
    * Sağ boşluk: `x = 920..1080` (`160 px`) boş bırakılır (beğeni, yorum, kaydet, paylaş ikonları).
    * Alt boşluk: `y = 1560..1920` (`360 px`) boş bırakılır (kullanıcı adı, açıklama ve müzik şeridi).
    * Sol boşluk: `x = 0..100` (`100 px`) kenar nefes payı.
  * **Instagram Profil Izgarası Güvenli Alanı:**
    * Yeni `4:5` profil ızgarası (`1080×1350`): **`y = 285..1635`** arası görünür.
    * Eski/kare `1:1` önizleme (`1080×1080`): **`y = 420..1500`** arası görünür.
  * **Ortak Altın Güvenli Alan (Tüm Dikey Platformlar İçin):**
    * Tüm ana başlıklar, rozetler ve görsel odak noktası **`x = 100..920`** ve **`y = 300..1500`** kutusunun içinde kalır (`1:1` kare önizlemede de başlığın kesilmemesi için ana başlık `y = 430..640`, alt rozet `y = 1320..1460` bandına konur).
  * **Görsel Yerleşim:**
    * Üst bant (`y = 320..560`): 2 ila 4 kelimelik dev kontrast başlık (ör. `ZERO TIMERS`, `1 OR 2?`, `PURE PLATING`).
    * Orta odak (`y = 560..1320`): Oyunun en parlak, doygun, net yakın plan karesi.
    * Alt rozet (`y = 1320..1460`): Tek bir küçük rozet (`FREE STEAM DEMO`).
* **Yatay Bilibili Kapağı (`1920×1080`, `16:9` tuval + `4:3` güvenli alan):**
  * Tüm yazılar ve rozetler mutlaka **`x = 285..1635`** ve **`y = 80..980`** (ortadaki `4:3` ana sayfa kırpma güvenli alanı) içinde kalır.
  * Sağ alt köşe (`x = 1400..1635, y = 860..1080`) süre etiketi için tamamen boş bırakılır.
  * Çince büyük başlık + net kontrast (ör. `零倒计时摆盘`, `冬日雪屋 VS 雨夜咖啡馆`).

## 4. Kurgu ve Ses Standardı

* Dikey videolarda (TikTok'a yüklenecek ana kopya) **arka plan müziği gömme**; zengin ASMR SFX (pop, çıtırtı, dökülme, yumuşak whoosh, final chime) ekle. Müzik TikTok içinden seçilip indirilen kopya X / Reels / Shorts'ta kullanılır.
* Bilibili yatay videosu `18–22 saniye` 3 bölümlü hikaye montajı + özgün sakin lofi + SFX + Çince altyazı ile hazırlanır.
