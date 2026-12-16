# Studi Kasus — PT Nanu Tech Solution

Ringkasan pendekatan dan hasil pada tiga jenis institusi. Nama institusi klien
yang bersifat privat tidak disebutkan; angka hasil tidak diklaim tanpa pengukuran.

---

## 1. Sistem Akademik Kampus (SIAKAD)

**Jenis klien:** Perguruan tinggi di Indonesia timur (sistem internal, repositori privat).

**Masalah:** Data mahasiswa, KRS, kelas, dan nilai dikelola dalam berkas
terpisah dengan pembagian hak akses yang belum terstruktur, sehingga
pelaporan dan pengembangan modul baru selalu memakan waktu.

**Solusi yang dibangun:**

- Modul data induk mahasiswa, dosen, dan program studi
- KRS dan pengelolaan kelas dengan aturan terpusat di backend
- Hak akses berbasis peran (Admin, Prodi/Fakultas, Dosen, Mahasiswa)
- Struktur database dan kode yang modular agar modul baru (keuangan, aset,
  akreditasi) dapat ditambahkan tanpa membongkar sistem inti

**Teknologi:** Laravel, Livewire, Filament, Tailwind CSS, MySQL.

**Catatan:** Repositori sistem asli tidak dipublikasikan demi keamanan data
institusi. Gambaran arsitektur dan modulnya tersedia di
[showcase `siakad-demo`](https://github.com/nanutechsolution/siakad-demo).

---

## 2. Klinik — Antrean dan Kunjungan Pasien

**Jenis klien:** Klinik/fasilitas kesehatan skala kecil (sistem publik sebagai demo).

**Masalah:** Antrean pasien manual rawan ricuh, dan catatan kunjungan sulit
ditelusuri kembali saat dibutuhkan untuk laporan.

**Solusi:** [KlinikKu](https://github.com/nanutechsolution/klinikku) —
loket antrean digital dan catatan kunjungan pasien dalam satu aplikasi
ringan yang berjalan dengan PHP + SQLite tanpa perlu server basis data
terpisah. Dapat dicoba langsung dari repositorinya dengan akun demo.

**Teknologi:** PHP 8.4 native (MVC ringkas), PDO + SQLite, pengujian smoke
test HTTP otomatis.

---

## 3. Yayasan — Keuangan, Donatur, dan Pekerja Lapangan

**Klien:** Yayasan Marta Peduli Sumba ([Marta Care System](https://github.com/nanutechsolution/marta-care-system)).

**Masalah:** Pencatatan keuangan, data mitra/donatur, dan laporan kegiatan
lapangan tersebar di banyak tempat dan rentan inkonsistensi.

**Solusi:**

- Akuntansi double-entry untuk laporan keuangan yang dapat diaudit
- Portal mitra dan donatur
- Aplikasi PWA offline-first untuk tim lapangan di area tanpa sinyal stabil
- Website publik yayasan dalam satu sistem yang sama

**Teknologi:** Laravel 13, Filament 5, Livewire, Tailwind CSS, PWA.

---

## Ingin dibuatkan untuk institusi Anda?

- WhatsApp: +62 877-5012-4895
- Email: ranusate151126@gmail.com
- Website: [nanutechsolution.com](https://nanutechsolution.com)
