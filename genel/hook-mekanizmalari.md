# Türden Bağımsız Oyun Hook Mekanizmaları

Kalıplar eskir, insan psikolojisindeki mekanizmalar eskimez. Her oyun türü (cozy, aksiyon, roguelike, strateji, korku, bulmaca) aynı temel mekanizmaları kendi tonuna göre uyarlayabilir.

## 1. Üç Katmanlı Açılış (İlk 0,5 Saniye)
Kısa oyun videosunda hook üç katmanda aynı anda çalışır:
1. **Görsel Hook:** İlk karede hareket, kontrast, parlak odak veya şaşırtıcı sahne (boş ekran / logo girişi yok).
2. **Metin Hook'u:** Ekranda en fazla 6 kelimelik, %25 telefon boyutunda bile okunan net vaat veya soru.
3. **Ses Hook'u:** İlk 0,5 saniyede dikkat çeken somut oyun sesi (sos dökülme, kılıç çınlaması, UI pop, mekanik klik, ani sessizlik).

## 2. Oyunlar İçin 16 Hook Mekanizması

| # | Mekanizma | Ne Yapar? | Cozy / Rahatlatıcı Örnek | Aksiyon / Strateji / Diğer Tür Örneği |
|---|---|---|---|---|
| 1 | **Zihin okuma** | Oyuncunun bildiği hissiyatı ona geri söyler. | "Other cooking games gave me anxiety so I removed all timers." | "You always hoard healing potions for the final boss, right?" |
| 2 | **Ortak düşman** | Türdeki sevimsiz alışkanlığa karşı oyuncuyla aynı safta durur. | "No timers. No angry customers. Just plating." | "Zero pay-to-win. Zero daily chore lists. Just pure combat." |
| 3 | **Ödünç kanıt (Emek)** | Harcanan süreyi, deneme sayısını veya solo-dev emeğini gösterir. | "I spent 1 year solo developing a game just about plating food." | "It took me 40 hours to make this single parry animation feel right." |
| 4 | **Merak boşluğu** | İzleyicide cevapsız soru veya bekleme hissi bırakır. | "Wait for the cherry blossom petals at the end..." | "Wait until you see what happens when these two cards combo." |
| 5 | **Kıyas (1 mi 2 mi)** | İzleyiciyi yoruma teşvik eden iki güçlü seçenek sunar. | "Winter cabin or rainy city cafe? Comment 1 or 2!" | "Stealth build or glass cannon? Which one survives this room?" |
| 6 | **Ters hüküm** | Türün klişesinin tam tersini savunur. | "A cooking game where you literally cannot lose." | "A boss fight where attacking first is the worst mistake." |
| 7 | **Hikaye girişi** | Tek cümlelik samimi geliştirici sahnesi açar. | "I was burned out after work, so I built a tiny rainy cafe." | "I stayed up until 3 AM tuning enemy AI and now it outsmarts me." |
| 8 | **Etiketleme** | Hedef oyuncu kitlesine doğrudan seslenir. | "Games to play when your brain is completely fried." | "If you miss old-school tactical puzzles, look at this." |
| 9 | **Sonucu göster, sonra anlat** | En güzel bitmiş sahneyi 0. saniyede gösterir. | Bitmiş 4K suşi tabağı → nasıl dizildiğinin hızlı akışı. | Tam kurulu dev üs → 1. dakikadaki tek kulübeden nasıl büyüdüğü. |
| 10 | **Bedel / Kaçırma** | Mevcut alışkanlığın yorgunluğunu hissettirir. | "Stop letting cooking games stress you out." | "Stop playing roguelikes where every run feels identical." |
| 11 | **Öncesi / Sonrası** | Eski build ile yeni build arasındaki görsel sıçramayı gösterir. | "My tiny cafe 6 months ago vs today." | "Prototype cube vs final boss arena after 4 months of polish." |
| 12 | **Bug komedisi** | Komik bir geliştirme hatasını samimi şekilde paylaşır. | "I messed up the physics and the sushi launched into orbit." | "I broke the ragdoll physics and honestly I might keep it." |
| 13 | **Yoruma video ile cevap** | İzleyici önerisini oyuna ekleyip videoyla yanıt verir. | "You asked for a rainy night window, so I added it!" | "Someone said this boss was too easy, so I gave it a phase 2." |
| 14 | **Oyuncu / Playtest tepkisi** | Gerçek bir playtester'ın şaşkınlık veya gülümseme anını gösterir. | "Watch my friend spend 10 minutes perfecting one sushi plate." | "First time a playtester discovered the secret trapdoor." |
| 15 | **İsimli vaat** | Soruna veya hisse bir isim koyar, çözüm vaat eder. | "There's a name for this feeling: plating calm. This is it." | "It's called input lag panic. Here's how I removed it from my game." |
| 16 | **Çerçeve / Seviye** | Konuyu seviyeye veya merdivene çevirir; izleyici kendini bir basamağa koyar. | "Level 1 sushi plate vs Level 10 sushi plate." | "The 4 stages of every roguelike run. Most players quit at stage 2." |

## 3. Mekanizma Nasıl Seçilir

* **2–3 mekanizmayı üst üste koy.** Örnek: Ödünç kanıt + Merak boşluğu → "40 tries later, this is the sauce drizzle I kept."
* **Rahatlatan içerikte** cevapsız bir soru bırak (merak, kıyas); **öğreten / devlog içerikte** bir acıyı tetikle (ortak düşman, bedel).
* **Kanıt önce, vaat sonra.** Önce "neden bu videoyu izleyeyim" (güzel kare, rakam), sonra "ne alacağım".
* **Bedel zaferden iyi tıklanır,** ama video bedeli gerçekten göstermeli. Göstermiyorsa tıklama yemidir.
* Detaylı psikoloji ve tetikleyiciler: `genel/psikoloji.md`.

> #15 ve #16, [avenoxai/hook-kutuphanesi](https://github.com/avenoxai/hook-kutuphanesi) `hooklar/mekanizmalar.md` (CC BY 4.0) listesinden eklendi; örnekler oyunlara göre yeniden yazıldı.
