# Latihan Flutter Android: Platform Channel, Build, dan Deploy

Tugas Pertemuan 10 (Platform Channel) dan Pertemuan 11 (Build dan Deploy) mata kuliah Pemrograman Multi Platform Lanjutan.

Aplikasi ini memakai **MethodChannel** untuk menghubungkan Flutter (Dart) dengan sistem native Android (Kotlin). Ada dua alur komunikasi:

1. **Native ke Flutter**: Flutter meminta level baterai, lalu Android mengirim hasilnya lewat `BatteryManager`.
2. **Flutter ke Native**: Flutter mengirim teks dan durasi, lalu Android menampilkannya sebagai Native Toast.

## Identitas

- Nama: Zahro Safitri
- NIM: 2411500063
- Kelas: TA5J

## Fitur

| Fitur | Arah data | Method | Hasil |
| --- | --- | --- | --- |
| Cek level baterai | Native ke Flutter | `getBatteryLevel` | Persentase baterai tampil di layar |
| Native Toast | Flutter ke Native | `showToast` | Toast muncul dengan teks dari input |
| Durasi Toast (latihan) | Flutter ke Native | `showToast` dengan argumen `isLong` | Toast singkat atau lama sesuai saklar |
| Halaman About (Pertemuan 11) | Flutter ke Native | `showToast` | Toast dan dialog berisi nama dan NIM |

## File penting

- `lib/main.dart`: kode Flutter (tampilan dan pemanggil channel)
- `android/app/src/main/kotlin/com/a2411500063/latihanflutter/MainActivity.kt`: kode native Android
- `android/app/build.gradle.kts`: konfigurasi build dan penandatanganan
- `pubspec.yaml`: versi aplikasi dan konfigurasi ikon

## Cara kerja singkat

1. Sisi Flutter dan Android memakai nama channel yang sama persis: `com.example.app/battery`.
2. Flutter memanggil `platform.invokeMethod('namaMethod', argumen)`.
3. Di Android, `setMethodCallHandler` membaca `call.method` lalu menjalankan logika native.
4. Hasilnya dikembalikan lewat `result.success(...)`, `result.error(...)`, atau `result.notImplemented()`.

## Latihan: durasi Toast

Flutter mengirim argumen kedua bernama `isLong` bertipe `bool`. Di `MainActivity.kt`, argumen itu dibaca dengan nilai bawaan `false`, lalu dipakai untuk memilih `Toast.LENGTH_LONG` atau `Toast.LENGTH_SHORT`. Di layar ada saklar **Durasi Toast** untuk mengatur nilainya.

## Cara menjalankan

Prasyarat: Flutter SDK, Android SDK, dan HP Android dengan USB Debugging aktif (atau emulator).

```
flutter pub get
flutter devices
flutter run -d <id_perangkat>
```

Pilih perangkat Android, bukan Chrome, Edge, atau Windows. Setiap kali kode Kotlin diubah, hentikan aplikasi lalu jalankan ulang dengan `flutter run`.

## Kriteria keberhasilan

- [x] Aplikasi berjalan di perangkat Android
- [x] Tombol baterai menampilkan persentase yang valid
- [x] Input teks Flutter muncul sebagai Native Toast
- [x] Tidak ada `MissingPluginException`
- [x] Latihan `isLong` berfungsi

## Bukti hasil uji (Pertemuan 10)

Perangkat uji: Samsung SM-A075F, Android 16 (API 36).

Pada kedua screenshot, hasil cek baterai ikut tampil di card atas, sedangkan Toast muncul di bagian bawah layar.

**Toast durasi singkat** (saklar mati, `Toast.LENGTH_SHORT`)

![Toast singkat](docs/screenshots/toast-singkat.jpg)

**Toast durasi lama** (saklar menyala, `Toast.LENGTH_LONG`)

![Toast lama](docs/screenshots/toast-lama.jpg)

## Pertemuan 11: Build dan Deploy

Proyek Pertemuan 10 dilanjutkan untuk materi build dan deploy aplikasi Android.
Pekerjaan Pertemuan 11 dikerjakan di branch `pertemuan-11`, lalu digabung ke `main`.
Kondisi akhir Pertemuan 10 tetap tersimpan pada tag `pertemuan-10`.

### Perubahan yang dilakukan

| Aspek | Nilai |
| --- | --- |
| Versi (`pubspec.yaml`) | `1.0.1+2` |
| Application ID | `com.a2411500063.latihanflutter` |
| Nama aplikasi di HP (`android:label`) | `2411500063 Zahro` |
| Ikon | Custom, dibuat dengan `flutter_launcher_icons` dari `assets/icon/icon.png` |
| Penandatanganan | Keystore release, dibaca lewat `android/key.properties` |
| Hasil build | APK release dan AAB (App Bundle) |

Keystore (`.jks`) dan `key.properties` sengaja **tidak** disertakan di repository karena berisi kunci rahasia.

### Perintah build

```
dart run flutter_launcher_icons
flutter build apk --release
flutter build apk --release --split-per-abi
flutter build appbundle
flutter install --release
```

APK dipakai untuk pemasangan langsung di HP. AAB dipakai untuk diunggah ke Google Play, lalu Play membuat APK yang lebih kecil sesuai perangkat pengguna.

### Latihan: halaman About

Ikon info di pojok kanan atas aplikasi menampilkan Toast native dan dialog berisi nama, NIM, kelas, dan versi.

### Bukti hasil uji (Pertemuan 11)

Perangkat uji: Samsung SM-A075F. Aplikasi dipasang dari APK release.

| Bukti | Screenshot |
| --- | --- |
| Halaman About (NIM dan nama) | ![About](docs/screenshots/about-nim-nama.jpg) |
| Ukuran APK dan AAB | ![Ukuran](docs/screenshots/ukuran-apk.jpg) |
| Cek level baterai (build Pertemuan 11) | ![Baterai](docs/screenshots/p11-baterai.jpg) |
| Toast singkat (build Pertemuan 11) | ![Toast singkat](docs/screenshots/p11-toast-singkat.jpg) |
| Toast lama (build Pertemuan 11) | ![Toast lama](docs/screenshots/p11-toast-lama.jpg) |

## Referensi

- [Flutter Platform Channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Contoh resmi platform_channel](https://github.com/flutter/samples/tree/main/platform_channel)