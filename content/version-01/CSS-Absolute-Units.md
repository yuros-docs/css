---
date: 2026-12-24T09:00:00+07:00
title: "CSS Absolute Units"
group: "CSS"
sorts: 4
terms: "styling"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh satuan absolut CSS (px, pt, cm, mm, in)"
---

## General
Satuan *absolute* (`px`, `pt`, `cm`, `mm`, `in`) memiliki ukuran tetap dan paling sesuai digunakan ketika media keluaran sudah diketahui, seperti dokumen cetak.

## Attribute
- `px` (piksel referensi layar)
- `pt` (poin, `1pt = 1/72in`)
- `cm`, `mm`, `in` (satuan fisik)

## Example
###  code snipet 1
```
.box-px { width: 300px; height: 150px; }
```
###  code snipet 2
```
@media print {
  p { font-size: 12pt; }
}
```
###  code snipet 3
```
.kertas-a4 { width: 21cm; height: 29.7cm; }
```
###  code snipet 4
```
.label-mm { width: 100mm; height: 50mm; }
```
###  code snipet 5
```
.margin-in { margin: 0.5in; }
```
## Security and Privacy
Tidak berkaitan langsung dengan keamanan data; hindari mengunci ukuran teks kecil secara kaku pada tampilan mobile demi aksesibilitas.

## Technical Summary
Pada layar, `px` bertindak sebagai satuan referensi yang dinormalisasi oleh device pixel ratio browser.

## Spesifications
- Bahasa: CSS3
- Satuan: `px`, `pt`, `cm`, `mm`, `in`

## Compability
| Satuan | Chrome / Edge | Firefox | Safari | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| `px` | Didukung | Didukung | Didukung | Paling umum di layar |
| `pt` | Didukung | Didukung | Didukung | Umum di `@media print` |
| `cm` / `mm` / `in` | Didukung | Didukung | Didukung | Akurasi fisik bergantung kalibrasi |

## Reference
CSS Absolute Units. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_units_absolute.asp
