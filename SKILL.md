---
name: is-basvuru
description: Kullanıcı adına iş ilanı sitelerini (Türkiye + yurt dışı/remote) tarayıp profiline uyan her ilana Claude in Chrome ile tek tek başvuran otomasyon. "İş başvurusu turu", "ilanlara başvur", "yeni ilan var mı", "iş ara", "başvuru turunu çalıştır" denildiğinde veya zamanlanmış görev tetiklediğinde kullan. İlk kurulum (profil görüşmesi) için de kullanılır.
---

# İş Başvuru Otomasyonu

Bu klasördeki dosyalar:

| Dosya | Ne işe yarar |
|---|---|
| `profil/profil.md` | Adayın bilgileri, hedefleri, kesin hayırları, form cevapları. **Kararlar buna göre verilir.** |
| `profil/on-yazi.md` | Ön yazı malzemesi: açılış kancaları ve şart → kanıt eşleşmeleri |
| `profil/profil.sablon.md` | Yeni kullanıcı için boş şablon |
| `siteler.md` | Taranacak siteler, hesap durumları, arama terimleri |
| `veri/basvurular.csv` | Yapılan/atlanan her ilanın kaydı (tekrar başvurmayı engeller). Yoksa `basvurular.ornek.csv`'den kopyala |
| `veri/kullanici-yapmali.md` | Otomasyonun yapamadığı işler (şifre, kod, CAPTCHA) |
| `veri/tur-raporlari/` | Her turun kısa raporu |

## 0. Profil yoksa: kurulum görüşmesi

`profil/profil.md` yoksa veya boşsa başvuru yapma. Önce kullanıcıdan CV'sini (PDF) ve varsa portfolyo linkini iste,
CV'yi okuyup `profil.sablon.md`'yi `profil.md` olarak doldur, boş kalan her başlık için kullanıcıya sor (tarayıcı,
maaş alt sınırı, şehir/remote, yurt dışı, kesin hayırlar, seviye, form cevapları, referanslar). Sonra CV'den
`profil/on-yazi.md`'yi (açılış kancaları + şart → kanıt tablosu) yaz ve `siteler.md`'yi kullanıcının alanına göre uyarla.

## 1. Tur başlangıcı

1. `profil/profil.md`, `siteler.md` ve `veri/basvurular.csv` dosyalarını oku.
2. Tarayıcı: profildeki `Tarayıcı` bölümü (hesapların açık olduğu tarayıcı). Claude in Chrome
   uzantısı Chromium tabanlı bu tarayıcıya kurulu olmalı. Araçları tek ToolSearch ile yükle (list_connected_browsers,
   select_browser, tabs_context_mcp, tabs_create_mcp, navigate, computer, read_page, find, form_input,
   get_page_text, file_upload). `list_connected_browsers` ile profildeki tarayıcıyı bul ve `select_browser` ile seç.
   Bağlı tarayıcı yoksa turu durdur, raporla ("Tarayıcı açık mı, uzantı bağlı mı?").
3. Kendi sekmeni aç; kullanıcının açık sekmelerine dokunma.

## 2. Hesaplar

