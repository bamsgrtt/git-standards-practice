# Contributing Guide

Panduan standar penggunaan Git dan alur kerja kolaborasi tim pada pengembangan perangkat lunak.

## Branch Convention
Format: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
| :--- | :--- | :--- |
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat production | `hotfix/payment-down` |
| `refactor/` | Refactoring kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Pengujian (unit/integration test) | `test/checkout-flow` |
| `chore/` | Maintenance / konfigurasi | `chore/update-deps` |

**Aturan Penamaan Branch:**
- Gunakan huruf kecil semua (*lowercase*).
- Gunakan tanda hubung (`-`), dilarang menggunakan spasi atau *underscore*.
- Sertakan nomor tiket/issue apabila tersedia.
- Panjang maksimal 50 karakter.

## Commit Convention
Format: `<type>(<scope>): <subject>`

**Type yang Diizinkan:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Contoh Benar:**
```text
feat(auth): add JWT refresh token
fix(cart): correct total when discount applied
docs(readme): update installation steps
```
