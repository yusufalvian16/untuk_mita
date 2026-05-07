# Product Requirements Document
## Website — Untuk Mita

> Sebuah halaman web personal berisi ucapan sayang, apresiasi, dan permintaan maaf yang tulus — disajikan seperti video/slideshow fullscreen

| | |
|---|---|
| **Versi** | 2.0 |
| **Status** | Draft |
| **Tanggal** | Mei 2026 |
| **Tone** | Hangat, manis, tulus — bukan terlalu intens |

---

## 1. Ringkasan Proyek

| Field | Detail |
|---|---|
| Nama Proyek | Website Personal — Untuk Mita |
| Tujuan | Membuat halaman web yang menyampaikan perasaan tulus kepada Mita secara personal dan berkesan |
| Format | Single-page website fullscreen slideshow (HTML/CSS/JS) — tanpa scroll, navigasi lewat klik sembarang |
| Penerima | Mita (dikirim lewat link) |
| Tone | Hangat, manis, tulus — bukan terlalu intens karena belum resmi pacaran |
| Akses | Link langsung, tidak perlu login |
| Target Device | Mobile-first (kemungkinan dibuka dari HP) |

### Latar Belakang

Pembuat ingin menyampaikan perasaan kepada Mita yang belum resmi menjadi pasangan. Dibanding pesan teks biasa, sebuah website personal terasa lebih berkesan, menunjukkan usaha yang nyata, dan bisa dikunjungi kembali kapan saja.

Website akan berisi ucapan sayang yang soft, beberapa hal yang diapresiasi dari Mita, kata-kata bermakna, dan ucapan maaf di akhir agar Mita tidak merasa tertekan.

---

## 2. Tujuan & Sasaran

### Tujuan Utama
- Menyampaikan perasaan dengan cara yang kreatif, tulus, dan tidak menekan
- Membuat Mita merasa dihargai dan diperhatikan secara personal
- Website terasa seperti menonton video/story — immersive dan berkesan
- Mengakhiri dengan ucapan maaf dan foto bersama agar suasana tetap nyaman

### Yang BUKAN Tujuan
- Bukan untuk memaksa keputusan atau meminta jawaban segera
- Bukan website yang terasa seperti deklarasi cinta intens ala pasangan resmi
- Bukan untuk disebarluaskan ke publik — privat dan personal

---

## 3. Pengguna

### Primary User — Mita
- Mengakses website melalui link yang dikirim (WA / DM)
- Membuka di HP (portrait mode)
- Mengalami website seperti menonton video/story — klik untuk lanjut
- Tidak perlu interaksi teknis — cukup klik/tap di mana saja untuk lanjut ke slide berikutnya

### Secondary User — Pembuat
- Mengedit konten teks sesuai kebutuhan (nama, kalimat personal)
- Menyediakan file `image.png` (foto bersama) untuk slide terakhir
- Deploy atau hosting website sebelum link dikirim ke Mita

---

## 4. Fitur & Struktur Halaman

Arsitektur: **Fullscreen slideshow** — setiap "slide" mengisi seluruh layar. Tidak ada scroll. User klik/tap di mana saja untuk berpindah ke slide berikutnya. Transisi halus antar slide seperti menonton video.

| No. | Nama Slide | Deskripsi | Background | Komponen Utama |
|---|---|---|---|---|
| 1 | Opening | Tampilan pertama. Nama Mita besar di tengah, sub-teks pembuka. | Unsplash — bunga soft/pastel blur | Nama besar, tagline, hint "tap untuk lanjut" |
| 2 | Ucapan Pembuka | Kutipan besar yang menyampaikan inti perasaan — soft dan puitis. | Unsplash — langit senja/golden hour | Quote besar, highlight kata kunci |
| 3 | Hal Kecil Tentang Mita | Tiga kalimat apresiasi spesifik, ditampilkan sebagai list sederhana (bukan kartu terpisah). | Unsplash — dedaunan hijau lembut | List 3 kalimat dengan emoji, muncul bertahap |
| 4 | Kata-Kata | Kumpulan kata sifat yang menggambarkan Mita — muncul satu per satu. | Unsplash — bokeh lights / fairy lights | Tag/pill kata yang muncul bertahap |
| 5 | Surat Kecil | Paragraf personal, seperti surat pendek yang tulus. | Unsplash — kertas/tekstur vintage warm | Font italic, nuansa intim |
| 6 | Ucapan Maaf | Penutup lembut — minta maaf jika tiba-tiba, tidak menekan. | Unsplash — bunga sakura / cherry blossom | Teks hangat, emoji bunga |
| 7 | Foto Kita | Slide terakhir — foto bersama (image.png) dengan kalimat penutup. | `image.png` (foto bersama) | Foto fullscreen/centered, kalimat penutup, ikon hati |

