---
date: 2026-12-24T09:00:00+07:00
title: "CSS Dropdowns"
group: 3C
sorts: 1
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Menu yang muncul saat ditunjuk"
---

## General
Dropdown adalah konten tersembunyi yang muncul saat pemicunya ditunjuk atau diklik.

## Attribute
- position: relative: acuan posisi pada pembungkus
- position: absolute: menaruh isi di bawah tombol
- display: none / block: sembunyi atau tampil
- :hover: aktif saat ditunjuk
- z-index: isi tampil di atas elemen lain
- min-width: lebar minimum isi

## Example

###  Warna tombol
tombol warna hijau
```
.tombol { background: #04AA6D; color: white; padding: 12px; border: none; }
```

### Bayangan
menu terlihat seperti kartu
```
.isi { box-shadow: 0 8px 16px rgba(0,0,0,0.2); }
```

### Hover pada link
```
.isi a:hover { background: #ddd; }
```

###  Tombol berubah saat terbuka
```
.dropdown:hover .tombol { background: #333; color: white; }
```

### Sudut melengkung
```
.isi { border-radius: 8px; overflow: hidden; }
```

## Security and Privacy
Isi dropdown yang disembunyikan tetap ada di HTML dan bisa dilihat siapa saja. Jangan menaruh data rahasia di sana.

## Technical Summary
Pembungkus menjadi acuan posisi, lalu :hover mengubah display isi dari none menjadi block.

## Spesifications
CSS dikembangkan dengan standar W3C dalam bentuk modul-modul terpisah.

## Compability

| Fitur | Dukungan |
|-------|----------|
| Posisi dan display | didukung semua browser moderrn |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). CSS dropdowns. https://www.w3schools.com/css/css_dropdowns.asp
