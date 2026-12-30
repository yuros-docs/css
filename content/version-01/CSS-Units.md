---
date: 2026-12-24T09:00:00+07:00
title: "CSS Units"
group: "CSS"
sorts: 3
terms: "styling"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan satuan ukuran CSS"
---

## General
CSS memiliki berbagai satuan panjang untuk mengatur ukuran elemen, jarak, dan tipografi, yang terbagi menjadi satuan absolut (tetap) dan relatif (bergantung pada konteks).

## Attribute
- Satuan panjang (`length`)
- Satuan absolut (`px`, `pt`, `cm`, `mm`, `in`)
- Satuan relatif (`em`, `rem`, `%`, `vw`, `vh`)

## Example
###  code snipet 1
```
.box { width: 240px; height: 120px; }
```
###  code snipet 2
```
.panel { width: 80%; max-width: 960px; }
```
###  code snipet 3
```
.heading { font-size: 2rem; margin-bottom: 1em; }
```
###  code snipet 4
```
.banner { min-height: 60vh; width: 100vw; }
```
###  code snipet 5
```
@media print {
  .sheet { width: 21cm; padding: 12pt; }
}
```
## Security and Privacy
Tidak ada dampak langsung pada kerahasiaan data; tetap perhatikan aksesibilitas ukuran teks agar pengguna tidak kesulitan membaca.

## Technical Summary
Pemilihan satuan memengaruhi skalabilitas tata letak, responsivitas layar, serta konsistensi hasil cetak.

## Spesifications
- Bahasa: CSS3
- Target: Web Layout & Print

## Compability
| Kategori Satuan | Chrome / Edge | Firefox | Safari | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| Satuan Absolut | Didukung | Didukung | Didukung | Konsisten di media cetak |
| Satuan Relatif | Didukung | Didukung | Didukung | Mendukung tata letak responsif |
| Kombinasi `clamp()` / `calc()` | Didukung | Didukung | Didukung | Berguna untuk skala dinamis |

## Reference
CSS Units. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_units.asp
