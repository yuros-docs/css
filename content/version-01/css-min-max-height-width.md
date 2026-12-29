---
date: 2026-12-27 20:32:00 +0700
title: css-min-max-height-width
group: css
sorts: 14
terms: markup language
owner: Anggita Nur Azzahra
description: Dokumentasi batas minimum dan maksimum tinggi dan lebar di CSS
---
 
## General
 
`min-width`, `max-width`, `min-height`, dan `max-height` dipakai buat memberi batas paling kecil dan paling besar pada ukuran elemen, supaya tampilannya tetap enak di berbagai ukuran layar.
 
Gampangnya, `max` itu batas atas dan `min` itu batas bawah. Elemen boleh membesar atau mengecil, asal tidak melewati batas tersebut.
 
`max-width` mencegah elemen lebih lebar dari batas yang ditentukan. Ini berguna waktu jendela browser lebih kecil dari elemen, karena `width` biasa bisa memunculkan *scrollbar* ke samping, sedangkan `max-width` membuat elemen ikut mengecil.
 
## Attribute
 
| Properti | Kegunaan | Nilai bawaan |
|---|---|---|
| `min-width` | Lebar paling kecil | `auto` |
| `max-width` | Lebar paling besar | `none` |
| `min-height` | Tinggi paling kecil | `auto` |
| `max-height` | Tinggi paling besar | `none` |
 
Nilainya bisa berupa panjang (`px`, `cm`) atau persen (`%`).
 
## Example
 
### Code snippet 1
 
Kalau layar lebih sempit dari 500px, `.div1` ikut mengecil, sedangkan `.div2` tetap 500px.
 
```css
.div1 {
  max-width: 500px;
  background-color: powderblue;
}
 
.div2 {
  width: 500px;
  background-color: powderblue;
}
```
 
### Code snippet 2
 
Lebarnya penuh, tapi tidak lebih dari 900px.
 
```css
div {
  width: 100%;
  max-width: 900px;
  background-color: powderblue;
}
```
 
### Code snippet 3
 
Membatasi lebar paling kecil dan paling besar.
 
```css
div {
  min-width: 200px;
  max-width: 600px;
}
```
 
### Code snippet 4
 
Membatasi tinggi. Isi yang kelebihan bisa digulir.
 
```css
div {
  min-height: 100px;
  max-height: 300px;
  overflow: auto;
}
```
 
### Code snippet 5
 
Gambar tidak keluar dari pembungkusnya.
 
```css
img {
  max-width: 100%;
  height: auto;
}
```
 
## Security and Privacy
 
Properti ukuran tidak mengolah data pengguna. Elemen yang disembunyikan dengan ukuran `0` isinya masih bisa dilihat dari kode halaman, jadi itu bukan cara mengamankan informasi.
 
## Technical Summary
 
Kalau `width` lebih besar dari `max-width`, yang dipakai `max-width`. Kalau `min-width` lebih besar dari `max-width`, yang menang `min-width`. Aturan yang sama berlaku untuk tinggi.
 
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
 
- W3Schools. (n.d.). *CSS min/max height and width*. https://www.w3schools.com/css/css_height_width_min_max.asp
 
