# UTS PPL - Ando Dicky Pratama (24312008)

Repositori ini dibuat untuk memenuhi tugas UTS mata kuliah PPL dengan materi **Manajemen Repositori GitHub, Issue, Label, serta Commit & Push**.

## Identitas

| Keterangan | Isi |
|---|---|
| Nama | Ando Dicky Pratama |
| NIM | 24312008 |
| Kelas | [PPL IF 23 A] |
| Dosen Pengampu |  Reflan Nuari, M.Kom. |

## Deskripsi Proyek

Proyek ini merupakan latihan pengelolaan repositori GitHub untuk UTS PPL, meliputi pembuatan Issue, pemberian label, serta commit dan push.

## Tujuan

1. Memahami cara membuat dan mengelola repositori GitHub.
2. Menggunakan Issue untuk mencatat tugas, bug, dan usulan fitur.
3. Menggunakan Label untuk mengelompokkan Issue.
4. Menyimpan dan mengunggah perubahan dengan commit dan push.

## Manajemen Repositori

Repositori adalah tempat penyimpanan file proyek beserta riwayat perubahannya.

- **Repositori lokal:** salinan proyek di komputer.
- **Repositori remote:** salinan proyek di GitHub.
- **Branch utama:** `main`

## Issue

Issue digunakan untuk mencatat dan memantau pekerjaan dalam proyek. Rencana Issue:

| No | Judul Issue | Label |
|---|---|---|
| 1 | Membuat dokumentasi README | `documentation` |
| 2 | Menambahkan fitur [nama fitur] | `enhancement` |
| 3 | Memperbaiki kesalahan pada [bagian] | `bug` |

## Label

| Label | Kegunaan |
|---|---|
| `bug` | Ada kesalahan yang perlu diperbaiki |
| `documentation` | Pekerjaan terkait dokumentasi |
| `enhancement` | Fitur baru atau peningkatan |
| `question` | Pertanyaan atau hal yang perlu diperjelas |

## Commit & Push

- **Commit:** menyimpan catatan perubahan pada repositori.
- **Push:** mengirim commit dari repositori lokal ke GitHub. Jika commit dibuat lewat website GitHub, perubahan langsung tersimpan di GitHub sehingga tidak perlu push terpisah.

Alur kerja lewat website GitHub:

1. Buat, unggah, atau edit file di halaman repositori.
2. Tulis pesan commit.
3. Klik **Commit changes**.

Contoh pesan commit:

- `docs: menambahkan README`
- `feat: menambahkan halaman login`
- `fix: memperbaiki validasi form`

Untuk menutup Issue secara otomatis, tulis `Closes #nomor` pada pesan commit, misalnya `docs: melengkapi README, Closes #1`.
