# Antaran: Planet Paris van Java

Game 3D di browser tentang kurir muda yang mengantar barang di sebuah planet mungil berisi Bandung: trotoar batu Jalan Braga, Gedung Sate, gang-gang bermural, Kampus UNIKOM di Dipatiukur, sampai kabut Lembang.

**Main sekarang:** https://riizuki.github.io/antarankurir-game/

![Jalan Braga saat sore](screenshots/braga-sore.jpg)

## Fitur

- **Planet mungil Bandung.** Satu putaran planet sekitar satu menit jalan kaki, dengan gravitasi ke pusat planet.
- **Tempat ikonik:**
  - Jalan Braga dengan bangunan Hindia Belanda
  - Gedung Sate skala 1:1 dan Lapangan Gasibu
  - Kampus UNIKOM, dimodelkan dari file Blender
  - Dago, Lembang, serta stasiun dengan kereta uap
- **Tiga misi antaran** dengan dialog berbahasa Indonesia:
  - Batagor untuk Kang Dimas
  - Surat cinta untuk Teh Euis
  - Draf skripsi untuk Bu Ratna
- **Tiga cara bergerak:** jalan kaki, sepeda, dan motor bebek klasik. Ada juga lompat ganda dengan salto.
- **Lima suasana waktu:** subuh (blue hour), pagi, siang, sore, dan malam.
- **Mode foto dan selfie:**
  - 6 pose dan 5 filter
  - Timer 3 detik
  - Hasil foto bisa disimpan sebagai JPG
- **NPC yang hidup:** menyapa saat kamu lewat, ikut bergaya saat difoto, dan bersorak ketika barang antaran sampai.

| | |
|---|---|
| ![Braga malam](screenshots/braga-malam.jpg) | ![Kampus UNIKOM](screenshots/kampus-unikom.jpg) |
| ![Gedung Sate](screenshots/gedung-sate.jpg) | ![Motor bebek](screenshots/motor.jpg) |

## Kontrol

| Laptop | HP |
|---|---|
| **WASD / panah**: jalan, **Shift**: lari/ngebut | Joystick kiri (dorong penuh = lari) |
| **Spasi**: lompat (tekan 2× untuk salto) | Tombol **Lompat** |
| **E**: bicara dengan NPC | Tombol **Bicara** |
| **1 / 2 / 3**: jalan kaki / sepeda / motor | Tombol di kanan atas |
| **T**: ganti waktu | Tombol waktu di kanan atas |
| **C**: mode foto & selfie | Tombol **Kamera** |
| Seret mouse: putar kamera | Geser layar: putar kamera |

## Teknis

- Satu file `index.html` tanpa proses build. Three.js r160 dimuat dari CDN jsDelivr, jadi butuh koneksi internet.
- Semua bangunan, karakter, kendaraan, dan pohon dibuat secara prosedural di kode. Satu-satunya model eksternal adalah kampus UNIKOM, yang dikonversi dari file Blender milik pembuat.
- Bisa dimainkan di browser modern, baik laptop maupun HP.

## Kredit

Dibuat oleh [Rizky Al Farid Hafizh](https://github.com/riizuki).
Semua aset dan desain dalam game ini orisinal. Game ini tidak memakai logo, merek, atau karakter dari game maupun perusahaan lain.