### Mekanisme Navigasi
- **Klik/tap di mana saja** pada layar untuk lanjut ke slide berikutnya
- Tidak ada tombol back — pengalaman linear seperti video/story
- Tidak ada scroll — setiap slide fullscreen 100vh
- Transisi antar slide: fade atau slide-up yang halus (durasi ~0.6s)
- Slide terakhir (foto) tidak bisa di-klik lagi — menjadi ending

### Fitur Visual
- Background setiap slide menggunakan foto dari Unsplash (sesuai tema/mood)
- Overlay gelap semi-transparan di atas background agar teks tetap terbaca
- Teks muncul dengan animasi fade-in saat slide aktif
- Hint "tap di mana saja" di slide pertama (hilang setelah klik pertama)
- Progress indicator subtle (dot/bar kecil) di bagian bawah layar

---

## 5. Panduan Desain

### Palet Warna

| Peran | Hex | Keterangan |
|---|---|---|
| Overlay | `rgba(61, 44, 44, 0.5)` | Overlay gelap di atas background foto |
| Aksen Utama | `#C4846B` | Terracotta / rose gold |
| Teks Utama | `#FFFFFF` | Putih (di atas overlay gelap) |
| Teks Sekunder | `rgba(255,255,255,0.75)` | Putih transparan |
| Progress Dot Active | `#C4846B` | Terracotta |
| Progress Dot Inactive | `rgba(255,255,255,0.4)` | Putih transparan |

### Tipografi

| Peran | Font |
|---|---|
| Display / Judul | Cormorant Garamond — serif tipis elegan (Google Fonts) |
| Body / Teks | DM Sans — sans-serif ringan dan modern |
| Ukuran Nama Hero | `clamp(56px, 15vw, 100px)` — responsif |
| Body Text | 16–18px, line-height 1.7 |
| Quote Text | `clamp(1.3rem, 4vw, 2rem)` |

### Mood & Estetika
- Referensi: Instagram story, cinematic slideshow, lyric video
- Setiap slide terasa seperti frame dari film — fullscreen, immersive
- Background foto dari Unsplash memberikan depth dan emosi
- Overlay gelap memastikan teks selalu terbaca
- Animasi halus dan lambat — tidak ada yang terlalu flashy
- Pengalaman seperti menonton, bukan membaca website

---

## 6. Spesifikasi Teknis

### Stack Teknologi

| Komponen | Detail |
|---|---|
| Bahasa | HTML, CSS, JavaScript (vanilla — tidak butuh framework) |
| Font | Google Fonts (Cormorant Garamond + DM Sans) |
| Background Images | Unsplash (direct URL atau download) |
| Animasi | CSS animation + JavaScript untuk transisi slide |
| Navigasi | Event listener click/tap pada document |
| Output File | Folder kecil: `index.html` + `image.png` |

### Sumber Background (Unsplash)
- Gunakan URL langsung dari Unsplash Source API: `https://images.unsplash.com/photo-{id}?w=1080&q=80`
- Pilih foto yang sesuai mood: bunga, langit, cahaya, alam, bokeh
- Resolusi: optimized untuk mobile (width 1080px)
- Foto di-load sebagai CSS background-image dengan `cover`

### Performa & Kompatibilitas
- Mobile-first: tampilan optimal di layar 375–430px lebar (portrait)
- Fullscreen: setiap slide 100vw × 100vh
- Responsive: tetap rapi di desktop / tablet
- Load time: preload gambar slide berikutnya untuk transisi mulus
- Kompatibel: Chrome, Safari, Firefox versi modern
- Tidak ada scroll — `overflow: hidden` pada body

