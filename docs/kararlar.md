# rubyyard — kullanıcı kararları (yalnızca güncel olanlar)

Bu dosya ilgili işe başlarken okunur, her oturumda değil. Bir karar değişince **eskisinin üstüne yaz**, altına "eski" notu ekleme.
Tarih, kararın ne zaman verildiğini gösterir. Eski tarihli bir karar yeni durumda saçma kalıyorsa kullanıcıya sor.

## Gezinme (her ekran boyutunda eşit ulaşım)

| | Telefon ≤800 | Tablet 801–1180 | Masaüstü >1180 |
|---|---|---|---|
| Akış, Sohbet | alt menü | sol ray | sol menü |
| Kategoriler, Sıralama | Keşfet üzerinden | sol ray | sol menü |
| Konu aç | alt menü | raydaki kalem | üst çubuk |
| Ara | Keşfet sayfası | üst çubuk | üst çubuk |
| Bildirimler | Profil sayfası (Profil'de vurgu noktası) | zil | zil |
| Mesajlar (DM) | Sohbet › DM | Sohbet › DM | Sohbet › DM |
| Yakut / mağaza | Profil › Yakut bölümü | sol rayda yakut + bakiye | sol menüde Yakut |
| Profil, Yönetim, Çıkış | alt menü Profil → hesap menüsü | hesap menüsü | hesap menüsü |
| Ayarlar | hesap menüsü | sol ray | sol menü |

- Masaüstünde tek sol menü; Ayarlar bölümleri menüde Ayarlar'ın alt satırları; tablette yapışkan bölüm şeridi (2026-11-21).
- Telefonda aşağı kaydırınca ortada 12px köşeli yüzen logo levhası; üst çubukta eylem yok (2026-11-21).
- Telefonda akış filtresi: "Öne çıkan · Yeni · Takip" + tek "Kategori" düğmesi (alttan sayfa). "En iyi" Keşfet › Sıralama'da.
- Üye kartı telefonda alttan sayfa (Kapat + sürükle-kapat).
- Durum renkleri: bekliyor sarı, işlendi yeşil, reddedildi gri, uzaklaştırıldı kırmızı.

## Rütbe ve puan (bitti)

- Her rütbe bir ayrıcalık açar (oda açma, imza, efekt, günlük oy…); panelden rütbe başına ayarlanır. Admin ve moderatör **bütün** ayrıcalıklardan muaf.
- Günlük konu/cevap puanı tavanı var (panelden, varsayılan 40; dolunca içerik yazılır, puan gelmez).
- Kişinin kendi konusuna yazdığı cevap puan getirmez (konu sil → puan kasma döngüsü).
- Hazır olmayan ayrıcalık vaat edilmez, "yakında" gösterilir. Telefonda kartlarda rütbe çipi tam görünür.
- "Davet" puanı (`puan_davet`, `sebep = 'davet'`) hazır ama bağlanmadı; referans aşamasında `puanEkle(..., "davet")` ile bağlanacak.

## Premium ve profil kişiselleştirme

- Gerçek ödeme yok, premium panelden elle verilir. Admin premium şartından muaf, moderatör değil.
- Yön: Discord benzeri **hareketli profil efektleri** (kart üstünde oynayan kaplama) ve **avatar süsleri**, bol seçenek, gruplu sunulur (Görseller · Renk · Efekt · Süs). Sade çizgi çerçeve ve noktalı desen istenmiyor.
- Kart sitenin diliyle çizilir: 16px yarıçap (iç içe küçülür), `--yuzey-*`, yalnızca `--kat-1/2` gölge, avatar yuvarlatılmış kare. Gradyan yalnızca profil kartında ve kişi "Geçiş"i seçerse.
- Profil rengi serbest renk seçiciyle (palete kısıtlanmaz).
- Yapıldı: efektler (Cadılar Bayramı, Melek, Şeytan, Kar, Sakura, Ateş böcekleri), ejderha süsü (`public/img/susler/ejderha.webp`), avatar/banner yükleme, takip sistemi.
- Sırada: isim yazı stilleri (yazı tipi, renk/geçiş, ince ışıltı) ve profil arka planı seçimi (Figma 10); Cyberpunk ve Özgürlük (kuşlar, dizi arması yok) süsleri; profil vitrini ve sekmeler (rozet vitrini, sabitlenmiş konu, etkinlik).
- Kristal temalı efekt yapılmayacak (kullanıcının kendine sakladığı fikir).

## Yakut (para birimi), unvanlar

- Puan harcanmaz, yakut harcanır. Her hareket `yakut_log`'a yalnızca `yakutEkle` ile yazılır.
- Görsel: her boyutta B3 (jeton çerçeveli altıgen) vektör simge; büyük hâli aynı simge + ışıltı. Gerçekçi yakut illüstrasyonu yok.
- `/yakut`: solda mağaza (unvan kartları kişinin kendi adıyla önizlenir), sağda yapışkan cüzdan paneli. Bakiye üst çubukta zilin yanında çip.
- Ödül penceresi: yakut pencereden taşar, iner, ışıldar, sayı sayar; "Animasyonları azalt"ta doğrudan son hâl.
- Unvan: premium kişide "PRE + unvan" çipi (mor, ateşimsi, göz yormayan animasyon). Seçilmediyse en pahalı unvan otomatik gösterilir. Rütbe çipi ayrıca durur.
- Kazanma: rütbe başına aylık harçlık, günlük giriş serisi, premium'a aylık, panelden elle. "Premium lite" henüz kararlaştırılmadı: **sormadan ekleme**.
- Sırada: yardım teklifi (yorumlarda açık konuşma, konu sahibi kabul eder; çözülünce iki taraf da küçük ödül alır; kendi hesabına ve karşılıklı kasma kapalı), süper yorum (yorum öne çıkar, yazanın banner'ı görünür), bahşiş, konu öne çıkarma, süs/efekt satışı, eğlenceli unvanlar ("NixOS Enjoyer" gibi), yorumlarda yazanın efekt/süs/unvanı, profile GitHub projeleri.

## Yorum ekleri ve +18

- Yorumlara fotoğraf, video, GitHub ve YouTube (bağlantı kendiliğinden kart). Dış bağlantılar önce onay penceresinden geçer (`/cikis`).
- +18: yükleyen işaretler, herkes şikâyet edebilir, moderatör işaretler/kaldırır. Otomatik algılama yok. Ayarlar › Görünüm: Gizle / Bulanık (varsayılan) / Göster; misafire her zaman gizli. Avatar ve banner +18 olamaz.

## Özel odalar (bitti)

- Grup sohbeti; giriş yalnızca davetle ya da (süresi dolabilen) bağlantıyla. Herkese açık ya da şifreli oda yok.
- Oluşturma rütbe eşiğinden sonra (varsayılan Müdavim / 100 puan, panelden); yetkililer muaf, kişi başı oda sınırı herkese uygulanır.

## Referanslı odalar (planlı)

- Oda ayarı: "katılmak için N referans" (1–3). Sıradan üyeler referans verir, N'e ulaşınca kişi katılır.
- Referans verilen kişi ban alırsa ban ekranında kefilleri listelenir; yetkili her biri için ayrı karar verir (otomatik ceza yok).

## Çok oyunculu oyunlar (planlı)

Gerçek zamanlı iletişim gerekir; WebSocket paketi için önce sor. Panelde "Oyunlar · yakında" yeri hazır.

## Marka

Logo: altıgen yakutu halkalı kuyruğuyla saran rakun (`docs/tasarim-kaynak/logo/`). Yazı logosu küçük harf "rubyyard", Space Grotesk Bold. Soyut geometrik işaret önerme, maskottan yürü. Rakunun animasyonu istenecek.

## Durum

Yapılacaklar, bilinen eksikler ve doğrulanmamış işler kökteki `CHECKLIST.md`'de. Burada yalnızca kararlar durur.
