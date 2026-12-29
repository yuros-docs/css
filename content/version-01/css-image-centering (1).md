---
date: 2026-12-24T09:00:00+07:00
title: "CSS Image Centering"
group: "CSS"
sorts: 1
terms: "markup language"
owner: Laras Kinanthi Annanto
description: "Cara memusatkan gambar ditengah dengan CSS"
---

## General
Dengan CSS, dapat membuat gambar berada di tengah dengan beberapa cara. Gambar diletakkan ditengah secara horizontal, vertikal, atau keduanya.

### Pusatkan gambar secara horizontal
untuk tampilan gambar terpusat secara horizontal, daoat menggunakan `margin: auto;` atau `display: flex;`.

1. Menggunakan margin: otomatis
Salah satu cara memusatkan gambar secara horizontal pada halaman dengan menggunakan `margin: auto`.
Karena elemen <img> secara default adalah elmen inline (tidak berpengaruh pada elemen inline). Karena itu, gambar diubah menjadi elemen block dengan `display: block`. Dan juga mengatur `width` yang kebih kecil dari lebar halaman.
```css
img {
  display: block;
  margin: auto;
  width: 50%;
}
```
2. Menggunakan display: flex
Memusatkan gambar secara horizontal di halaman menggunakan `display: flex`. Masukkan elemen <img> ke dalam wadah <div>.
Tambahkan CSS ke kontainer div:
- `display: flex`
- `justify-content: center` (memusatkan gambar secara horizontal dalam wadah div)

Lalu atur `width` lebar gambar harus lebih kecil dari lebar halaman.
```css
div {
  display: flex;
  justify-content: center;
}

img {
  width: 50%;
}
```
#### Pusat Vertikal dan Horizontal
Untuk membuat gambar di tengah, dapat menggunakan `display: flex;`  atau `display: grid;`.

1. Menggunakan display: flex
Untuk menampilkan gambar yang berada ditengah vertikal dan horizontal dengan flexbox, menggunakan kombinasi;
- `display: flex;`
- `justify-content: center;`, memusatkan gambar secara horizontal dalam kontainer
- `align-items: center;`, musatkan gambar secara vertikal dalam kontainer
- `height: 600px;`, tinggi wadah
disini, memasukkan elemen <img> ke dalam wadah <div>.
```css
div {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 600px;
  border: 1px solid black;
}

img {
  width: 50%;
}
```
2. Menggunakan tampilan: grid
Untuk menampilkan gambar berada di tengah vertikal dan horizontal dengan grid, menggunakan kombinasi dari:
- `display: gris;`
- `place-items: center;`, musatkan gambar secara horizontal dan vertikal dalam wadah
- `height: 600px`, tinggi wadah
```css
div {
 display: grid;
  place-items: center;
  height: 600px;
  border: 1px solid black;
}

img {
  width: 50%;
}
```

## Attribute
- `margin : auto`
- `display: block`
- `display: flex`
- `display: grid`
- `justify-content`
- `align-items`
- `place-items`

## Example
###  code snipet 1
margin auto
```css
img {
  display: block;
  margin: auto;
  width: 40%;
}
```
###  code snipet 2
flex horizontal
```css
dic { 
  display: flex;
  justify-content: center;
}

img {
  width: 30%;
}
```
###  code snipet 3
flex tengah banget
```css
dix { 
  display: flex;
  justify-content: center;
  align-items: center;
  height: 400px;
}

img {
  width: 50%;
}
```
###  code snipet 4
grid
```css
dic {
  display: grid;
  place-time: center;
  height: 400px;
}

img {
  width: 50%;
}
```
###  code snipet 5
tengah dengan bingkai
```css
img { 
  display: block;
  margin: auto;
  width: 50%;
  border: 2px solid black;
}
```
## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
cara ini memakai CSS, jadi bisa digunakan pada halaman HTML di browser modern.

## Reference
- ref 1 : W3Schools. (n.d.) *CSS centering images*. https://www.w3schools.com/css/css3_image_center.asp



