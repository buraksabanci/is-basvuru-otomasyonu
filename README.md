# İş Başvuru Otomasyonu

Claude masaüstü uygulaması ve Claude in Chrome uzantısıyla çalışan iş başvuru asistanı. İş ilanı sitelerini tarar,
ilanları senin yazdığın kurallara göre eler, uygun olanlara CV ve ilana özel ön yazıyla başvurur ve hepsini kaydeder.

## Ne yapar

- Türkiye ve yurt dışı/remote iş sitelerini, ilan sitelerinin yönlendirdiği şirket formlarını (Greenhouse, Lever, Ashby…) tarar
- Her ilanı profiline göre 1-10 puanlar; "kesin hayır" dediğin işlere başvurmaz
- Form sorularını profilindeki cevaplarla doldurur, bilmediğini uydurmaz, sana bırakır
- Aynı ilana iki kez başvurmamak için her şeyi `veri/basvurular.csv` dosyasına yazar
- İstersen birkaç günde bir kendiliğinden çalışır

## Hızlı başlangıç

1. Repoyu indir, klasörü Claude masaüstü uygulamasında (Code sekmesi) aç
2. Tarayıcına Claude in Chrome uzantısını kur
3. **"İş başvuru kurulumunu yap"** yaz ve CV'ni (PDF) ekle
4. Kurulum bitince **"Başvuru turunu çalıştır"** yaz

Ayrıntılar: [KURULUM.md](KURULUM.md)

## Dosyalar

| Dosya | Görevi |
|---|---|
| `SKILL.md` | Claude'un izlediği adımlar ve kurallar |
| `siteler.md` | Taranacak siteler ve arama terimleri |
| `profil/profil.sablon.md` | Boş profil şablonu |
| `zamanlanmis-gorev.md` | Düzenli çalıştırma ayarı |

## Bilmen gerekenler

- **Senin adına başvuru gönderir.** İlk turda başında dur ve kuralları kendine göre ayarla.
- Şifre, doğrulama kodu, e-Devlet girişi ve robot doğrulaması sana kalır.
- Bazı siteler otomatik kullanımı kısıtlar. Kullandığın sitenin koşullarını kontrol et; sorumluluk sende.
- Profilin, CV'n ve başvuru kayıtların `.gitignore` ile repo dışında tutulur. Kendi kopyanı yayınlarken bunu kaldırma.
