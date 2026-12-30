---
date: 2026-12-28T09:00:00+07:00
title: "css object fit"
group: "css"
sorts: 75
terms: "styling"
owner: laras Kinanthi Annanto
description: "mengatur cara gambar atau video menyesuaikan ukuran wadah"
---

## General
Properti CSS digunakan untuk menentukan bagaimana sebuah <img> atau <video> diubbah ukurannya agar sesuai dengan wadahnya.
Propperti ini dapata bernilai:
- fill, nilai default. Rasio aspek tidak dipertahankan, gambar diregangkan atau dipadatkan agar mengisi wadah.
- cover, rasio aspekdipertahankan dan seluruh gambar masuk ke wadah berlebih dipotong
- contain,  rasio aspek dipertahankan dan seluruh gambar masuk ke wadah tanpa dipotong, sehingga bisa ada ruang kosong
- none, ukuran gambar tidak berubah
- scale-down, gambar memakai versi terkecil antara none atau contain

**object: fill;**
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
  margin-bottom: 25px;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: fill;
}
```
**object-fit: cover;**
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
  margin-bottom: 25px;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```
*
*object-fit: contain**
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
  margin-bottom: 25px;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
```
**object-fit: none**
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
  margin-bottom: 25px;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: none;
}
```
**object-fit: scale-down**
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
  margin-bottom: 25px;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: scale-down;
}
```
Contoh lain
Misal, ada 2 gambar dan masing-masing isi lebarnya 50% jendela browser dan 100% tinggi kontainer. Tanpa object-fit, rasio aspek gammbar akan rusak. Tanpa object-fit: cover;, rasio aspek gambar dilestarikan.

## Attribute
`object-fit`: menentukan cara `<img>` atau `<video>` diubah ukurannya agar sesuai wadah
`object position`: menentukan posisi `<img>` atau `<video>` dalam kotak kontennya dengan koordinat x/y

## Example
###  code snipet 1
fill
```css
img {
  width: 200px;
  height: 200px;
  object-fill: fill;
}
```
###  code snipet 2
cover
```css
img {
  width: 200px;
  height: 200px;
  object-fit: cover;
}
```
###  code snipet 3
contain
```css
img {
  width: 200px
  height: 200px
  object-fit contain;
}
```
###  code snipet 4
none
```css
img {
  width: 200px;
  height: 200px;
  object-fit: none;
}
```
###  code snipet 5
scale-down
```css
img {
  width: 200px;
  height: 200p;
  object-fit: scale-down;
}
```

## Security and Privacy
-

## Technical Summary
-

## Spesifications
-

## Compatibility
| Browser | Didukung mulai versi |
| --- | ---|
| Chrome | 32 |
| Edge | 79 |
| FireFox | 36 |
| Safari | 10 |
| Opera | 19 |

## Reference
- ref 1: W3Schools. (n.d.). *CSS object-fit property*. https://www.w3schools.com/css/css3_object-fit.asp
- MDN Web Docs. (n.d.). object-fit. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit


