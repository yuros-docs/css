---
date: 2026-12-28T09:00:00+07:00
title: "CSS Masking PNG"
group: "CSS Advanced"
sorts: 6
terms: "markup language"
owner: Laras Kinanthi Annanto
description: "Menyembunyikan sebagian elemen dengan gambar PNG sebagai mask"
---

## General
CSS masking membuat lapisan masker untuk diletakkan di atas elemen guna menyembunyikan sebagian atau sepenuhnya bagaian dari elemen tersebut.
Properti CSS `mask-image` nentukan gambar lapisan mask. Gambar mask bisa berupa PNG, gambar SVG, CSS gradient, atau elmen SVG.

**Gambar PNG sebagai lapisan mask**
untuk memakai gambar PNG sebagai lapisan mask, gunakan nilai url() untuk dimasuukan ke dalam mask gambar lapisan.
Gambar mask harus ada area transparan atau semi transparan. hitam menunjukkan transparansi penuh
```css
.mask1 {
  -webkit-mask-image: url(w3logo.png);
  mask-image: url(w3logo.png);
  mask-repeat: no-repeat;
}
```
`mask-image` tentukan gambar digunakan sebagai lapisan mask untuk sebuah elemen.
`mask-repeat` menentukan apakah gambar topeng bisa diulang. Nilai `no-repeat` menunjukkan bahwa gambar masker tidak akan diulang.

**Mengulang gambar mask**
kalau `mask-repeat` tidak ditulis, gambar mask akan diulang seluruh gambar
```css
.mask1 {
  -webkit-mask-image: url(w3logo.png);
  mask-image: url(w3logo.png);
}
```
**Mengatur posisi gambar mask**
`mask-position` mengatur posisi awal gambar mask, secara bawaan, mask diletakkan di pojok kiri atas elemen, lalu diulang secara vertikal dan horizontal. 
```css
.mask1 {
  -webkit-mask-image: url(w3logo.png);
  mask-image: url(w3logo.png);
  mask-repeat: no-repeat;
  mask-position: center;
}
```
## Attribute
- `mask-clip`
- `mask-composite`	
- `mask-image`	
- `mask-mode`	
- `mask-origin`	
- `mask-position`	
- `mask-repeat`	
- `mask-size`	
- `mask-type`

## Example
###  code snipet 1
memasanng mask
```css
img {
  mask-image: url(logo-pusaka.png);
}
```
###  code snipet 2
tidak diulang
```css
img { 
  mask-image: url(logo-pusaka.ong)
  mask-repeat: no-repeat;
}
```
###  code snipet 3
ditengah
```css
img {
  mask-image: url(logo-pusaka.png);
  mask-repeat: no-repeat;
  mask-position: center;
}
```
###  code snipet 4
kanan
```css
img {
  mask-image: url(logo-pusaka.png)
  mask-repeat: no-repeat;
  mask-position: right;
}
```
###  code snipet 5
mengatur ukuran
```css
img {
  mask-image: url(logo-pusaka.png)
  mask-repeat: no-repeat;
  mask-size: 50%;
}
```
## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
conroh dalam W3Schools juga menuliskan `-webkit-mask-image` disamping `mask-image` untuk browser berbasis WebKit.


## Reference
- ref 1: W3Schools. (n.d.) *CSS Making*. https://www.w3schools.com/css/css3_masking.asp
- ref 2: MDN Web Docs. (n.d.). *mask-image CSS property*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/mask-image


