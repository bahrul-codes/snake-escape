# 🐍 Snake Escape: The Maze Challenge

**Snake Escape: The Maze Challenge** merupakan permainan berbasis terminal yang dikembangkan menggunakan bahasa pemrograman C++ dengan bantuan library NCurses. Dalam permainan ini, pemain mengendalikan seekor ular untuk menjelajahi labirin, mengumpulkan makanan, dan menemukan pintu keluar agar dapat memenangkan permainan.

Permainan ini menggabungkan konsep permainan ular klasik dengan tantangan labirin yang membutuhkan ketelitian dalam mengatur arah pergerakan ular.

## 📑 Daftar Isi

1. [Tentang Projek](#-tentang-projek)
2. [Fitur Utama](#-fitur-utama)
3. [Struktur Projek](#-struktur-projek)
4. [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
5. [Persyaratan Instalasi](#-persyaratan-instalasi)
6. [Cara Instalasi](#-cara-instalasi)
7. [Cara Menjalankan Program](#-cara-menjalankan-program)
8. [Kontrol Permainan](#-kontrol-permainan)
9. [Cara Bermain](#-cara-bermain)

## 🎮 Tentang Projek

Snake Escape adalah permainan yang menggabungkan mekanisme permainan ular klasik dengan tantangan menjelajahi labirin. Pemain harus mengendalikan ular untuk melewati jalur yang tersedia, mengumpulkan makanan, serta menghindari tabrakan dengan dinding maupun tubuh ular sendiri.

Untuk memenangkan permainan, pemain harus mengumpulkan sebanyak **7 makanan** terlebih dahulu. Setelah seluruh makanan terkumpul, pintu keluar akan terbuka dan pemain harus mengarahkan ular menuju pintu tersebut.

Projek ini dikembangkan secara berkelompok sebagai penerapan materi pemrograman C++, seperti penggunaan variabel, tipe data, percabangan, perulangan, array, fungsi, struct, pointer, dan pemrograman modular.

## ✨ Fitur Utama

- **Intro Game** – Menampilkan halaman pembuka dengan judul dan subjudul permainan yang dilengkapi animasi teks.
- **Main Menu** – Menyediakan halaman menu PLAY untuk memulai permainan.
- **Snake Movement** – Mengatur pergerakan ular menggunakan tombol panah pada keyboard.
- **Maze System** – Menyediakan labirin sebagai area utama permainan dengan jalur dan dinding.
- **Food Collection** – Menghasilkan makanan secara acak pada lokasi yang tidak ditempati ular maupun dinding.
- **Snake Growth** – Menambah panjang tubuh ular setiap kali berhasil memakan makanan.
- **Collision Detection** – Mendeteksi tabrakan ular dengan dinding dan tubuhnya sendiri.
- **Score System** – Menampilkan jumlah makanan yang telah dikumpulkan dari target 7 makanan.
- **Exit Challenge** – Membuka pintu keluar setelah pemain berhasil mengumpulkan 7 makanan.
- **Win and Game Over Screen** – Menampilkan hasil permainan berdasarkan keberhasilan atau kegagalan pemain.

## 📂 Struktur Projek

```text
snake-escape/
│
├── CODE/
│   ├── main.cpp
│   ├── menu.cpp
│   ├── menu.h
│   ├── game.cpp
│   ├── game.h
│   ├── maze.cpp
│   ├── maze.h
│   ├── snake.cpp
│   └── snake.h
│
└── README.md
```

### Penjelasan File

| File | Keterangan |
|---|---|
| `main.cpp` | Menjadi titik awal program dan mengatur inisialisasi serta pengakhiran NCurses. |
| `menu.cpp` | Mengatur tampilan intro dan menu utama permainan. |
| `menu.h` | Berisi deklarasi fungsi yang berkaitan dengan menu. |
| `game.cpp` | Mengatur keseluruhan alur permainan, mulai dari pembuatan makanan, pergerakan ular, sistem skor, hingga kondisi menang dan kalah. |
| `game.h` | Berisi deklarasi fungsi utama permainan. |
| `maze.cpp` | Mengatur bentuk labirin, tampilan labirin, pemeriksaan dinding, dan pembukaan pintu keluar. |
| `maze.h` | Berisi deklarasi struktur dan fungsi yang berkaitan dengan labirin. |
| `snake.cpp` | Mengatur posisi awal ular, pergerakan, perubahan arah, pertumbuhan, dan pemeriksaan tabrakan ular. |
| `snake.h` | Berisi deklarasi struktur dan fungsi yang berkaitan dengan ular. |

## 🛠️ Teknologi yang Digunakan

- **Bahasa Pemrograman:** C++
- **Library:** NCurses
- **Compiler:** GNU C++ (G++)
- **Code Editor:** Visual Studio Code
- **Lingkungan Pengembangan:** Linux melalui WSL Ubuntu
- **Version Control:** Git dan GitHub

## 💻 Persyaratan Instalasi

Sebelum menjalankan permainan, pastikan perangkat telah memiliki:

1. Sistem operasi Linux atau WSL Ubuntu.
2. GNU C++ Compiler (G++).
3. Library NCurses.
4. Git.

Untuk menginstal kebutuhan program pada Ubuntu, jalankan perintah berikut:

```bash
sudo apt update
sudo apt install g++ libncurses-dev git
```

## 📥 Cara Instalasi

Clone repository menggunakan perintah berikut:

```bash
git clone https://github.com/bahrul-codes/snake-escape.git
```

Masuk ke direktori projek:

```bash
cd snake-escape
```

## ▶️ Cara Menjalankan Program

Pastikan berada di direktori utama `snake-escape`, kemudian lakukan kompilasi seluruh file C++ menggunakan perintah:

```bash
g++ -std=c++17 CODE/main.cpp CODE/menu.cpp CODE/game.cpp CODE/maze.cpp CODE/snake.cpp -o snake_escape -lncurses
```

Setelah proses kompilasi berhasil, jalankan permainan dengan perintah:

```bash
./snake_escape
```

**Catatan:** Kompilasi dilakukan dari direktori utama repository. File `main.cpp` hanya disertakan satu kali agar tidak terjadi kesalahan `multiple definition of main`.

## 🎯 Kontrol Permainan

| Tombol | Fungsi |
|---|---|
| ↑ (Panah Atas) | Menggerakkan ular ke atas. |
| ↓ (Panah Bawah) | Menggerakkan ular ke bawah. |
| ← (Panah Kiri) | Menggerakkan ular ke kiri. |
| → (Panah Kanan) | Menggerakkan ular ke kanan. |
| ENTER | Memulai permainan dari menu PLAY. |
| Tombol apa saja | Melanjutkan dari halaman intro. |

**Catatan:** Ular tidak dapat langsung berbalik ke arah yang berlawanan dengan arah gerak sebelumnya.

## 🕹️ Cara Bermain

1. Jalankan program melalui terminal.
2. Halaman intro Snake Escape akan ditampilkan dengan animasi judul permainan.
3. Tekan sembarang tombol untuk melanjutkan.
4. Pada halaman menu utama, tekan ENTER pada pilihan PLAY.
5. Setelah permainan dimulai, kendalikan ular menggunakan tombol panah.
6. Jelajahi labirin dan kumpulkan makanan yang muncul secara acak.
7. Hindari tabrakan dengan dinding dan tubuh ular sendiri.
8. Setiap makanan yang berhasil dikumpulkan akan menambah panjang ular dan skor permainan.
9. Kumpulkan sebanyak 7 makanan untuk membuka pintu keluar.
10. Setelah pintu keluar terbuka, arahkan ular menuju pintu tersebut untuk memenangkan permainan.

Jika ular menabrak dinding atau tubuhnya sendiri sebelum mencapai pintu keluar, permainan akan berakhir dan menampilkan layar Game Over.

---

**Snake Escape: The Maze Challenge** dikembangkan sebagai projek pembelajaran pemrograman C++ secara berkelompok dengan menerapkan konsep dasar pemrograman dan pemrograman modular.

