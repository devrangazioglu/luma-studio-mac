# Luma Studio

Windows ve Mac için çok kanallı video kurgu programı. Videoların bilgisayarında işlenir. Deneme sürümüdür.

Tanıtım sitesi: https://luma-studio.lumastudio-app.workers.dev

## İndir

Sürüm: 0.9.7. Dosyalar yaklaşık 1 GB. GitHub hesabı gerekmez.

| İndir | Kime |
|---|---|
| **[Windows için indir](https://github.com/devrangazioglu/luma-studio-mac/raw/main/Luma-Studio-0.9.7-Windows-Kurulum.exe)** | Windows 10 ve 11, 64 bit |
| **[Apple Silicon için indir](https://github.com/devrangazioglu/luma-studio-mac/raw/main/Luma-Studio-0.9.7-Mac-AppleSilicon.tar.xz)** | M1, M2, M3, M4, M5 işlemcili Mac |
| **[Intel için indir](https://github.com/devrangazioglu/luma-studio-mac/raw/main/Luma-Studio-0.9.7-Mac-Intel.tar.xz)** | Intel işlemcili Mac |

Hangi Mac olduğunu bilmiyorsan: Apple menüsü → Bu Mac Hakkında. "Çip" satırında "Apple M…" yazıyorsa Apple Silicon.

## Windows'ta aç

1. İnen dosyayı aç.
2. "Windows bilgisayarınızı korudu" yazarsa "Ek bilgi", sonra "Yine de çalıştır"a bas (programın yayıncı imzası henüz yok).
3. Kurulum bitince masaüstünden aç.

## Mac'te aç

1. İnen dosyaya çift tıkla. "Luma-Studio" klasörü çıkar; onu İndirilenler'de bırak.
2. Terminal'i aç, şu satırı yapıştırıp Enter'a bas (programın Apple imzası henüz yok):

   ```bash
   xattr -cr ~/Downloads/Luma-Studio
   ```
3. Klasördeki **Luma Studio**'ya çift tıkla.

## Güncelleme

0.9.7'den sonra yeniden kurman gerekmez: program yeni sürümü kendisi indirir, "Güncelle" düğmesi çıkar.

0.9.6 ya da daha eskisi varsa bu sürümü bir kez elle kur. Mac'te önce Luma Studio'yu kapat ve İndirilenler'deki eski "Luma-Studio" klasörünü sil. O klasörün içine proje kaydettiysen önce onu başka yere taşı.
