# Velthyra ShadowGame

Oyun kaydı ve video düzenleme, tek programda. Oyun oynarken son dakikaları arka planda tutar, güzel bir an olunca **Alt+F10** ile kaydedersin. İçinde kesme, müzik ve yazı ekleme yapabildiğin dahili bir video düzenleyici de var. NVIDIA ShadowPlay mantığında çalışır, reklamsız ve tamamen ücretsiz.

![Ana menü](ekran-goruntuleri/ana-menu.png)

## İndirme

Bu depodaki `Velthyra ShadowGame Setup.exe` dosyasını indir ve aç. Altı kısa adımda kuruluyor, yeri ve kayıt ayarını sen seçiyorsun.

Windows 10 ve 11 (64 bit). Kurmak istemezsen `Velthyra ShadowGame.exe` tek başına da çalışıyor. Program sistem tepsisine yerleşir, menüyü Alt+X ile açarsın.

## Neler yapabiliyor

- Son 1 ile 20 dakika arasını bellekte tutuyor, istediğin an Alt+F10 ile kaydediyorsun
- Kaydı ekran kartının kendi çipi yapıyor (NVIDIA NVENC ya da Intel Quick Sync), oyunu zorlamıyor. İstersen işlemci moduna da alabilirsin
- Sadece oyun açıkken kaydetsin diyebilirsin, masaüstünde boşuna çalışmaz
- 30, 45 veya 60 fps, tam çözünürlük ya da 720p, kalite ayarı, mikrofon ve fare imleci hepsi senin elinde
- Alt+F9 ile normal uzun kayıt, Alt+F1 ile ekran resmi, Alt+R ile köşede işlemci, ekran kartı ve RAM göstergesi
- Alt+N ile oyun içi not defteri, oyundan çıkmadan plaka isim görev ne varsa yazıyorsun
- Dahili düzenleyicide kesme, bölme, ağır çekim, hızlandırma, kararma, yazı ve müzik ekleme var
- Bitince videoyu Discord boyutuna sığacak şekilde çıkarıp direkt panoya kopyalıyor, Ctrl+V ile atıyorsun
- Klasör dolmasın diye sınır koyabilir, dolunca en eskileri otomatik sildirebilirsin
- Modlar sayfasında programı kendi bilgisayarına göre ayarlıyorsun. Hafif, Dengeli ve Kaliteli hazır ayarları var, istersen 25 modu tek tek açıp kapatıyor ya da çubukla değiştiriyorsun. Her modun yanındaki info düğmesi ne işe yaradığını ve kapatırsan ne olacağını anlatıyor
- Oyuna özel ayar yapabiliyorsun. FiveM için ayrı, başka bir oyun için ayrı ayar, oyun açılınca kendi ayarı devreye giriyor
- Ayarlarını kısa bir koda çevirip arkadaşına atabiliyorsun, o da yapıştırıp aynı ayarları kullanıyor
- Mikrofonun ayrı kaydediliyor. Düzenleyicide kendi sesini sonradan kısabilir ya da tamamen silebilirsin
- Bilgisayar zorlanırsa kayıt kendini hafifletiyor, bellekteki son dakikalar silinmiyor
- Ekranın köşesinde ShadowPlay'deki gibi küçük bir kayıt simgesi duruyor, videolara girmiyor. Yerini seçebilir ya da kapatabilirsin
- Videolar'ın yanında macOS tarzı bir terminal var. Kaydı, klipleri ve ayarları komutla yönetiyor, `netstat`, `ping`, `ps` gibi komutlarla bilgisayarına bakıyorsun. Silmek gibi işlerde önce onay soruyor, dışarıya hiçbir komut göndermiyor
- Ortada açılan NVIDIA tarzı arayüz, 4 koyu tema ve akıcı animasyonlar

## Kısayollar

| Tuş | Ne yapar |
|-----|----------|
| Alt + F10 | Son dakikaları kaydet |
| Alt + F9 | Elle kayıt başlat ve durdur |
| Alt + F1 | Ekran resmi al |
| Alt + R | İstatistik göstergesi |
| Alt + N | Oyun içi not defteri |
| Alt + X | Menüyü aç ve kapat |

## Ekran görüntüleri

Modlar
![Modlar](ekran-goruntuleri/modlar.png)

Terminal
![Terminal](ekran-goruntuleri/terminal.png)

Video düzenleyici
![Düzenleyici](ekran-goruntuleri/duzenleyici.png)

Yazı ekleme
![Yazı](ekran-goruntuleri/yazi.png)

Müzik ekleme
![Müzik](ekran-goruntuleri/muzik.png)

Videolar sekmesi
![Videolar](ekran-goruntuleri/videolar.png)

Temalar
![Temalar](ekran-goruntuleri/temalar.png)

## Güvenlik ve gizlilik

İlk açtığında mavi bir Windows uyarısı çıkabilir ("Windows bilgisayarınızı korudu"). Sebebi programın pahalı ticari sertifikayla imzalı olmaması, virüs değil. **Ek bilgi** yazısına tıklayıp **Yine de çalıştır** diyerek geçiyorsun. Program yine de kendi sertifikasıyla imzalı, yani indirdikten sonra içine bir şey eklenmediğini doğrulayabilirsin. İstersen yanındaki `Velthyra-acik-sertifika.cer` dosyasını yükleyerek imzayı kendi bilgisayarında geçerli kılabilirsin.

Program bütün ekranı kaydediyor ama menü, not defteri ve köşedeki gösterge kayıtlara girmiyor. Sen Alt+F10'a basmadan hiçbir şey diske yazılmıyor, her şey sadece bellekte duruyor. Arka planda gizli bir iş çevirmiyor, tepsideki simgesi hep ortada.
