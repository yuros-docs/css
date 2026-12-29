---
date: 2026-12-27T09:00:00+07:00
title: "CSS object-position"
group: "CSS Advanced"
sorts: 5
terms: "programming"
owner: Laras Kinanthi Annanto
description: "Mengatur posisi gambar atau video dalam wadahnya"
---

## General
Properti CSS digunakaan bersama dengan properti untuk menentukan bagaimana <IMG> atau <video> diposisi dengan koordinat x/y dalam wadahnya.
Nilai pertama mengontrol sumbu x, nilai kedua mengontrol sumbu y. Nilainya berupa string (kiri, temgah, kanan), atau angka (dalam px atau %). Nilai negatif juga diperbolahkan.

**Menggunakan object-position**
Kalau bagian gambar yang tampil bukan bagian yang kita inginkan, posisinya bisa diatur dengan `object-position`. 
dalam contoh dibawah ini, diposisikan agar gedung tua berada di tengah:
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 80% 100%;
}
```
contoh berikut diposisikan agar berada ditengah:
```css
.image-container {
  width: 200px;
  height: 300px;
  border: 1px solid black;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 15% 100%;
}
```

## Attribute
- `object-fit`
- `object-position`
## Example
###  code snipet 1
tengah
```css 
img { 
  width: 200px;
  height: 200px;
  object-fit: cover;
  object-position: left;
}
```
###  code snipet 2
kiri
```css
img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  object-position: left;
}
```
###  code snipet 3
kanan
```css 
img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  object-position: right;
}
```
###  code snipet 4
```css
img{ 
  width: 200px;
  height: 200px;
  object-fit: cover;
  object-position: 80% 100%;
}
```
###  code snipet 5
pixel
```css
img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  object-position: 20px 0px;
}
```

## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
`object-position` gunakan pada elemen seperti `<img>` dan `<video>`, biasanya bersama `object-fit`.

## Reference
- ref 1 : W3Schooles. (n.d.). *CSS object-position property*. https://www.w3schools.com/css/css3_object-position.asp
- ref 2 : MDN Web Docs. (n.d.). *object-position*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-position
