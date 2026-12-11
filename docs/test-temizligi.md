# Test sonrası seed durumunu geri getirme


Örnek içerik (`araclar/ornek-icerik.ts`): `npm run ornek` 6 konu, 19 yorum, 9 fotoğraf eki, YouTube ve GitHub kartları, +18 deneme ekleri ("+18 TEST" yazılı düz görseller) ve 1 sohbet mesajı ekler; `npm run ornek -- --sil` yalnızca bunları (başlıkla) siler. Puan satırı yazmaz.

`shurai` (admin), `ayse` (moderatör), `ahmet` (üye), şifreleri `test1234`. Kimse uzaklaştırılmış olmamalı.

**Günlük ziyaret puanı** (`puan_gunluk`, sql/13) her kullanıcının günde İLK isteğinde puan değiştirir (ve `son_gunluk_puan`/`seri_gun` yazar): test sunucusuna giriş yapmak bile puanı +1 yapar. Seed puanı sabit sayı DEĞİL, **`points_log` toplamıdır**. `test` kullanıcısı (kullanıcının kendi hesabı) seed kullanıcılarına oy verebilir: o oyların puan satırları da seed kullanıcılarına yazılır ve **kullanıcıya aittir**. Bu yüzden temizlik tarihe göre değil, **testten önce not edilen son satır numarasına** göre yapılır:

```sql
-- testten ÖNCE: başlangıç noktalarını not et
SELECT (SELECT MAX(id) FROM points_log) AS log, (SELECT MAX(id) FROM notifications) AS bildirim,
       (SELECT MAX(id) FROM audit_log) AS kayit, (SELECT MAX(id) FROM posts) AS mesaj, (SELECT MAX(id) FROM topics) AS konu;
-- testten SONRA: yalnızca o numaradan sonra seed kullanıcılarına yazılan puan satırlarını sil (<LOG> = not edilen sayı)
DELETE FROM points_log WHERE id > <LOG> AND user_id IN (SELECT id FROM (SELECT id FROM users WHERE username IN ('shurai','ayse','ahmet')) u);
-- puanı log toplamından yeniden hesapla, günlük giriş durumunu sıfırla
UPDATE users SET points = (SELECT COALESCE(SUM(miktar),0) FROM points_log WHERE user_id = users.id),
       son_gunluk_puan = NULL, seri_gun = 0, kutlama_rutbe_id = NULL
 WHERE username IN ('shurai','ayse','ahmet');
-- yakut (sql/22): seed kullanıcılarının yakut satırlarını sil, bakiyeyi/unvanı sıfırla (testten ÖNCE yakut_log'un MAX(id)'sini de not et;
-- test kullanıcısının yakutuna dokunma). Günlük girişte shurai/ayse/ahmet otomatik yakut alır (seri + aylık harçlık + admin premium).
DELETE FROM yakut_log WHERE user_id IN (SELECT id FROM (SELECT id FROM users WHERE username IN ('shurai','ayse','ahmet')) u);
DELETE FROM kullanici_unvanlari WHERE user_id IN (SELECT id FROM (SELECT id FROM users WHERE username IN ('shurai','ayse','ahmet')) u);
UPDATE users SET yakut = 0, son_harclik = NULL, unvan_id = NULL WHERE username IN ('shurai','ayse','ahmet');
-- kontrol: her kullanıcıda points = log toplamı olmalı (sonuç boş dönmeli)
SELECT id, username, points FROM users WHERE points <> (SELECT COALESCE(SUM(miktar),0) FROM points_log WHERE user_id = users.id);
```

Silmeden önce `SELECT` ile bak: test sırasında kullanıcı :3000'de seed kullanıcılarına oy verdiyse o satırlar da bu aralığa düşer (`test` kullanıcısının `post_votes` satırlarıyla eşleşenleri bırak). Testte oluşturduğun konu/mesaj/oy/rozet satırlarını da ayrıca sil. Rütbe tablosunu (`ranks`) test için değiştirdiysen varsayılana döndür (docs/AKTARIM.md "Rütbe sistemi").
