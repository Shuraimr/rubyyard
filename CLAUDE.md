# rubyyard — Claude için proje rehberi

Türkçe forum sitesi: konular, oy, rütbe/rozet, yakut (para birimi), genel sohbet, özel odalar, DM, bildirim, şikâyet, yönetim paneli.

Nereye bakılır (yalnızca iş gerektirince oku, her seferinde değil):
- `docs/AKTARIM.md`: route, tablo ve yetki listesi (değişince güncelle)
- `docs/kararlar.md`: kullanıcının ürün ve tasarım kararları (güncel olanlar)
- `docs/figma-haritasi.md`: Figma sayfa ve düğüm numaraları
- `docs/test-temizligi.md`: test sonrası seed durumunu geri getirme
- `CHECKLIST.md`: yapılacaklar, bilinen eksikler, doğrulanmamış işler

## Yön (kural değil, pusula)

- **Sade ama karakterli.** Sitenin kendi token'ları ve Material 3 disiplini. Kişiselleştirme (profil, süs, efekt, unvan) Discord kadar oyuncu ve seçenek bol olabilir. Gerisi ölçülü kalır.
- **Seçilen yönden türet.** Kullanıcı bir üslup seçtiyse sonraki işi ondan geliştir, yeni üslup icat etme. Beğenilmeyen parçayı kaldırma, geliştir.
- **Kalite gerektiren görseli gerçekten kaliteli yap.** Süs ve maskot ayrıntılı illüstrasyon olur, kodla birkaç eğriden çizilmez. Simgeler (yakut B3 gibi) seçilen düz vektör dilde kalır.
- **Arayüz kendini tekrarlamaz, hiçbir şey üst üste binmez, her ekran boyutunda eşit ulaşım vardır** (gezinme tablosu `docs/kararlar.md`'de).
- **Tutarlılık uğruna saçma karar alma.** Eski bir karar yeni durumda saçma kalıyorsa körü körüne uygulama; kullanıcıya söyle (kullanıcı ilkesi, 2026-12-11).

## Teknoloji ve çalıştırma

- Node.js 22, TypeScript'i doğrudan çalıştırır (type stripping): `enum`, `namespace`, parametre özellikleri yok; importlar `.ts` uzantılı.
- Express 5 · EJS · mysql2 (ORM yok, saf SQL) · MySQL 8.4 (Docker, `rubyyard-db`) · Adminer :8080. Düz CSS (`public/css`), tek bağımlılıksız betik (`public/js/rubyyard.js`), derleme adımı yok.
- Geliştirme kabuğu `flake.nix`. Eksik araç flake'e eklenir, başka yoldan kurulmaz. `./araclar/konsol.sh` zellij'de sunucu + mycli + günlük açar.
- `npm run dev` → :3000. Kullanıcının sunucusu genelde açıktır, **kapatma**. Test için kendi kopyanı aç: `PORT=30xx node --env-file=.env src/server.ts`, iş bitince kapat; yalnızca kendi süreçlerini öldür.
- Tip kontrolü: `npx tsc --noEmit --allowImportingTsExtensions --module nodenext --target esnext --skipLibCheck --strict false src/*.ts src/rotalar/*.ts`
- SQL: `docker exec -i rubyyard-db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" rubyyard' < dosya.sql`

## Yapı (kısa)

`src/server.ts` ara katman sırası: static, urlencoded, oturum, csrfKoru, ortakVeriler, router'lar, 404, hata. Önemli tek noktalar:
`yardimci.ts` (puanEkle, bildirimGonder, durumSayfasi, girisGerekli…) · `rutbe.ts` (ayrıcalık denetimi) · `ayarlar.ts` (site_settings önbelleği) · `yakut.ts` (yakutEkle) · `ekler.ts` (yorum ekleri) · `yukleme.ts` (multer + sharp) · `islemler.ts` / `sikayet.ts` / `denetim.ts` (moderasyon) · `rotalar/` (sayfalar) · `views/partials/` (ortak parçalar) · `sql/01..NN` (sırayla uygulanan şema). Ayrıntı AKTARIM.md'de.

## Korkuluklar (bunlar gerçekten kural)

- Kullanıcıdan gelen her değer SQL'e `?` yer tutucusuyla girer.
- Şablonlarda satır içi `<script>`, `onclick`/`onsubmit` yok (CSP). Davranış `rubyyard.js`'te, onay sorusu `data-onay`.
- Her POST formunda `_csrf`; kullanıcı içeriği `<%= %>` ile basılır; sunucu tarafı doğrulama her zaman yapılır.
- Puan yalnızca `puanEkle(..., sebep)`, yakut yalnızca `yakutEkle` ile değişir. Puan kuralları `site_settings`'ten okunur. Rütbe saklanmaz, puandan hesaplanır. Silme = soft delete (`deleted_at`).
- Yeni tablo/sütun → yeni `sql/NN_ad.sql` (canlı DB'ye uygula, AKTARIM.md'ye yaz); eski SQL dosyaları değişmez.
- Yeni npm paketi → önce kullanıcıya sor; lisans AGPL-3.0 ile uyumlu olmalı.
- `.env` asla commit'lenmez. Marka (ad, rakun, logo) AGPL dışında, `docs/marka/LICENSE.md`.

## Arayüz teknik standartları

- Renk ve süre yalnızca CSS değişkenleriyle (`--zemin`, `--yuzey-1..3`, `--vurgu`, `--ton`, `--sure-*`, `--egri-*`). Koyu/açık/sistem tema ve `[data-az-animasyon]` her yeni stilde çalışır.
- Ekranın altına sabitlenen çubuk `data-alt-cubuk` taşır (toast onun üstünde durur). `<select>` serbest (rubyyard.js seçiciye çevirir, JS'siz de çalışır).
- Telefon ≤800 / tablet 801–1180 / masaüstü >1180. Telefonda dokunma hedefi ≥44px, yatay taşma yok, üst çubukta yalnızca logo.
- Kod yorumları önce İngilizce sonra Türkçe ve "neden"i anlatır (proje sahibi kodu okuyarak öğreniyor). Arayüz metinleri Türkçe.

## Çalışma şekli

- **Yeni ya da belirsiz ekran:** önce Figma (bilgi mimarisi → tasarım), onay, sonra kod. `rubyyard-tasarim` skill'i bu süreci anlatır.
- **Somut düzeltme listesi:** onay sormadan doğrudan kodla.
- **Büyük kodlama:** Antigravity (`agy`) ile, Claude alt ajanıyla değil (ayrıntı hafızada). Tasarım, brif ve son doğrulama sende.
- **Eleştirmen** (`elestirmen` alt ajanı): yalnızca büyük bir aşama bitince, bir kez. 8.0 altıysa revizyon listesini kullanıcıya sun. Tekrar eleştiri için kullanıcıya sor.

## Doğrulama (işin büyüklüğüne göre)

- **Her iş:** tip kontrolü + kendi test sunucunda ilgili sayfalar 200 dönüyor (curl + çerez kavanozu; girişte önce `/giris`'ten `_csrf` al).
- **Arayüz işi:** ayrıca yerleşik tarayıcıda 375 / 1075 / 1440 genişlikte bak: taşma, tekrar, çakışma, konsol hatası yok.
- **Veri değiştiren test:** `docs/test-temizligi.md`'deki adımlarla seed durumunu geri getir.
- Alt ajanın "sorun yok" raporuna güvenme, kendin bak.

Test kullanıcıları: `shurai` (admin), `ayse` (moderatör), `ahmet` (üye), şifreler `test1234`. `test` kullanıcının kendi hesabıdır: ona dokunma. Örnek içerik: `npm run ornek` (silmek için `-- --sil`).

## Sürüm

İstendiğinde: `main`'e Türkçe commit, `git push`; gerekirse `package.json` sürümü + README.md (İngilizce) ve README.tr.md (Türkçe) sürüm satırı + `git tag -a vX.Y.Z` + `gh release create` (Türkçe not, DB güncelleme komutu dahil). Son sürüm: v0.7.0.

## Şu anki durum

Yapılacaklar `CHECKLIST.md`'de (git'te). Bir şey ertelenince oraya ekle; kodlanınca değil, doğrulanınca tikle; sürümde tikli satırları sil. Proje işine başlarken ona bir göz at.
