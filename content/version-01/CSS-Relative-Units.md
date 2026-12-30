---
date: 2026-12-24T09:00:00+07:00
title: "CSS Relative Units"
group: "CSS"
sorts: 5
terms: "styling"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh satuan relatif CSS (em, rem, %, vw, vh)"
---

## General
Satuan *relative* (`em`, `rem`, `%`, `vw`, `vh`) bergantung pada ukuran elemen lain (seperti root atau induk) atau ukuran *viewport*.

## Attribute
- `rem` (relatif terhadap root `html`)
- `em` (relatif terhadap elemen induk / konteks)
- `%` (persentase kontainer)
- `vw`, `vh` (persentase lebar/tinggi *viewport*)

## Example
###  code snipet 1
```
html { font-size: 16px; }
h1 { font-size: 2.5rem; /* 40px */ }
```
###  code snipet 2
```
.card { font-size: 16px; padding: 1.5em; /* 24px */ }
```
###  code snipet 3
```
.hero { width: 100vw; height: 100vh; }
```
###  code snipet 4
```
.container { width: 90%; margin: 0 auto; }
```
###  code snipet 5
```
.badge { font-size: 0.875rem; padding: 0.25em 0.75em; }
```
## Security and Privacy
Satuan relatif mendukung preferensi aksesibilitas pengguna (seperti pembesaran huruf di browser) tanpa memengaruhi keamanan data.

## Technical Summary
`rem` mencegah efek penggandaan (compound scaling) pada komponen bersarang dibanding `em`.

## Spesifications
- Bahasa: CSS3
- Satuan: `rem`, `em`, `%`, `vw`, `vh`

## Compability
| Satuan | Chrome / Edge | Firefox | Safari | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| `rem` & `em` | Didukung | Didukung | Didukung | Direkomendasikan untuk tipografi |
| `%` | Didukung | Didukung | Didukung | Mengacu pada blok penampung |
| `vw` & `vh` | Didukung | Didukung | Didukung | Perhatikan bar UI pada mobile |

## Reference
CSS Relative Units. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_units_relative.asp
