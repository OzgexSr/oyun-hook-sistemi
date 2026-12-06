# Açıklama (Caption) Yazım Kuralları

Video ekranda durdurur, açıklama ise izleyiciyi yoruma ve Steam'e taşır. Her açıklama yayından önce `_Bot/paket_kontrol.py` ile kontrol edilir.

## 1. Genel Yapı (Tüm Platformlar)

1. **1. satır, hook:** Ekrandaki yazının birebir tekrarı değil, onu tamamlayan cümle. Ekranda soru varsa açıklamada cevabın nasıl verileceği yazar (`Comment 1 or 2`).
2. **2. satır, somut detay + soru:** Oyuna özgü tek bir detay (isim testi) ve yorum getiren kısa bir soru.
3. **3. satır, CTA:** Her gün aynı cümle: `Free demo on Steam, link in bio`. Aynı CTA zamanla tanınır.
4. **Son satır, etiketler.**

## 2. Kelime ve Ton Kuralları

* Birinci ağızdan, kısa, günlük dil.
* **Arama kelimesi:** Her açıklamada doğal şekilde bir arama ifadesi geçer: `cozy cooking game`, `food plating game`, `cozy game on Steam`.
* **Emoji:** En fazla 2, satır sonlarında.
* **Yasak:** uzun tire (`—`), cümle bağlayan tire, tarih, fiyat, *immerse yourself / unleash / elevate / ultimate / game-changer*.
* Oyun kartındaki (`oyunlar/<oyun>.md`) yasak ifadeler geçerlidir.

## 3. Etiketler (3–4 adet)

* 1 sabit marka etiketi: `#cozyplates`
* 1 geniş etiket: `#cozygames`
* 1–2 içeriğe özel etiket: `#oddlysatisfying`, `#sushi`, `#foodart`, `#cozyvibes`, `#indiegame`
* X'te 2–3 etiket; Cumartesi `#ScreenshotSaturday`, Cuma `#FollowFriday` (yalnızca uygunsa).

## 4. Platforma Özel

| Platform | Kural |
|---|---|
| **TikTok** | Hook ve soru ilk satırda. Link açıklamada çalışmaz, `link in bio` yaz. |
| **Instagram Reels** | "Devamı" kesilmesinden önce yaklaşık ilk 125 karakter görünür; hook ve soru o kısımda. Açıklamaya link koyma, `link in bio`. |
| **YouTube Shorts** | Başlık = hook (kısa, 50–70 karakter). Açıklamadaki linkler tıklanamaz: link yerine `Search "Cozy Plates" on Steam` yaz. Tıklanabilir yol: kanal profil linki (bio UTM) ve Studio'daki **Related video** alanı (trailer'a bağla). |
| **X** | Format `metin-kaliplari.md` §1. Link gönderide mi ilk yanıtta mı daha iyi, `kayit.csv` ile test edilir. |
| **Bilibili** | Başlık `…｜《Oyun Adı》`. 简介'nin ilk cümlesi yorum sorusu (`评论区扣1还是2？`). 6 çekirdek etiket. |

## 5. Yorum ve Sabitleme

* Açıklamadaki soruyu ilk yorum olarak yaz ve sabitle (TikTok, YouTube, Instagram).
* Gelen yorumlara cevap taslağı hazırlanır, Özge onaylar (bkz. `AGENTS.md`).

## 6. Örnek (TikTok)

```
The most satisfying 6 seconds today ✨
Sauce drizzle and petals in my cozy cooking game. Which plate is next?
Free demo on Steam, link in bio
#cozyplates #cozygames #oddlysatisfying #sushi
```
