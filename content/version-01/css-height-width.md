---
date: 2026-12-27 20:05:00 +0700
title: css-height-width
group: css
sorts: 14
terms: markup language
owner: Anggita Nur Azzahra
description: Dokumentasi properti height dan width di CSS
---
 
## General
 
jadi `height` dan `width` dipakai buat mengatur tinggi dan lebar elemen. Ukuran ini cuma untuk area isi (*content*), belum termasuk `padding`, `border`, dan `margin`.
 
Bayangkan elemen itu kotak. Bagian paling dalam adalah isi, dikelilingi `padding`, lalu `border`, dan paling luar `margin`. Secara bawaan, `width` dan `height` cuma mengukur bagian isinya.
 
Nilainya bisa `auto` (bawaan), ukuran panjang seperti `px` atau `cm`, persentase dari elemen pembungkus, `initial`, atau `inherit`. Misalnya `height: 200px` dan `width: 50%` membuat elemen setinggi 200 piksel dan selebar setengah pembungkusnya.
 
## Attribute
 
`height` mengatur tinggi, `width` mengatur lebar. Nilai bawaannya `auto`.
 
| Nilai | Arti |
|---|---|
| `auto` | Browser yang menghitung |
| Panjang (`px`, `em`, `cm`) | Ukuran tertentu |
| `%` | Persentase dari elemen pembungkus |
| `initial` | Kembali ke nilai bawaan |
| `inherit` | Mengikuti elemen induk |
 
## Example
 
### Code snippet 1
 
Tinggi dalam `px`, lebar dalam persen.
 
```css
div {
  height: 200px;
  width: 50%;
  background-color: powderblue;
}
```
 
### Code snippet 2
 
Tinggi dan lebar tetap.
 
```css
div {
  height: 100px;
  width: 500px;
  background-color: powderblue;
}
```
 
### Code snippet 3
 
Lebar penuh mengikuti pembungkusnya.
 
```css
div {
  height: 70px;
  width: 100%;
  background-color: powderblue;
}
```
 
### Code snippet 4
 
Mengatur ukuran gambar pakai persen.
 
```css
img {
  width: 50%;
  height: auto;
}
```
 
### Code snippet 5
 
`padding` dan `border` ikut dihitung dalam ukuran.
 
```css
div {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 2px solid black;
}
```
 
## Security and Privacy
 
jadi Properti ukuran tidak mengolah data pengguna. Elemen yang disembunyikan dengan ukuran `0` isinya masih bisa dilihat dari kode halaman, jadi itu bukan cara mengamankan informasi.
 
## Technical Summary
 
Tinggi dalam persen biasanya baru berfungsi kalau tinggi elemen induknya sudah ditentukan. Dengan `box-sizing: border-box`, `padding` dan `border` masuk ke dalam ukuran, tapi `margin` tetap di luar.
 
## Specifications
 
Aturannya ada di CSS Box Sizing Module yang dikelola W3C.
 
## Compatibility
 
| Browser | Mendukung | Catatan |
|---|---|---|
| Chrome | Ya | Properti dasar didukung |
| Edge | Ya | Properti dasar didukung |
| Firefox | Ya | Properti dasar didukung |
| Safari | Ya | Properti dasar didukung |
| Opera | Ya | Properti dasar didukung |
 
## Reference
 
- W3Schools. (n.d.). *CSS height and width*. https://www.w3schools.com/css/css_dimension.asp
 
