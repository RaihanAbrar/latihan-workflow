# Contributing Guide

## 1. Branch Convention

Format nama branch:

`<type>/<short-description>`

| Type | Kegunaan | Contoh |
|---|---|---|
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat production | `hotfix/payment-down` |
| `refactor/` | Refactor kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Pengujian | `test/checkout-flow` |
| `chore/` | Maintenance | `chore/update-deps` |

### Aturan Branch
- Gunakan huruf kecil semua.
- Gunakan tanda hubung (`-`), bukan spasi atau underscore.
- Sertakan nomor tiket jika tersedia.
- Maksimal 50 karakter.

## 2. Commit Convention

Format commit:

`<type>(<scope>): <subject>`

### Jenis Commit
`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

### Contoh Commit yang Benar
- `feat(auth): add JWT refresh token`
- `fix(cart): correct total when discount applied`
- `docs(readme): update installation steps`

### Aturan Commit
- Subject menggunakan huruf kecil.
- Gunakan kalimat perintah (imperative mood).
- Tidak menggunakan titik di akhir subject.
- Maksimal 50 karakter untuk subject.
- Pisahkan body dari subject dengan satu baris kosong.
- Gunakan referensi issue, misalnya `Closes #123`.

## 3. Pull Request

- Judul PR mengikuti format commit message.
- Ukuran PR kurang dari 400 baris perubahan.
- Wajib mendapatkan minimal satu persetujuan reviewer.
- Semua pemeriksaan CI wajib berhasil.
- Gunakan metode Squash and Merge.

## 4. Code Review

Gunakan label komentar berikut:
- `blocking:` — perubahan wajib diperbaiki sebelum merge.
- `nit:` — saran perbaikan kecil yang bersifat opsional.
- `question:` — pertanyaan yang membutuhkan klarifikasi.
- `praise:` — apresiasi terhadap kode yang dibuat.

## 5. Workflow Git

1. Perbarui branch utama dengan `git checkout main` dan `git pull`.
2. Buat branch fitur menggunakan `git checkout -b feature/xxx`.
3. Kerjakan fitur dan buat commit secara teratur.
4. Push branch menggunakan `git push -u origin feature/xxx`.
5. Buat Pull Request di GitHub.
6. Tunggu proses review dan pemeriksaan CI.
7. Gabungkan perubahan menggunakan Squash Merge.
8. Hapus branch setelah berhasil di-merge.

## 6. Hal yang Dilarang

- Melakukan push langsung ke branch `main`.
- Menggunakan pesan commit yang tidak jelas seperti `wip`, `test`, atau `asdf`.
- Mengunggah file `.env`, folder `node_modules/`, atau credentials.
- Melakukan rebase pada branch yang sudah di-push dan sedang digunakan anggota lain.

## 7. Teknologi Proyek

Repository ini menggunakan Git dan GitHub sebagai sistem pengelolaan versi serta kolaborasi pengembangan perangkat lunak. Dokumentasi ini menjadi pedoman bagi seluruh anggota tim agar proses pengembangan berjalan konsisten dan terstruktur.