---

## 7. Panduan Konten

### Hal yang Harus Dikustomisasi Pembuat
- **Kartu "Hal Kecil"** — isi dengan 3 hal spesifik yang nyata dan personal
- **Kata-kata deskriptif** — tambah atau ganti sesuai karakter Mita yang dikenal
- **Isi surat kecil** — tambahkan detail personal agar tidak terasa generik
- **Ucapan maaf** — sesuaikan kalimat dengan gaya bicara pembuat sendiri
- **image.png** — sediakan foto bersama untuk slide terakhir

### Tone Writing
- Gunakan bahasa sehari-hari yang natural — bukan formal, bukan terlalu puitis berlebihan
- Hindari kalimat yang terdengar "minta jawaban" atau mendesak
- Boleh pakai emoji tapi secukupnya — satu dua di tempat yang pas
- Kalimat pendek lebih kuat daripada kalimat panjang yang bertele-tele
- Setiap slide hanya berisi sedikit teks — biar terasa ringan dan cinematic

---

## 8. Scope & Batasan

### Dalam Scope (MVP)
- Fullscreen slideshow dengan 7 slide
- Navigasi klik/tap sembarang untuk lanjut
- Background foto dari Unsplash per slide
- Desain mobile-first yang responsif
- Animasi transisi halus antar slide
- Teks fade-in saat slide aktif
- Progress indicator (dots)
- Slide terakhir menampilkan `image.png` (foto bersama)

### Di Luar Scope
- Musik / audio background (autoplay diblokir browser mobile)
- Database atau backend
- Fitur komentar atau balasan dari Mita
- Scroll-based navigation
- Tombol back / navigasi non-linear
- Video file embedding

---

## 9. Timeline Pengerjaan

| Tahap | Aktivitas |
|---|---|
| 1 — Konten | Tulis semua teks final: kalimat per slide, surat, maaf |
| 2 — Aset | Pilih foto Unsplash per slide, siapkan image.png |
| 3 — Struktur | Buat kerangka HTML semua slide |
| 4 — Desain | Implementasi CSS: fullscreen layout, overlay, tipografi |
| 5 — Interaksi | JavaScript: navigasi klik, transisi, animasi teks |
| 6 — Review | Cek di HP: tone, keterbacaan, timing transisi |
| 7 — Deploy | Upload ke Netlify / GitHub Pages, dapatkan link |
| 8 — Kirim | Kirim link ke Mita dengan pesan singkat 🌸 |

---

## 10. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| Konten terlalu generik | Pastikan ada minimal 2–3 detail spesifik tentang Mita yang nyata |
| Tone terlalu intens | Hindari kata "cinta", "sayang banget" — fokus pada apresiasi |
| Gambar Unsplash lambat load | Preload gambar slide berikutnya, gunakan ukuran optimized |
| Link tidak bisa dibuka | Tes di berbagai browser HP sebelum dikirim |
| Mita merasa tidak nyaman | Ucapan maaf di akhir sudah mengantisipasi — tidak ada tekanan |
| image.png tidak muncul | Pastikan file ada di folder yang sama dengan index.html |
| User bingung cara navigasi | Hint "tap di mana saja" di slide pertama |

---

## 11. Kriteria Keberhasilan

- [ ] Website berhasil dibuka di HP tanpa error
- [ ] Semua slide tampil fullscreen dengan background foto
- [ ] Navigasi klik/tap berfungsi lancar di mobile
- [ ] Transisi antar slide terasa halus dan cinematic
- [ ] Tone terasa hangat dan tulus — bukan awkward atau berlebihan
- [ ] Konten memiliki minimal 2 detail spesifik tentang Mita
- [ ] Slide terakhir menampilkan foto bersama (image.png)
- [ ] Ucapan maaf di akhir terasa tulus dan tidak menekan
- [ ] Mita tersenyum saat membaca 🌷
- [ ] Hubungan tetap baik apapun reaksinya

---

*Semoga keberanian ini berbuah hal yang indah. Untuk Mita. 🌸*
