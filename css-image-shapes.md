---
date: 2026-12-27T09:00:00+07:00
title: "CSS Image Shapes"
group: "CSS Advanced"
sorts: 1
terms: "programing"
owner: Laras Kinnanthi Annanto
description: "Membentuk gambar menjadi limgkaran, elips, dan poligon dengan CSS"
---

## General
Dengan CSS, dapat mudah memotong gambar menjadi bentuk lingkaran, elips, dan poligon.
**clip-path dan circle()**
Proporti `clip-path` digunakan untuk emmotong elemen menjadi bentuk dasar.
Fungsi `circle()` membuat lingkaran dengan radius dan posisi.
Memotong gambar menjadi lingkaran dengan radius 50%:
```css
img {
  clip-path: circle(50%);
}
```
kita juga bisa menentukan titik tengah lingkaran, berupa nilai panjang, persentase atau kata seperti `ledt`, `right`, `top`, dan `bottom`Nilai bawaannya center
```css
img {
  clip-path: circle(50% at right);
}
```
**shape-outside dan circle()**
Properti `shape-outside` digunakan untuk menentukan bentuk pembungkus konten inline, misalnya teks yang mengalir disekitar gambar. Disini gambar dipotong lingkaran text 40%.
```css
img {
  float: left;
  clip-path: circle(40%);
  shape-outside: circle(45%);
}
```
**`clip-path` dan ellipse()**
Fungsi `ellips()` membuat elips dengan dua radius, yaitu x dan y
```css
img {
  clip-path: ellipse(50% 35%);
}
```
Titik tengah elips juga bisa di atur, sama dengan lingkaran
```css
`img` {
  clip-path: ellipse(50% 35% at right);
}
```
**Shape_outs dan ellipse()**
```css
img {
  float: left;
  clip-path: ellipse(40% 50%);
  shape-outside: ellipse(45% 50%);
}
```
**polygon()**
Fungsi `polygon()` membuat poligon dari beberaoa titik. Tiap titik adalah pasangan koordinat x dan y, berupa nilai panjang atau persentase. `0 0` adalah pojok kiri atas dan `100% 100%` adalah pojok kanan bawah. Fungsi ini dipakai pada `clip-path` dan 'shape_outside`.
```css
img {
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
}
```

## Attribute
- `clip-path`	
- `circle()`
- `ellipse()`
- `polygon()`

## Example
lingkaran
###  code snipet 1
```css
img {
  clip-path: circle(40%);
}
```
###  code snipet 2
lingkaran dikiri
```css
img {
  clip-path: circle(50% at left);
}
```
###  code snipet 3
elips
```css
img {   
  clip-path: ellipse(40% 30%);
}
```
###  code snipet 4
belah ketupat
```css 
img {
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%
}
```
###  code snipet 5
teks mengikuti lingkaran
```css
img {
  float: left;
  clip-path: circle (40%);
  shape_outside :circle (45%);
}
```
## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Bentuk dasar CSS dipakai pada `clip-path`, `shape-outside`, dan `offset_path`. Dukungan beberapa bagiannya bisa berbeda antar kamar.

## Reference
- ref 1 : W3Schools. (n.d.), *CSS image shape** https://www.w3schools.com/css/css3_image_shapes.asp.
- ref 2 : MDN Web Docs. (n.d.) *`<basic-shape>` CSS type*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/basic-shape.com