**Önce popülerlik kontrolü:** hesap açmadan önce sitede kendi alanındaki arama teriminin ilan sayısına bak. İlan azsa
(yaklaşık 50'nin altı) veya sonuçlar alakasızsa hesap açma; `siteler.md`'de ATLA olarak işaretle.

`siteler.md`'de `Hesap` = `yok` olan aktif siteler için hesap açılır (önce Türkiye, sonra yurt dışı).

- Sitede oturum açık değilse ve `Hesap` = `yok` ise: **"Google ile devam et"** varsa onunla hesap aç/giriş yap
  (kullanıcı kurulumda bu izni verdiyse). Google hesap seçicide profildeki e-postayı seç.
- Şifre, SMS/e-posta doğrulama kodu, CAPTCHA, e-Devlet istenirse: **girmeye veya geçmeye çalışma.**
  `veri/kullanici-yapmali.md`'ye site + ne gerektiği yazılır, site bu tur atlanır.
- Yeni açılan hesaplarda profil alanlarını `profil.md`'den doldur, CV'yi yükle.
- `siteler.md`'deki `Hesap` sütununu güncelle.

## 3. İlan toplama

Her aktif site için `siteler.md`'deki arama terimleriyle ara. Filtreler:
- Konum ve çalışma şekli: `profil.md`'deki "Lokasyon kuralları".
- Tarih: son tur tarihinden beri (ilk turda son 14 gün).

Her ilan için: site, şirket, pozisyon, konum, çalışma şekli, maaş (varsa), URL, ilan metni.
`basvurular.csv`'de aynı URL **veya** aynı şirket + aynı pozisyon varsa atla.

## 4. Karar

`profil.md`'deki kurallarla her ilanı değerlendir:

1. **Kesin HAYIR** listesine giriyor mu? → `atlandi` + sebep.
2. Lokasyon kuralına uyuyor mu? → değilse `atlandi`.
3. Hedef pozisyonlardan birine giriyor mu (başlık değil **içerik** önemli)? → değilse `atlandi`.
4. Uygunluk puanı 1-10 ver (beceri örtüşmesi + hedef önceliği). **Puan ≥ 5 ise başvur**, kesin hayırlarda asla.

Belirsiz bir durum `profil.md`'de yoksa en makul kararı ver ve tur raporunda "karar verdiğim belirsiz durumlar"
başlığı altına yaz ki kullanıcı düzeltebilsin.

## 5. Başvuru

**CV güncelleme:** CV değiştiğinde, hesap olan tüm sitelerde yeni dosyanın yüklü olduğunu bir kez doğrula ve tarihi
`siteler.md` başına yaz. Formu göndermeden önce cevapları (ücret, şehir) ekrandan oku.
**Eski işveren ilanı:** otomatik başvurma, her seferinde kullanıcıya sor.

Her ilana tek tek, gerçek kullanıcı hızında başvur:

1. İlan dilinde CV seç (`profil.md`'deki tablo) ve `file_upload` ile yükle. Kullanıcı ilana göre uyarlanmış CV isterse
   **sadece sıra ve vurgu değişir:** olmayan beceri ekleme, yıl şişirme, tarih/unvan/şirket değiştirme, madde silme.
2. **Ön yazı** (alan varsa, ilana özel): 120-200 kelime, ilanın 2-3 şartını `profil/on-yazi.md`'deki
   kanıtlarla eşleştir. **Uydurma deneyim/sertifika yok.**
   - Sade ve somut yaz: gerçek bir iş ve sonucu, kısa cümleler, şirketin adı ve ilandaki gerçek bir iş, sade kapanış.
   - Kalıp ifadelerden ("tutkulu", "dinamik ekibinize", "değer katmak") ve ilan cümlelerini tekrar etmekten kaçın.
   - İlan veya form yapay zekâ kullanımını yasaklıyorsa ya da soruyorsa o cevabı yazma, kullanıcıya bırak.
3. Form sorularını profil.md'deki "Form cevapları" tablosundan cevapla. Tabloda olmayan bir soru:
   - CV'den cevaplanabiliyorsa cevapla.
   - Kişisel/hassas ve bilinmiyorsa (ör. TC kimlik no, adres detayı, IBAN): **doldurma**, ilanı
     `beklemede` yap, `kullanici-yapmali.md`'ye yaz.
4. Gönder. Onay ekranını/mesajını gördüğünü doğrula.
5. `basvurular.csv`'ye satır ekle.

Bir sitede art arda çok hızlı arama veya gönderim yapma. Robot doğrulaması çıkarsa geçmeye çalışma, o siteyi bırak ve
`kullanici-yapmali.md`'ye yaz.

## 6. Kayıt formatı

`veri/basvurular.csv` (UTF-8, virgül ayraçlı, alanlar çift tırnaklı):

`tarih,site,sirket,pozisyon,konum,calisma_sekli,maas,puan,durum,sebep_not,url`

`durum`: `basvuruldu` · `atlandi` · `beklemede` · `hata` · (ileride e-postadan: `geri_donus`, `mulakat`, `red`, `teklif`)

## 7. Tur raporu

`veri/tur-raporlari/YYYY-MM-DD.md` yaz ve kullanıcıya kısaca söyle:
- Kaç ilan tarandı / başvuruldu / atlandı (sebeplere göre)
- Başvurulan ilanlar listesi (şirket — pozisyon — site — puan)
- Açılan yeni hesaplar
- Kullanıcının yapması gerekenler (`kullanici-yapmali.md`'den)
- Karar verdiğim belirsiz durumlar

## 8. Öğrenme

Kullanıcı bir karara itiraz ederse ("buna neden başvurdun", "bu tarz işleri de at") kuralı
`profil.md` > "Öğrenilen tercihler" bölümüne tarihle ekle. Sonraki turlar buna uyar.
