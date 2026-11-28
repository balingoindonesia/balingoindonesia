# Balingo

## Tentang Balingo

Balingo adalah aplikasi web yang dirancang untuk membantu siswa, khususnya siswa SD, mengenal dan berlatih Aksara Bali melalui browser ponsel maupun desktop.

Pada fase awal (MVP), proyek ini ditujukan untuk 100–1.000 pengguna awal dengan sesi belajar singkat sekitar 5–7 menit. Karena banyak siswa SD belum memiliki email atau nomor HP pribadi, mereka masuk memakai akun yang sudah disiapkan sekolah atau tim (`Username` atau `NIS` dan `PIN`), tanpa halaman pendaftaran publik. Seluruh materi aksara, transliterasi, dan bank soal disiapkan untuk divalidasi oleh Dosen Bahasa Bali.

## Alur belajar

### Menu Belajar

Siswa mengikuti materi secara berurutan tanpa sistem nyawa (*Hearts*). Jalur dimulai dari 18 huruf Aksara Wianjana (*Hanacaraka*) satu per satu. Pada tiap huruf, siswa membaca kartu materi (nama, transliterasi, makna, tampilan SVG, serta gambar panduan langkah menulis statis, bernilai `+20 XP` saat pertama selesai), lalu mengerjakan 10 soal terurut (`+5 XP` per jawaban benar dan bonus `+10 XP` setelah paket tuntas).

Setelah ke-18 huruf Wianjana selesai, jalur 10 Angka dasar (`0–9`) terbuka dengan materi per angka dan satu paket evaluasi gabungan berisi 10 soal. Jika siswa keluar sebelum sesi selesai, posisi terakhirnya disimpan di server agar bisa langsung dilanjutkan saat kembali membuka aplikasi.

### Menu Latihan

Menu ini terbuka sejak awal tanpa harus menyelesaikan Menu Belajar. Tersedia 10 level dengan masing-masing 10 soal campuran dari seluruh materi MVP (18 Wianjana dan 10 Angka), bertahap dari Level 1 hingga Level 10 (`+10 XP` per jawaban benar pada kelulusan pertama). Urutan soal dan opsi jawaban diacak oleh server setiap sesi dimulai.

Pada mode ini berlaku sistem 5 Hearts. Nyawa selalu kembali penuh (`5`) di awal sesi, dan jika habis di tengah jalan, siswa mengulang dari awal level tersebut.

### Tipe soal

Untuk menghindari kesalahan ketik pada layar kecil ponsel, soal isian bebas (*fill in the blank*) dan kanvas menulis interaktif tidak disertakan di MVP. Seluruh kuis menggunakan tiga tipe soal berbasis ketuk: pilihan ganda (`multiple_choice`), benar/salah (`true_false`), dan Cocokkan Kata (`matching`).

Pada soal Cocokkan Kata, siswa mengetuk dua kartu berpasangan dan server langsung memeriksa hasilnya secara *real-time*. Khusus di Menu Latihan, salah memasangkan kartu pada satu nomor soal hanya mengurangi maksimal 1 Heart.

## Gamifikasi

Progres belajar dicatat melalui XP, level (kebutuhan naik level mengikuti rumus `100 + (L - 1) × 50` XP), dan streak harian berdasarkan tanggal kalender WITA (`Asia/Makassar`). Mengulang sesi atau level yang sudah pernah lulus tetap memberi bonus flat `+5 XP` dan menjaga streak harian tetap aktif.

Siswa juga dapat mengerjakan misi harian statis yang direset setiap hari kalender WITA untuk memperoleh XP dan Kepeng (koin virtual yang tampil di profil). Di sisi antarmuka, animasi reaksi jawaban, progres XP, Kepeng, klaim misi, dan perubahan Hearts ditangani oleh Rive (`@rive-app/react-canvas`).

## Arsitektur dan tech stack

Balingo dibangun sebagai modular monolith dalam satu repositori Next.js (App Router), dengan pemisahan antara antarmuka frontend dan endpoint backend di `/api/...`. Seluruh logika bisnis, seperti pengecekan Cocokkan Kata, pengurangan Hearts, perhitungan XP, Kepeng, dan streak WITA, diproses di server dalam transaksi database. Endpoint pengiriman jawaban dan klaim hadiah juga memakai `idempotency_key` untuk mencegah transaksi ganda saat koneksi terputus atau tombol ditekan berulang kali.

| Bagian | Teknologi | Peran |
| :--- | :--- | :--- |
| Framework | Next.js (App Router), React, TypeScript | Aplikasi web responsif dan REST API Routes (`/api/...`) |
| UI dan styling | Tailwind CSS, `shadcn/ui` | Komponen antarmuka ramah layar sentuh (target ketuk minimal `44×44px`) |
| Animasi dan state | Rive (`@rive-app/react-canvas`), Zustand | Animasi gamifikasi dan state UI sementara |
| Validasi | Zod | Validasi payload API dan skema data seed |
| Database dan ORM | Supabase PostgreSQL, Drizzle ORM | Pengelolaan 14 tabel canonical dan transaksi SQL *type-safe* |
| Aset statis | Next.js `public/` | Penyimpanan SVG aksara, gambar panduan tulis, dan file `.riv` |
| Pengujian dan hosting | Vitest, Playwright, Vercel | Unit test logika bisnis, pengujian E2E, dan deployment |

## Status proyek

Saat ini Balingo masih berada pada tahap pengembangan MVP. Fitur seperti latihan menulis interaktif dengan kanvas tracing, Pengangge Suara dan audio pelafalan, toko Kepeng, lencana (*achievement*), serta portal admin sengaja ditunda ke fase setelah MVP.

## Kontak

- Website: `[tambahkan-url-jika-sudah-ada]`
- Email: `[tambahkan-email-kontak]`
