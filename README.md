# Pyrowh Control Center

Deneyap Kart için masaüstü kontrol merkezi: canlı sensör verileri ve grafikler,
kamera görüntüsü, yapay zekâ ile analiz, not defteri ve rol tabanlı kullanıcı yönetimi.

### [⬇ En son sürümü indir](https://github.com/Itoshi-Bey/Pyrowh-Control-Center-releases/releases/latest)

Açılan sayfada **Assets** başlığının altındaki `PyrowhControlCenter_..._x64-setup.exe`
dosyasını indir. Başka bir dosya indirmene gerek yok.

---

## Gereksinimler

| | |
|---|---|
| İşletim sistemi | Windows 10 veya Windows 11 (64 bit) |
| İnternet | Giriş yapmak ve güncellemeler için gerekli |
| Hesap | Kullanıcı adı ve şifre (yöneticinden alınır) |
| Kart (isteğe bağlı) | Deneyap Kart ve veri aktarabilen bir USB kablosu |

Ek bir program kurmana gerek yok. Gerekirse kurulum, Windows bileşenlerini kendisi indirir.

## Kurulum

1. İndirdiğin `PyrowhControlCenter_..._x64-setup.exe` dosyasına çift tıkla.
2. Windows **"Windows bilgisayarınızı korudu"** uyarısı gösterirse
   **Ek bilgi**'ye, sonra **Yine de çalıştır**'a bas.
   (Program dijital olarak imzalanmadığı için bu uyarı normaldir.)
3. Kurulum sihirbazında **İleri**'ye basarak ilerle. Yönetici izni gerekmez.
4. Son ekranda **Pyrowh Control Center'ı çalıştır** işaretliyken **Bitir**'e bas.

Program bundan sonra **Başlat menüsünden** ve **masaüstündeki kısayoldan** açılır.

Kurulum klasörü: `%LOCALAPPDATA%\Pyrowh Control Center` (Win+R'ye yapıştırıp Enter).
İçinde program, bu rehber (`README.md`), kullanım rehberi (`KURULUM.md`),
lisans ve **`Çalıştır.bat`** bulunur.

## İlk giriş

1. Yöneticinden aldığın **kullanıcı adı** ve **şifre** ile giriş yap.
2. Girişten sonra kendi şifreni belirle: **Esc** tuşuna bas → **Şifremi değiştir**.
3. Dili sağ üstteki **TR / EN** düğmesinden değiştirebilirsin.

Programın tüm özellikleri, kurulum klasöründeki **KURULUM.md** dosyasında anlatılıyor.
Program içinden de açılabilir: **Ayarlar → Yardım → Kurulum rehberini aç**.

## Kartı bağlama

1. Deneyap Kart'ı USB kablosuyla bilgisayara tak.
2. **Canlı Kontrol** sayfasında **Seri**'yi seç, kartın portunu (COM…) seç, **Bağlan**'a bas.
3. Sensör değerleri akmaya başlar. Wi-Fi ve kamera ayarları **Kart Ayarları** sayfasındadır.

## Güncellemeler

Kendin bir şey yapmana gerek yok. Program yeni bir sürüm çıktığında bunu kendisi bulur,
açılışta indirip kurar ve yeniden açılır. İstersen **Ayarlar → Güncellemeler**'den
elle denetleyebilir ya da otomatik kurulumu kapatabilirsin.

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| Program açılmıyor ya da hata veriyor | Kurulum klasöründeki **Çalıştır.bat**'a çift tıkla: eksik bileşenleri bulup kurar, bağlantıyı dener ve programı açar. |
| "Windows bilgisayarınızı korudu" | **Ek bilgi → Yine de çalıştır**. |
| Antivirüs dosyayı engelledi | Dosyayı sadece bu sayfadan indirdiysen güvenlidir; antivirüste izin ver. |
| "Sunucuya bağlanılamadı" | İnternet bağlantını kontrol et. Sürerse antivirüsün web/HTTPS taramasını kapatıp dene. |
| "Kullanıcı adı veya şifre hatalı" | Şifrede büyük/küçük harf fark eder. Çok denediysen birkaç dakika bekle. |
| Kartın portu listede yok | Başka bir USB kablosu dene (bazıları sadece şarj eder), kartı başka bir USB girişine tak, **Yenile**'ye bas. |
| Kart Wi-Fi'a bağlanmıyor | Ağ **2.4 GHz** olmalı; telefon hotspot'unda 2.4 GHz'i seç. |

## Kaldırma

**Ayarlar → Uygulamalar → Yüklü uygulamalar** listesinde **Pyrowh Control Center**'ı bul
ve **Kaldır**'a bas.

## Lisans

Tüm hakları saklıdır. Program yalnızca kişisel ve eğitim amaçlı kullanım için
dağıtılır; kopyalanması, değiştirilmesi ve dağıtılması yasaktır.
Ayrıntılar için [LICENSE](LICENSE).
