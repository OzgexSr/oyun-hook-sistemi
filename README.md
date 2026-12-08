# Oyun Hook Sistemi (Indie Game Marketing Repo)

Bağımsız oyunlar (**Cozy Plates** ve ileride geliştirilecek tüm yeni oyun projeleri) için kısa video, kapak (thumbnail), X, YouTube Shorts, Bilibili ve Steam pazarlama üretim, eleme ve ölçüm sistemi.

Temel hook mekanizmaları ve eleme ilkeleri [avenoxai/hook-kutuphanesi](https://github.com/avenoxai/hook-kutuphanesi) (CC BY 4.0) kaynağından uyarlanarak bağımsız oyun pazarlamasına göre genişletilmiştir.

## Klasör Yapısı

| Yol | Amaç |
|---|---|
| [AGENTS.md](AGENTS.md) | Yapay zekâ ajanları (Antigravity vb.) için yapılandırılmış çalışma kuralları ve yetki sınırları |
| [genel/hook-mekanizmalari.md](genel/hook-mekanizmalari.md) | Türden bağımsız 16 oyun hook mekanizması, ses hook katmanı, aksiyon/strateji/cozy uyarlama örnekleri ve mekanizma seçme kuralları |
| [genel/psikoloji.md](genel/psikoloji.md) | Hook'ların neden çalıştığı: 8 bilişsel yanlılık, 10 paylaşım tetikleyicisi, başlık ailesi tetikleri ve izleyicinin kapak → başlık → kapak karar akışı |
| [genel/aciklama-kurallari.md](genel/aciklama-kurallari.md) | Tüm platformlar için açıklama (caption) yapısı, arama kelimeleri, etiket kuralları, Shorts link kuralı ve ilk yorum sabitleme |
| [genel/metin-kaliplari.md](genel/metin-kaliplari.md) | X gönderi formatı, 12 açılış kalıbı, giriş etiketleri ve X gözlemleri; YouTube başlık sistemi (5 hata + 7 aile), Bilibili başlık ve 18–22 sn kurgu tarifi |
| [genel/platform-kurallari.md](genel/platform-kurallari.md) | Platform ölçüleri, güncel güvenli alanlar, UTM kuralları ve kanal stratejisi |
| [genel/kurgu-standardi.md](genel/kurgu-standardi.md) | Temiz master akışı, Unity Recorder / DaVinci Resolve ayarları, 3 süre bandı testi, kapak okunabilirliği (alt yarı testi, 3 öğe), kanıt → vaat → plan açılışı, yardımcı araçlar ve AI görüntü yasağı |
| [genel/puanlama-ve-eleme.md](genel/puanlama-ve-eleme.md) | Vaat testi, İsim testi, Virallik denklemi, dört soruluk hızlı kapı, "AI yazmış" işaretleri, belirsiz hook düzeltme, 3 çerçeve, tıklama yemi tanımı ve yayın öncesi kontrol listesi |
| [oyunlar/_sablon.md](oyunlar/_sablon.md) | Yeni oyun eklendiğinde kopyalanacak boş oyun kartı şablonu |
| [oyunlar/cozy-plates.md](oyunlar/cozy-plates.md) | Cozy Plates'e özel vaat, içerik sütunları, yasak ifadeler ve çıkış fazı takvimi |
| [sablonlar/video-brief.md](sablonlar/video-brief.md) | Tek bir kısa video çekimi / kurgusu için standart brief şablonu |
| [hook-bankasi.csv](hook-bankasi.csv) | ID'li (`H001`...) hook bankası: mekanizma, metin, oyun ve performans durumu (`taslak / denendi / kazanan / elendi`) |
| [kapak/](kapak/) | `overlay-1080x1920.png` (TikTok/Shorts UI + IG 3:4) ve `overlay-1920x1080-bilibili.png` (4:3 güvenli alan) rehber katmanları |
| [olcum/kayit.csv](olcum/kayit.csv) | Tüm paylaşımların 48–72 saatlik izlenme, `ort_izlenen_yuzde`, `kalma_yuzde` ve Steam wishlist performans kayıt tablosu |
| [olcum/haftalik.md](olcum/haftalik.md) | Haftalık 15 dakikalık değerlendirme: en iyi 3 / en kötü 3, outlier avı ve sisteme geri beslenecek ders |

## 6 Adımlık Üretim ve İterasyon Döngüsü

1. **Tek Fikir Seç:** Her videoda tek bir duygu veya tek bir mekanik sat. Zayıf fikri hook kurtarmaz.
2. **Mekanizma Eşleştir:** `genel/hook-mekanizmalari.md` içinden 1 veya 2 mekanizma seç ve `hook-bankasi.csv` tablosuna ID ile kaydet.
3. **3 Alternatif Yaz:** Aynı klip için 3 farklı hook (en az biri farklı çerçevede: kazanç / kayıp / ders) ve 2 farklı kapak başlığı yaz; `sablonlar/video-brief.md` ile planla.
4. **Eleme Testinden Geçir:** `genel/puanlama-ve-eleme.md` kontrollerinden geçir (Vaat testi, İsim testi, AI izi filtresi).
5. **İlk 2 Saniyede Sözü Tut:** Kapak ve ilk satırdaki vaadi ilk 0,5–2 saniyede gerçek oynanış görüntüsü + ses hook'u ile kanıtla.
6. **Ölç ve Geri Besle:** 48–72 saat sonra verileri `olcum/kayit.csv` dosyasına işle, haftalık olarak `olcum/haftalik.md` üzerinden kazananları ölçekle, kaybedenleri `hook-bankasi.csv` içinde kapat.

## Lisans ve Atıf

Temel hook mekanizmaları ve puanlama çerçevesi [avenoxai/hook-kutuphanesi](https://github.com/avenoxai/hook-kutuphanesi) (CC BY 4.0) kaynağından uyarlanmıştır.
