# TOMAR (𐱃𐰆𐰢𐰺)

C# (.NET 10) ve **Avalonia UI 12** ile geliştirilmiş, **macOS, Windows ve Linux** destekli kompakt ve güvenli arşiv yöneticisi ve komut satırı aracı.

Logo & Marka: Eski Türkçe (Göktürk) alfabesindeki **`𐱃𐰆𐰢𐰺`** (*TOMAR* — dürülmüş kâğıt/paket) yazıtını sıkıştırma presi temasıyla birleştiren özel vektör & çoklu platform ikonları (`Assets/tomar-logo.png`, `.ico`, `.svg`, `packaging/macos/tomar.icns`).

## Mimari

- **`src/FerroZip.Core`**: Çoklu format sıkıştırma/açma motoru (`.zip`, `.tar`, `.tar.gz`, `.tar.zst`, `.gz`, `.zst`, `.7z`, `.tar.bz2`, `.tar.xz`), dahili **RAR4/RAR5 + çoklu cilt (`.part1.rar`, `.r00`) + şifreli RAR** okuma/çıkarma/doğrulama, sistemde resmi `rar` CLI kuruluysa `.rar` (RAR5) oluşturma köprüsü, magic-byte format algılama, **Zip Slip** & **Zip Bomb** güvenlik korumaları, streaming I/O, canlı hız/ilerleme ve iptal desteği.
- **`src/FerroZip.Cli`**: Komut satırı istemcisi (`add`, `extract`, `list`, `test`).
- **`src/FerroZip.Desktop`**: Avalonia UI 12 cross-platform masaüstü uygulaması (arşiv gezgini, sürükle-bırak, anlık arama, seçili çıkarma, bütünlük doğrulama, koyu/açık sistem teması).
- **`tests/FerroZip.Tests`**: xUnit birim, format roundtrip, Türkçe karakter ve güvenlik test paketi.

## Çalıştırma

### Masaüstü Uygulaması (Avalonia UI)

```bash
dotnet run --project src/FerroZip.Desktop
```

### Komut Satırı (CLI)

```bash
# Yeni arşiv oluştur (.zip, .tar, .tar.gz, .tar.zst, .gz, .zst)
dotnet run --project src/FerroZip.Cli -- add yedek.tar.zst ./belgeler --level balanced

# Arşiv içeriğini açmadan listele
dotnet run --project src/FerroZip.Cli -- list yedek.tar.zst

# Arşiv bütünlüğünü doğrula
dotnet run --project src/FerroZip.Cli -- test yedek.tar.zst

# Arşivi çıkar
dotnet run --project src/FerroZip.Cli -- extract yedek.tar.zst -o ./cikti --conflict rename
```

### Testleri Çalıştırma

```bash
dotnet test
```

## Tek Tıkla Kurulum (Setup) ve Sistem Entegrasyonu (Faz 4)

Uygulama ilk açıldığında varsayılan arşiv yöneticisi değilse kullanıcıya **Varsayılan Yap / Şimdi Değil / Bir Daha Sorma** uyarısı gösterir; ayrıca **Ayarlar → Sistem Entegrasyonu** altından sağ tık menüleri tek tıkla kurulabilir veya kaldırılabilir.

### macOS — Tek Tık `.pkg` Kurulumu ve `.dmg`
```bash
./packaging/macos/build-installer.sh osx-arm64 1.0.0
# Çıktılar:
#   dist/TOMAR-1.0.0-osx-arm64.pkg  (Çift tıkla kur: /Applications/TOMAR.app + CLI + Finder Hızlı İşlemler)
#   dist/TOMAR-1.0.0-osx-arm64.dmg  (Sürükle-bırak disk imajı)
```

### Windows — Tek Tık `TOMAR-Setup.exe` Kurulum Sihirbazı
```powershell
.\packaging\windows\build-windows-installer.ps1 -Version 1.0.0 -Rid win-x64
# Çıktı: dist\TOMAR-Setup-1.0.0-win-x64.exe
# (Explorer sağ tık menüleri, .zip/.rar/.7z/.tar/.zst kayıtlı uygulama, masaüstü kısayolu, tomar CLI)
```

### Linux — Tek Tık `.deb` ve Evrensel `.run` Kurulumu
```bash
./packaging/linux/build-linux-setup.sh linux-x64 1.0.0
# Çıktılar:
#   dist/TOMAR-1.0.0-linux-x64.deb  (Ubuntu / Debian çift tık kurulumu)
#   dist/TOMAR-1.0.0-linux-x64.run  (Tüm dağıtımlar için tek dosya otomatik kurulum + MIME + Dolphin/Nautilus)
```

