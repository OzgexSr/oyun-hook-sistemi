# AGENTS.md (Yapay Zekâ Ajanları İçin Çalışma Kuralları)

Bu dosya, pazarlama ve içerik üretim akışını yürüten yapay zekâ ajanlarının (Antigravity, Claude vb.) her oturumda istisnasız uyacağı yapılandırılmış kuralları tanımlar. **Başka belgelerle çelişki olursa bu repo (`_Bot/Oyun_Hook_Sistemi/`) geçerlidir.**

## 1. Okuma Sırası
1. İlgili oyunun kartını oku: `oyunlar/<oyun-adi>.md` (ör. `oyunlar/cozy-plates.md`).
2. Güncel platform sınırlarını, açıklama ve metin kalıplarını kontrol et: `genel/platform-kurallari.md`, `genel/aciklama-kurallari.md` ve `genel/metin-kaliplari.md`.
3. Hook yazarken mekanizmayı `genel/hook-mekanizmalari.md`, sebebini `genel/psikoloji.md` üzerinden seç; yayından önce `genel/puanlama-ve-eleme.md` kontrollerinden geçir.
4. Yeni hook yazmadan önce `hook-bankasi.csv` tablosuna bak; `elendi` işaretli kalıpları tekrar etme, `kazanan` kalıplardan yeni varyasyon üret.

## 2. Yetki Sınırları
* **Onaysız yayın yok:** Her günün video, kapak ve metin paketi kullanıcının (Özge'nin) açık onayı olmadan yayınlanmaz.
* **Steamworks erişimi yok:** Ajanın Steamworks paneline doğrudan erişimi yoktur; wishlist ve Steam UTM verileri kullanıcı (veya kullanıcının paylaştığı dışa aktarımlar) üzerinden girilir.
* **Rakam uydurma yasağı:** Ajan `olcum/kayit.csv` tablosuna yalnızca platform analiz ekranında bizzat gördüğü değerleri yazar; görmediği veya henüz oluşmamış hücreleri kesinlikle boş bırakır.

## 3. Kesin Yasaklar
* Oyun kartındaki `Yasak İfadeler` listesini (ör. yayıncı görüşmesi sırasında fiyat veya kesinleşmemiş çıkış tarihi) asla metin, başlık, kapak veya videoya koyma.
* Sosyal medya metinlerinde ve yorumlarda cümle bağlamak için uzun tire (`—`) veya yapay tire (`-`) kullanma.
* "AI yazmış" klişelerini (*immerse yourself, unleash, elevate, game-changer, ultimate*) kullanma.
* Orijinal oyun görüntüsü veya kullanıcı onayı olmadan tıklama yemi (clickbait) vaat verme.
* **Üretken yapay zekâ görseli / videosu kullanma** (Higgsfield, Seedance, Topview, Kling vb.). Tüm görüntü gerçek oyun kaydıdır; Steam AI beyanı "yalnızca kod desteği" şeklindedir (`genel/kurgu-standardi.md` §7).
* Rakam uydurma kuralı hook metinleri için de geçerlidir: "40 tries", "1 year" gibi emek sayıları yalnızca Özge'nin verdiği gerçek sayılarla yazılır.

## 4. Render ve Paket Kontrol Kuralları
* Her `ffmpeg` / Remotion render işleminin hata çıktısını `_Bot/logs/render_<tarih>.txt` dosyasına yaz.
* Render başarısız olursa **en fazla 1 kez** tekrar dene; yine olmazsa dur ve log dosyasının son 20 satırını kullanıcıya göster (aynı denemeyi döngüde tekrarlama).
* Uzun render'ları arka planda çalıştır ve bitmesini bekle; komut zaman sınırına takılmasın.
* Her paketi `HAZIR` işaretlemeden ve kullanıcı onayına sunmadan önce mutlaka `python _Bot/paket_kontrol.py "Hazir_Paketler/<tarih>"` çalıştır. Hata varsa düzeltip tekrar çalıştır; **`PAKET HAZIR`** çıktısı alınmadan onaya getirme.

## 5. Tarayıcı, Zamanlama ve Yayın Doğrulama Kuralları
* Paylaşım işlemlerinde kullanıcının oturumlu gerçek tarayıcısını kullan; işletim sistemi dosya seçicisini otomatik tetikleme (dosya yüklemesini kullanıcı yapar).
* Yayın / Paylaş butonuna basmadan önce **karakter sayacının `> 0`** olduğunu ve X gönderi/yorumlarının **`< 280` karakter** sınırında kaldığını mutlaka doğrula.
* TikTok, Instagram, X gibi editörlerde `fill` yerine gerçek klavye olayı (`type_text` / doğrulanmış metin ekleme) kullan; metnin kutuda kaldığını ve sayacın güncellendiğini teyit etmeden paylaşma.
* Paylaşım ve zamanlama saatleri `genel/platform-kurallari.md` §5 tablosuna göre yürütülür (hafta içi 10:00 paket, 10:00–13:00 yükleme; Bilibili 15:00, TikTok/Shorts/Reels 18:00, X 18:30; hafta sonu paketleri Cuma günü hazırlanır ve zamanlanır). İlk gün her platformun yerleşik zamanlayıcısını dene ve çalışmayan varsa kullanıcıya bildir.

## 6. Ölçüm ve Geri Besleme Sorumluluğu
* Yayınlanan her gönderiyi yayın saati (`saat`), `hook_id` ve `kapak_id` (varyant harfli: `K_DEC04a`) ile `olcum/kayit.csv` tablosuna ekle.
* Haftalık değerlendirmede `olcum/haftalik.md` başlangıç fazı kuralına uyarak `hook-bankasi.csv` durumlarını (`denendi` → `kazanan` / `elendi`) güncelle.
