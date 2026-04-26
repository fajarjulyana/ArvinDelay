# Arvin Delay

<img src="capture/capture.gif">

# Delay Plugin - "Echoes of Arvin"

Plugin audio berbasis **JUCE** yang menghadirkan nuansa delay analog dalam balutan antarmuka pedal klasik yang legendaris. Proyek ini merupakan bagian dari seri **Arvin Plugin** yang berfokus pada emulasi perangkat keras (hardware) ke dalam domain digital.

## 🚀 Status Pengembangan

Saat ini dalam fase **Prototype / Versi 1.0**.

  * **Fitur Saat Ini:** Kontrol Level (Dry/Wet) dan Volume output dengan visualisasi knob interaktif.
  * **Target Berikutnya:** Penambahan kontrol *Time* (ms) dan *Feedback* (jumlah repetisi) untuk kontrol delay yang lebih komprehensif.

## 🛠 Fitur Utama

  * **Level Control:** Mengatur intensitas atau campuran sinyal delay (Mix) terhadap sinyal asli.
  * **Volume Control:** Mengatur gain akhir sebelum sinyal keluar dari plugin.
  * **Classic Stompbox GUI:** Desain antarmuka hijau ikonik dengan skema warna yang nyaman di mata, memberikan nuansa bermain gitar di era analog.
  * **Low Latency Processing:** Dioptimalkan menggunakan library JUCE DSP untuk performa yang ringan di DAW.

## 💻 Teknologi yang Digunakan

  * **Framework:** [JUCE](https://juce.com/) (C++) versi 7.0.9.
  * **Format:** VST3, AU, dan Standalone Application.
  * **OS:** Windows, macOS, dan Linux.

## 👷‍♂️ Pengembang

Dibuat dengan penuh dedikasi oleh **Fajar Julyana**.

-----

### Cara Menggunakan (Untuk Pengembangan)

1.  Clone repositori ini.
2.  Buka berkas `.jucer` menggunakan **Projucer**.
3.  Pastikan modul `juce_audio_processors` dan `juce_dsp` sudah tercentang.
4.  Export dan Build sesuai dengan IDE yang kamu gunakan (Visual Studio / Xcode).

-----

### Catatan Tambahan

> *"Desain visual sangat penting dalam sebuah plugin. Dengan antarmuka yang familiar, pengguna akan merasa lebih terhubung secara emosional dengan suara yang dihasilkan."*
