# Catatan Belajar: freelance-site

Website jasa pembuatan website untuk UMKM. Dibuat dengan HTML, Tailwind CSS v4 (CLI), dan JavaScript murni tanpa framework. Tujuannya melatih fondasi sebelum pindah ke TypeScript, React, dan Next.js.

## Aturan kerja

- Jalankan `npm run dev` sebelum mulai. Kalau styling tidak berubah setelah disimpan, cek terminal ini dulu.
- Class Tailwind di JavaScript ditulis utuh, misalnya `"rounded-2xl p-6"`. Class yang dirakit dari potongan string tidak terdeteksi.
- Mobile first. Class tanpa awalan untuk HP, `md:` mulai 768px, `lg:` mulai 1024px.
- Elemen yang punya class `hover:` juga diberi `transition`.
- Judul `<h2>` selalu polos. Warna indigo hanya untuk hero, tombol utama, dan lencana.
- Satu `<h1>` per halaman. Urutan section sama dengan urutan navbar. Semua section ada di dalam `<main>`.
- `id` harus unik. Nilai `for`, `aria-controls`, dan `aria-describedby` harus persis sama dengan `id` yang dituju.
- Repo ini publik. Nomor telepon dan data pribadi dianggap bisa dibaca semua orang, termasuk dari riwayat commit.
- Commit kecil dengan satu tujuan, diawali kata kerja seperti "tambah", "perbaiki", atau "rapikan". Cek `git status` sebelum `git add`.
- Sebelum deploy, jalankan `npm run build` lalu commit `css/style.css`. GitHub Pages hanya menyajikan file statis.
- Kalau macet lebih dari 20 menit, catat di sini dan lanjut ke bagian lain.

## Ukuran standar

Section: `scroll-mt-24 px-4 py-16`. Artinya jarak berhenti anchor 96px, jarak samping 16px, jarak atas-bawah 64px.

Kontainer untuk grid kartu (Layanan, Paket, Portofolio): `mx-auto max-w-5xl`.

Kontainer untuk kolom baca (hero, FAQ, Kontak): `mx-auto max-w-3xl`.

Paragraf pengantar: `mx-auto mt-6 max-w-2xl`, 24px di bawah judul. Konten di bawah pengantar diberi `mt-8` (32px).

Jarak antar-kartu: `gap-6` (24px).

Kartu: `rounded-2xl border border-gray-200 bg-white p-6 shadow-sm`. Garis di dalam kartu memakai `border-gray-100`.

Kolom form: `mt-2 block w-full rounded-xl border border-gray-300 px-4 py-2 text-base`. Ukuran teks `text-base` supaya iPhone tidak memperbesar halaman saat kolom disentuh. Jarak antar-field `space-y-6`, dan tiap field dibungkus satu `<div>`.

Tombol utama:

```
rounded-full bg-indigo-600 px-6 py-3 text-sm font-semibold text-white transition
hover:bg-indigo-700 focus-visible:outline-2 focus-visible:outline-offset-2
focus-visible:outline-indigo-600
```

Untuk `<a>` tambah `text-center`. Untuk tombol form tambah `w-full sm:w-auto`.

## Keputusan dan alasannya

- Font Plus Jakarta Sans lewat `@theme` di `input.css`. Latar `gray-50`, teks `gray-900` dan `gray-600`, satu aksen `indigo-600`.
- Kolom form memakai `rounded-xl` dan kartu memakai `rounded-2xl`. Elemen di dalam kartu dibuat lebih kecil sudutnya supaya terbaca sebagai bagian dari kartu.
- Form memakai `novalidate`. Gelembung validasi bawaan browser tidak bisa diatur tampilannya dan tidak memakai `<p>` pesan error yang sudah disiapkan. Atribut `required` tetap dipasang supaya pembaca layar tahu kolom mana yang wajib.
- Field Nomor WhatsApp dipertahankan. Pesan nanti dikirim dari WhatsApp pengunjung, jadi nomornya sebenarnya sudah terlihat. Field ini dipakai untuk latihan validasi format, yaitu mengubah awalan 08 menjadi 62.
- Pencarian, `sort`, dan `reduce` ditunda ke `labs/katalog`. Data portofolio hanya enam item, terlalu sedikit untuk dibutuhkan pengunjung.
- Data portofolio masih dummy. Tautan situs jangan dibagikan ke calon klien sebelum diganti dengan proyek asli.

