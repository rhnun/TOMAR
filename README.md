# TOMAR Dosya Sıkıştırıcı

**TOMAR**; tamamen **Türkçe**, **çoklu platform** (macOS, Windows, Linux / Pardus), **ücretsiz**, hiçbir **telemetri veya veri takibi içermeyen**, yerel (**native**) performanslı modern bir dosya sıkıştırma ve arşiv yöneticisidir.

## Özellikler

- **Geniş Arşiv Formatı Desteği:**
  - **Oluşturma:** `.zip`, `.tar`, `.tar.gz`, `.tar.zst`, `.gz`, `.zst` *(sistemde resmi `rar` aracı kuruluysa `.rar` RAR5)*
  - **Açma, Listeleme ve Doğrulama:** `.zip`, `.rar` (RAR4/RAR5 ve çoklu ciltli `.part1.rar` / `.r00`), `.7z`, `.tar`, `.tar.gz`, `.tar.zst`, `.tar.bz2`, `.tar.xz`, `.gz`, `.zst`
- **Şifreli Arşivler:** Şifreli `.zip` (ZipCrypto & AES-256), `.7z` ve `.rar` arşivleri için otomatik parola penceresi.
- **Güvenlik Korumaları:** Yerleşik **Zip Slip** (hedef klasör dışına yazma) ve **Zip Bomb** (aşırı boyut / oran / öğe sayısı) engelleme.
- **Kompakt Masaüstü Arayüzü:**
  - Sürükle-bırak paketleme kuyruğu (dosya/klasör ekleyip çıkarma, renkli aktif format seçici ve sıkıştırma seviyesi seçimi)
  - Arşivi çıkarmadan klasör ağacında gezinme, tıklanabilir breadcrumb, sıralanabilir sütunlar, çoklu seçim ve anlık arama
  - Disk yazmadan metin/kod ve görsel dosyaları için **canlı önizleme paneli**
  - Koyu / Açık / Sistem teması
- **CPU Performans Testi:** `Zstd`, `Deflate` ve `Brotli` için bellek içi **Single-Core** ve **Multi-Core** CPU hız ve puan ölçümü (`Hız` penceresi ve `tomar bench`).
- **İşletim Sistemi Kabuk Entegrasyonu:**
  - **Windows:** Tek bir açılır **`TOMAR ▸`** Explorer sağ tık alt menüsü, otomatik uzantı bağlantıları ve doğrudan TOMAR varsayılan uygulama seçici
  - **macOS:** Finder sağ tık Hızlı İşlemler (Quick Actions), `.app` dosya ilişkilendirme ve Dock ikonu
  - **Linux / Pardus:** `.desktop` MIME kaydı, `xdg-mime` varsayılan atama, KDE Dolphin servis menüsü ve GNOME Nautilus scriptleri
- **Tek İkili (Masaüstü + CLI):** Ayrı kurulum gerektirmeyen tek çalıştırılabilir dosya ile hem masaüstü uygulaması hem komut satırı aracı (`add`, `extract`, `list`, `test`, `bench`).

## Kurulum

[GitHub Releases](../../releases) sayfasından işletim sisteminize uygun paketi indirin:

| İşletim Sistemi | Paket | Kurulum |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | `TOMAR-1.0.0-osx-arm64.pkg` | Çift tıklayın (`/Applications/TOMAR.app`, `tomar` CLI ve Finder sağ tık işlemleri otomatik kurulur) |
| **macOS (Sürükle-Bırak)** | `TOMAR-1.0.0-osx-arm64.dmg` | Açıp `TOMAR.app` uygulamasını `Applications` klasörüne sürükleyin |
| **Windows (x64)** | `TOMAR-1.0.0-win-x64-Setup.zip` | Arşivi açıp `Kur-TOMAR.bat` dosyasına çift tıklayın |
| **Linux / Pardus (x64)** | `TOMAR-1.0.0-linux-x64.run` | `chmod +x TOMAR-1.0.0-linux-x64.run && ./TOMAR-1.0.0-linux-x64.run` |

## Komut Satırı Kullanımı

```bash
# Yeni arşiv oluştur
tomar add yedek.tar.zst ./belgeler --level balanced

# Arşiv içeriğini listele
tomar list yedek.tar.zst

# Arşivi çıkar
tomar extract yedek.tar.zst -o ./cikti --conflict rename

# Arşiv bütünlüğünü doğrula
tomar test yedek.tar.zst

# Single-Core & Multi-Core CPU performans testi
tomar bench --codec zstd
```

## Kaynaktan Derleme

Gereksinim: **.NET 10 SDK**

```bash
dotnet restore FerroZip.slnx --configfile NuGet.Config
dotnet build FerroZip.slnx
dotnet test
dotnet run --project src/FerroZip.Desktop
```

## Geliştirici & Lisans

- **Yazılımcı:** Orhan Uzan
- **E-posta:** [orhanuzan@gmail.com](mailto:orhanuzan@gmail.com)
- **Telefon / WhatsApp:** [0544 828 7064](https://wa.me/905448287064)
- **Lisans:** [MIT License](LICENSE)
