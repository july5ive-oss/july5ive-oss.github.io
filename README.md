# 🧮 Portal Petualangan Singapore Math

**Portal Petualangan Singapore Math** adalah aplikasi web pembelajaran matematika interaktif berbasis kurikulum *Singapore Math* untuk jenjang Sekolah Dasar (Kelas 1 hingga Kelas 6 SD). Aplikasi ini dirancang menggunakan pendekatan **CPA (*Concrete • Pictorial • Abstract*)** untuk membantu siswa memahami konsep matematika secara bertahap dan menyenangkan.

🌐 **Akses Live Website:** [https://july5ive-oss.github.io](https://july5ive-oss.github.io)

---

## ✨ Fitur Utama

* **12 Level Pembelajaran Interaktif**: Terbagi menjadi 3 tingkat kesulitan yang disesuaikan dengan jenjang kelas SD:
  * **Basic (Level 1 – 4):** Fondasi berhitung dasar (Rekomendasi Kelas 1 – 2 SD).
  * **Intermediate (Level 5 – 8):** Penguasaan strategi visual *Bar Model* (Rekomendasi Kelas 3 – 4 SD).
  * **Advance (Level 9 – 12):** Konsep lanjutan aljabar, geometri, dan kecepatan (Rekomendasi Kelas 5 – 6 SD).
* **Kurikulum Pendekatan CPA**: Membantu transisi pemahaman dari benda konkret, representasi gambar/diagram, hingga simbol angka abstrak.
* **Kartu Petualang & Kustomisasi Profil**: Siswa dapat memasukkan nama panggilan, memilih jenjang kelas, serta memilih karakter avatar sebelum memulai petualangan.
* **Pelacakan Progres Belajar**: Indikator penyelesaian level (`0 / 12 Selesai`) dan filter kategori level (*Semua Level, Basic, Intermediate, Advance*) untuk memudahkan navigasi.

---

## 📖 Panduan Penggunaan (Untuk Orang Tua & Anak)

### 🧒 Untuk Anak (Petualang Cilik)
1. **Buat Kartu Petualangmu**: Saat pertama kali membuka halaman, isi **Nama Panggilan**, pilih **Jenjang Kelas**, dan tentukan **Karakter Avatar** favoritmu, lalu klik **Simpan Profil**.
2. **Pilih Level Sesuai Kelas**: Gunakan tombol filter (*Basic*, *Intermediate*, atau *Advance*) untuk menemukan level yang direkomendasikan bagi kelasmu.
3. **Selesaikan Tantangan**: Klik salah satu kartu level untuk mulai berlatih dan kumpulkan progres hingga mencapai `12 / 12 Selesai`.
4. **Ubah Profil Kapan Saja**: Jika ingin mengganti nama, kelas, atau avatar, cukup klik tombol **Ubah Profil** di bagian atas halaman.

### 👨‍👩‍👧‍👦 Untuk Orang Tua / Pendamping
1. **Sesuaikan Titik Mulai**: Gunakan panduan rekomendasi kelas pada pengaturan profil agar anak mulai dari level yang tepat tanpa merasa kewalahan:
   * **Kelas 1 – 2 SD:** Mulai dari *Basic 1 – 4*.
   * **Kelas 3 – 4 SD:** Mulai dari *Intermediate 1 – 4*.
   * **Kelas 5 – 6 SD:** Mulai dari *Advance 1 – 4*.
2. **Dampingi Proses CPA**: Dorong anak untuk memahami visualisasi gambar/diagram (*Pictorial*) sebelum langsung menghitung angka (*Abstract*), terutama saat memasuki materi *Bar Model*.
3. **Pantau Progres Belajar**: Gunakan penghitung progres di bagian atas portal untuk melihat jumlah level yang telah diselesaikan anak secara berkala.
4. **Gunakan Perangkat yang Sama**: Data profil dan progres tersimpan di penyimpanan lokal (*Local Storage*) peramban (*browser*), sehingga disarankan menggunakan perangkat dan *browser* yang sama agar progres tidak tereset.

---

## 📂 Struktur Proyek

```text
july5ive-oss.github.io/
├── index.html          # Halaman utama (Portal & Pemilihan Level)
├── sub-pages/          # Folder berisi halaman materi/kuis interaktif per level
└── README.md           # Dokumentasi proyek
```

---

## 🚀 Cara Menjalankan Secara Lokal

Karena aplikasi ini dibangun menggunakan teknologi web statis (*HTML/CSS/JavaScript*), Anda tidak memerlukan instalasi *server* khusus untuk menjalankannya:

1. *Clone* repositori ini ke komputer Anda:
   ```bash
   git clone https://github.com
   ```
2. Masuk ke folder proyek:
   ```bash
   cd july5ive-oss.github.io
   ```
3. Klik dua kali pada file `index.html` untuk membukanya langsung di *browser* pilihan Anda.

---

## 🛠️ Teknologi yang Digunakan

* **HTML5 & CSS3** – Struktur halaman dan antarmuka responsif.
* **Vanilla JavaScript** – Logika interaktif, penyimpanan profil pemain, dan pelacakan progres.
* **GitHub Pages** – *Hosting* statis untuk publikasi web.

---

## 📝 Lisensi

Proyek ini dibuat untuk tujuan edukasi dan pembelajaran interaktif anak.
