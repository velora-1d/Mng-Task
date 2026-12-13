# Preview verification — Velora-TaskFlow

Date: 2026-12-14. Status: **CAPTURED**. Source revision: `a365c8ba4e24278597d4fb12c78a0ceddd89b44e`.

## Bahasa Indonesia

Preview ini diambil dari aplikasi lokal melalui browser. Logo README menggunakan file pemilik yang disalin identik. Screenshot login lama tetap menjadi bukti historis dan tidak dihitung sebagai preview utama. Pengujian ini tidak memperbarui status QA/legal seluruh produk.

## English

These previews were captured from the running local application. README logos retain the owner-provided bytes. The previous login screenshot is historical evidence and is not counted as a main-feature preview. This work does not revalidate the full product QA or legal status.

## Screens / Tampilan

| Route | Screenshot | HTTP | Dimensions |
|---|---|---|---|
| `/dashboard` | [PNG](assets/overview.png) | 200 | 1600×1000 |
| `/tasks?view=kanban` | [PNG](assets/feature-main.png) | 200 | 1600×1000 |
| `/users` | [PNG](assets/feature-result.png) | 200 | 1600×1000 |

## Evidence and limitations / Bukti dan batas pengujian

- Historical migrations omit scheduling columns; the sandbox was aligned with the declared schema. Report generation was attempted and failed with SQL syntax near $1T23. The third preview uses the real user-management screen; reports are not verified.

Checksums, viewport and source revision: [preview-verification.json](preview-verification.json). No passwords, session cookies or database credentials are included.
No push, deployment, ZIP regeneration or owner license/pricing approval was performed.