## Kesalahan yang pernah terjadi

### Tailwind dan CSS

- Styling tidak berubah: `npm run dev` mati. Cek terminal.
- Class tidak berpengaruh: salah ketik seperti `flex-`, `justify center`, atau `md: border`. Tailwind tidak memberi peringatan. Cek lewat Inspect, lihat apakah class itu menghasilkan aturan di panel Styles.
- Tiga kolom terhimpit di HP: `grid-cols-3` tanpa awalan berlaku di semua ukuran layar. Tulis `grid gap-6 lg:grid-cols-3`.

### JavaScript

- Seluruh halaman kosong: satu `querySelector` bernilai `null` menghentikan `app.js`. Baca error paling atas di Console.
- Tombol filter tidak muncul dan tidak ada error: `loadProjects` masih memanggil `renderProjects`, bukan `applyFilter`. Telusuri siapa yang memanggil `renderFilters`.
- Data diambil dan dirender dua kali: `loadServices()` dan `loadProjects()` terpanggil ganda di bawah file. Cari nama fungsinya dengan `Ctrl+F`.
- `allProjects` tetap kosong: ditulis `const allProjects = ...` di dalam fungsi, sehingga membuat variabel baru. Hapus `const` dan isi variabel yang di luar.
- Klik FAQ tidak berpengaruh: `getAttribute` ditulis tanpa `button.` di depannya, dan hasilnya `ReferenceError` di Console.
- FAQ tidak mau menutup: `String(isOpen)` seharusnya `String(!isOpen)`. Telusuri nilainya di tiap klik.

### HTML

- Panel FAQ yang salah terbuka: dua panel memakai `id="faq-1"`. Cari `id="faq-` dengan `Ctrl+F` dan pastikan ada enam yang berbeda.
- Gelembung validasi browser muncul: `novalidate` belum dipasang di `<form>`.

## Pertanyaan pemahaman

Jawab dengan kata-kataku sendiri. Kalau belum bisa, tulis "belum paham".

1. Kenapa ada dua fungsi, `loadProjects` dan `renderProjects`?

   Jawab:

2. Kenapa `allProjects` dibuat dengan `let` di luar fungsi, bukan `const` di dalam `loadProjects`?

   Jawab:

3. Apa yang terjadi kalau `.join("")` dihapus dari `map(...).join("")`?

   Jawab:

4. Kenapa listener tombol filter dipasang di wadah, bukan di tiap tombol?

   Jawab:

5. Apa fungsi `[...new Set(...)]`, dan kenapa `Set` saja belum cukup?

   Jawab:

6. Kenapa `response.ok` tetap dicek padahal sudah ada `try/catch`?

   Jawab:

7. Apa bedanya `String(isOpen)` dan `String(!isOpen)`? Telusuri apa yang terjadi di klik kedua.

   Jawab:

8. Apa beda `<label>` dan `aria-describedby`? Kenapa pesan error yang sudah tidak berlaku harus dikosongkan, bukan hanya diberi `hidden`?

   Jawab:

9. Kenapa `<a>` yang diberi padding vertikal perlu `block`, sedangkan tombol hero tidak?

   Jawab:

10. Kenapa `sort` harus dijalankan pada salinan array?

    Jawab:

## Status

Sudah selesai:

- Navbar, hero, layanan (dirender dari JSON), dan paket
- Portofolio: kartu, lencana teknologi, tautan, dan filter kategori
- FAQ: HTML enam item
- Form kontak: HTML dengan `novalidate`
- Prettier dengan plugin Tailwind aktif

Belum selesai:

- FAQ: uji klik, `Enter`, dan `Spasi` setelah perbaikan bug
- Perapian HTML: pengantar Paket, `<title>`, `meta description`, footer, validator W3C, dan Lighthouse
- JavaScript form kontak: `submit`, validasi, pesan error, dan tautan `wa.me`
- Deploy ke GitHub Pages dan uji dari HP
- Ganti data dummy dengan proyek asli
- `labs/katalog`: pencarian, `sort`, dan `reduce`
- TypeScript, lalu React dengan Vite, lalu Next.js