# Zamanlanmış görev

Kurulum: Claude'a "Başvuru turunu 3 günde bir zamanla" de. Claude aşağıdaki ayarlarla görevi oluşturur.

- **Ad:** is-basvuru-turu
- **Sıklık:** 3 günde bir, saat 10:00 (cron: `0 10 */3 * *`)
- **Çalışma klasörü:** bu klasör (`is-basvuru`)
- **Görev metni:**

```
is-basvuru skill'ini kullanarak bir başvuru turu çalıştır.
SKILL.md'deki adımları sırayla uygula: profil/profil.md, siteler.md ve veri/basvurular.csv'yi oku;
profildeki tarayıcıyı (list_connected_browsers + select_browser) seç; son turdan beri yayınlanan ilanları tara;
profildeki kurallara uyan her ilana onay beklemeden tek tek başvur; her ilanı veri/basvurular.csv'ye yaz;
yapamadıklarını veri/kullanici-yapmali.md'ye ekle; veri/tur-raporlari/ altına bugünün raporunu yaz
ve kısa özetle bitir. Tarayıcı bağlı değilse hiçbir şey yapmadan bunu raporla.
```
