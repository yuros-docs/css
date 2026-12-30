---
date: 2026-12-29T07:00:00+07:00
title: CSS Borders
group: CSS
sorts: 11
terms: "styling"
owner: Raihan Ahmad Priyono
description: panduan singkat dan sederhana cara mengatur gaya, lebar, dan warna garis tepi (border) elemen HTML menggunakan CSS
---

## General
Properti CSS Borders digunakan untuk menentukan gaya (style), lebar (width), dan warna (color) garis tepi di sekeliling elemen HTML

Dengan properti ini, dapat memperjelas batas visual suatu elemen seperti kotak, tombol, atau kartu. Juga bisa mengatur garis tepi secara seragam untuk semua sisi atau berbeda untuk setiap sisi (top, right, bottom, left)

## Attribute
border-style: Menentukan jenis garis tepi

border-width: Mengatur ketebalan garis tepi dalam satuan

border-color: Mengatur warna garis tepi menggunakan nama warna, kode HEX, RGB, atau HSL

border-radius: Membuat sudut garis tepi menjadi melengkung (membulat)

border (Shorthand): Penulisan singkat yang menggabungkan width, style, dan color dalam satu baris

## Example
 
###  code snipet 1
Mengatur jenis garis tepi (border-style)
```
p.solid {
  border-style: solid;
}
```
###  code snipet 2
Mengatur ketebalan garis tepi (border-width)
```
p.tebal {
  border-style: solid;
  border-width: 5px;
}
```
###  code snipet 3
Mengatur warna garis tepi (border-color)
```
p.berwarna {
  border-style: solid;
  border-color: red;
}
```
###  code snipet 4
Menggunakan penulisan singkat (shorthand) border
```
p.singkat {
  border: 2px solid blue;
}
```
###  code snipet 5
Membuat sudut garis tepi melengkung (border-radius)
```
p.bulat {
  border: 2px solid green;
  border-radius: 8px;
}
```
## Security and Privacy
Properti CSS border hanya mengatur tampilan visual elemen di sisi klien (browser) dan tidak memproses, menyimpan, maupun mengirim data sensitif pengguna

## Technical Summary
Ketergantungan Properti: Properti border-width dan border-color tidak akan terlihat efeknya jika border-style belum ditentukan

## Spesifications
Bahasa: CSS

Satuan Lebar: px, pt, cm, em, thin, medium, thick

Format Warna: Nama warna standar, HEX (#ff0000), RGB (rgb(255, 0, 0)), HSL (hsl(0, 100%, 50%))

## Compability
| Teknologi | Status Kompabilitas | Keterangan |
| --- | --- | --- |
|HTML | didukung penuh| Dapat diterapkan pada hampir semua elemen HTML (div, p, button, dll.) |
| CSS3 | didukung penuh | Mendukung seluruh properti termasuk border-radius |
| Browser Modern (Chrome, Firefox, Edge, Safari) | didukung penuh | Didukung penuh tanpa perlu vendor prefix |
| Tailwind CSS / Bootstrap | didukung | Menjadi dasar dari kelas utilitas border pada framework CSS |

## Reference
W3Schools. (n.d.). CSS borders. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/css/css_border.asp
