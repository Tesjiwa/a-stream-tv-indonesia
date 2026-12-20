# Changelog — A-Stream TV

Semua pembaruan penting pada rilis publik **A-Stream TV** dicatat di dokumen ini.

## [v1.0.0-beta.9] — 2026-12-20

### Diperbaiki
* **Pemutaran saluran DRM IonTV:** memperbaiki alur tanda tangan sesi untuk endpoint DRM dan menambahkan *auto-refresh* token otomatis ketika server merespons `401`, `403`, atau redirect tidak sah.
* **Kompatibilitas CloudFront (HTTP 403):** memperbarui jalur proxy internal menggunakan negosiasi HTTP/1.1 ALPN dan memastikan `User-Agent` valid agar manifest dan segmen siaran dapat dimuat lancar.
* **Auto-reorder slot cadangan:** memperbaiki query pengurutan prioritas sumber agar fallback multi-slot bekerja tanpa error database.
* **Allowlist host DRM:** menambahkan host layanan lisensi ke daftar izin proxy internal.

### Distribusi
* File: `A-Stream-v1.0.0-beta.9.apk`
* Ukuran: `31.85 MB`
* SHA-256: `74f5940070c9a4687fe4948f179123ce39d8bc66b7fdff23b50aa8cddb1ab347`
