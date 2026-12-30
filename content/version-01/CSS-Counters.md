---
date: 2026-12-24T09:00:00+07:00
title: "CSS Counters"
group: "CSS"
sorts: 1
terms: "styling"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh CSS counters untuk penomoran otomatis"
---

## General
Counter adalah variabel yang dikelola CSS menggunakan `counter-reset`, `counter-increment`, dan fungsi `counter()` untuk penomoran otomatis elemen HTML.

## Attribute
- `counter-reset`
- `counter-increment`
- `counter(nama, gaya)`
- `::before` / `::after` dengan `content`

## Example
###  code snipet 1
```
css
body { counter-reset: bab; }
h2::before {
  counter-increment: bab;
  content: "Bab " counter(bab) ": ";
}
```
###  code snipet 2
```
h3::before {
  counter-increment: subbab;
  content: counter(subbab, upper-roman) ". ";
}
```
###  code snipet 3
```
.daftar { counter-reset: nomor 9; }
.daftar p::before {
  counter-increment: nomor;
  content: counter(nomor) ". ";
}
```
###  code snipet 4
```
h2 { counter-reset: section; counter-increment: chapter; }
h3::before {
  counter-increment: section;
  content: counter(chapter) "." counter(section) " ";
}
```
###  code snipet 5
```
.langkah { counter-reset: step; }
.langkah li::before {
  counter-increment: step;
  content: "Langkah " counter(step) " - ";
}
```
## Security and Privacy
Pastikan nilai content pada pseudo-element tidak menampilkan data sensitif atau atribut yang belum tersanitasi.

## Technical Summary
Perhitungan counter dilakukan saat fase layout/rendering browser sehingga sinkron dengan urutan elemen di DOM.

## Spesifications
- Bahasa: CSS3
- Target: Browser & Print Stylesheets

## Compability
| Fitur / Properti | Chrome / Edge | Firefox | Safari | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| `counter-reset` | Didukung | Didukung | Didukung | Standar CSS |
| `counter-increment` | Didukung | Didukung | Didukung | Standar CSS |
| `counter()` | Didukung | Didukung | Didukung | Mendukung gaya list |

## Reference
CSS Counters. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_counters.asp
