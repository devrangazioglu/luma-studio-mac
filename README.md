# Luma Studio (Mac)

Mac için çok kanallı video kurgu programı. İnternetsiz çalışır. Deneme sürümüdür.

## İndir

Sürüm: 0.9.4 (dosyalar şu an yükleniyor, bağlantılar kısa süre sonra açılacak). Dosyalar yaklaşık 1 GB. GitHub hesabı gerekmez.

| İndir | Kime |
|---|---|
| **[Apple Silicon için indir](https://github.com/devrangazioglu/luma-studio-mac/raw/main/Luma-Studio-0.9.4-Mac-AppleSilicon.tar.xz)** | M1, M2, M3, M4, M5 işlemcili Mac |
| **[Intel için indir](https://github.com/devrangazioglu/luma-studio-mac/raw/main/Luma-Studio-0.9.4-Mac-Intel.tar.xz)** | Intel işlemcili Mac |

Hangisi olduğunu bilmiyorsan: Apple menüsü → Bu Mac Hakkında. "Çip" satırında "Apple M…" yazıyorsa ilk dosya.

## Aç

1. İnen dosyaya çift tıkla. "Luma-Studio" klasörü çıkar; onu İndirilenler'de bırak.
2. Terminal'i aç, şu satırı yapıştırıp Enter'a bas (programın Apple imzası henüz yok):

   ```bash
   xattr -cr ~/Downloads/Luma-Studio
   ```
3. Klasördeki **Luma Studio**'ya çift tıkla.

Eski sürüm varsa önce Luma Studio'yu kapat ve İndirilenler'deki eski "Luma-Studio" klasörünü sil. O klasörün içine proje kaydettiysen önce onu başka yere taşı.
