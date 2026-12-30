# Kurulum — İş Başvuru Otomasyonu

Claude masaüstü uygulamasıyla (Code sekmesi) çalışır. Tarayıcıdaki açık hesaplarınla senin adına iş ilanlarına başvurur.

## 1. Tarayıcı

1. Hesaplarının açık olduğu Chromium tabanlı tarayıcıyı kullan (Chrome, Opera / Opera GX, Edge, Brave).
2. **Opera / Opera GX ise:** önce Opera eklenti mağazasından **"Install Chrome Extensions"** eklentisini kur
   (Chrome Web Store'dan eklenti kurabilmek için).
3. Chrome Web Store'dan **Claude** (Claude in Chrome) uzantısını kur, aynı Claude hesabıyla giriş yap.
4. Tarayıcıda Gmail hesabının açık olduğundan emin ol. Sitelere "Google ile devam et" ile girilir;
   Claude şifre ve doğrulama kodu giremez.

## 2. Klasör

1. Repoyu indir (**Code > Download ZIP** veya `git clone`) ve klasörü kalıcı bir yere koy (ör. `D:\Projects\is-basvuru`). İndirilenler/Masaüstü olmasın.
2. Claude uygulamasında bu klasörü proje olarak aç.
3. İsteğe bağlı: klasörü `%USERPROFILE%\.claude\skills\is-basvuru` altına kopyalarsan her oturumda skill olarak tanınır.

## 3. Profil (ilk çalıştırma)

Claude'a yaz: **"İş başvuru kurulumunu yap"** ve CV PDF'ini ekle.
Claude CV'ni okur, `profil/profil.sablon.md`'den `profil/profil.md`'yi oluşturur, eksikleri sana sorar
(maaş alt sınırı, şehir/remote, yurt dışı, kesinlikle istemediğin işler, referanslar…).
Sonra `profil/on-yazi.md`'yi kendi deneyimine göre yazar ve `siteler.md`'yi alanına göre düzenler.

## 4. İlk tur (başındayken)

**"Başvuru turunu çalıştır"** yaz. Tarayıcı açık olsun. İlk turda hesaplar açılacak; Claude'un yapamadığı
şeyler (şifreli kayıt, kod, CAPTCHA) `veri/kullanici-yapmali.md`'ye düşer.

## 5. Zamanlama (2-3 günde bir)

İlk tur sorunsuzsa Claude'a yaz: **"Başvuru turunu 3 günde bir zamanla"**.
Claude, `zamanlanmis-gorev.md`'deki metinle zamanlanmış bir görev oluşturur.
O saatte **bilgisayar açık, Claude uygulaması ve tarayıcı çalışıyor** olmalı.

## Ne yapamaz

- Şifre, SMS/e-posta kodu, e-Devlet girişi, CAPTCHA → sen yaparsın.
- Uydurma deneyim yazmaz; sadece profildekini en iyi haliyle anlatır.
- Bilgisayar kapalıyken çalışmaz.
