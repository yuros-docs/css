---
date: 2026-12-24T09:00:00+07:00
title: "CSS Nested Counters"
group: "CSS"
sorts: 2
terms: "styling"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh nested counters untuk penomoran bertingkat"
---

## General
*Nested counters* menggunakan fungsi `counters()` untuk menampilkan nomor bertingkat (seperti `1.1`, `1.2`, `2.1`) pada daftar atau struktur bersarang.

## Attribute
- `counter-reset`
- `counter-increment`
- `counters(nama, pemisah)`
- `list-style-type: none`

## Example
###  code snipet 1
```
ol { counter-reset: item; list-style-type: none; }
li::before {
  counter-increment: item;
  content: counters(item, ".") " ";
}
```
###  code snipet 2
```
.toc ul { counter-reset: lvl; list-style: none; }
.toc li::before {
  counter-increment: lvl;
  content: counters(lvl, "-") " ";
}
```
###  code snipet 3
```
.outline { counter-reset: sec; }
.outline > div::before {
  counter-increment: sec;
  content: counters(sec, ".") ". ";
}
```
###  code snipet 4
```
.bab-list { counter-reset: bab; }
.bab-list .sub { counter-reset: pasal; }
.bab-list .pasal::before {
  counter-increment: pasal;
  content: counters(pasal, ".") " ";
}
```
###  code snipet 5
```
nav.tree ul { counter-reset: node; list-style: none; }
nav.tree li::before {
  counter-increment: node;
  content: counters(node, " / ") " : ";
}
```
## Security and Privacy
Batasi kedalaman struktur nested agar tidak memicu rendering berlebihan pada dokumen besar atau memaparkan hierarki internal yang tidak perlu.

## Technical Summary
Setiap kali `counter-reset` muncul pada scope anak, browser membuat instans counter baru yang digabungkan oleh `counters()`.

## Spesifications
- Bahasa: CSS3
- Target: Daftar & Hierarki Dokumen

## Compability
| Fitur / Properti | Chrome / Edge | Firefox | Safari | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| `counters()` | Didukung | Didukung | Didukung | Standar CSS |
| Pemisah kustom (`"."`, `"-"`) | Didukung | Didukung | Didukung | Diapit tanda kutip |
| Integrasi `::before` | Didukung | Didukung | Didukung | Memerlukan `content` |

## Reference
CSS Nested Counters. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_counters_nested.asp
