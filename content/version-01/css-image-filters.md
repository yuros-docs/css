---
date: 2026-12-27T09:00:00+07:00
title: "css image filters"
group: "css advanced"
sorts: 73
terms: "styling"
owner: Laras Kinanthi Annanto
description: "memberi efek visual pada gambar dengan elemen filter di CSS "
---

## General
Properti CSS `filter` digunakan untuk menambahkan efek visual (misalnya blur atau saturasi) pada elemen.

Fungsi **blur()**
memberikan efek buram. makin besar nilainya, makin buram. Kalau nilainya tidak ada/diisi, di pakai 0 maka tidak ada efek.
```css
#img1 {
  filter: blur(2px);
}

#img2 {
  filter: blur(6px);
}
```
Fungsi **brightness()**
Mengatur kecerahan sebuah elemen.
- 100% adalah default, dan mewakili kecerahan asli
- nilai di atas 100% akan memberikan hasil yang lebih cerah
- nilai dibawah 100% memberikan hasil yang lebih gelap
- 0% membuat gambar menjadi hitam sepenuhnya
```css
#img1 {
  filter: brightness(150%);
}

#img2 {
  filter: brightness(50%);
}
```
Fungsi **contrast()**
Mengatur kesesuaian kontras elemen
- 100% default, dan ,ewakili kontras asli
- nilai di atas 100% meningkatkan kontras
- nilai dibawah 100% mengurangi kontras
- 0% membuat gambar menjadi abu-abu sepenuhnya
```css
#img1 {
  filter: contrast(150%);
}

#img2 {
  filter: contrast(50%);
}
```
Fungsi **drop-shadow()**
Filter berlaku efek bayangan jatuh pada gambar
```css
#img1 {
  filter: drop-shadow(8px 8px 10px gray);
}

#img2 {
  filter: drop-shadow(10px 10px 7px lightblue);
}
```
Fungsi **grayscale()**
Mengubah gambar menjadi hitam putih. 100% atau 1 membuat gambar abu-abu penuh, 0% tidak berpengaruh
```css
#img1 {
  filter: grayscale(1);
}

#img2 {
  filter: grayscale(60%);
}

#img3 {
  filter: grayscale(0.4);
}
```
Fungsi **hue-rotate()**
Memutar warna pada gambar. nilainya derajat putaran pada lingkaran warna. nilai positif menaikkan hue, nilai negatif menurunkannya, dan 0deg adalah gambar asli.
```css
#img1 {
  filter: hue-rotate(200deg);
}

#img2 {
  filter: hue-rotate(90deg);
}

#img3 {
  filter: hue-rotate(-90deg);
}
```
Fungsi **invert()**
Membalik warna gambar. 100% atau 1 membalik penuh, 0% pun tidak berpengaruh
```css
#img1 {
  filter: invert(0.3);
}

#img2 {
  filter: invert(70%);
}

#img3 {
  filter: invert(100%);
}
```
Fungsi **opacity()**
Mengatur tranparansi.
- 100% atau 1 tidak berpengaruh
- 50% atau 0.5 membuat elemen transparan 50%
- 0% membuat elmeen transparan penuh
```css
#img1 {
  filter: opacity(80%);
}

#img2 {
  filter: opacity(50%);
}

#img3 {
  filter: opacity(0.2);
}
```
Fungsi **saturate()**
Mengatur saturasi (kepekatan warna).
- 100% atau 1 tidak berpengaruh
- 0% membuat elmen tanpa saturasi
- 200% atau 2 membuat warna sangat pekat
``` css
#img1 {
  filter: saturate(0);
}

#img2 {
  filter: saturate(100%);
}

#img3 {
  filter: saturate(200%);
}
```
Fungsi **sepia()**
Mengubah gambar menjadi warna sepia (warna hangat dan lebih coklat/kuning).
- 0% atau 0 tidak berpengaruh
- 100% atau 1 efek sepia penuh
```css
#img1 {
  filter: sepia(1);
}

#img2 {
  filter: sepia(60%);
}

#img3 {
  filter: sepia(0.4);
}
```

## Attribute
- `blur()`
- `brightness()`
- `contrast()`
- `drop-shadow()`
- `grayscale()`
- `hue-rotate()`
- `invert()`
- `opacity()`
- `saturate()`
- `sepia()`

## Example
###  code snipet 1
blur
```css
img {
  filter: blur(4px);
}
```
###  code snipet 2
brightness
```css
img {
   filter: brightness(150%);
}
```
###  code snipet 3
```css
img { 
  filter: grayscale(100%);
}
```
###  code snipet 4
```css
img { 
  filter: sepia(60%);
}
```
###  code snipet 5
```css
img {
  filtera; opacity(50%);
}
```
## Security and Privacy
Filter css hanya ubah tampilan aja, file gambar aslinya tetep sama. Jadi blur jangan digunakan buat menyembunyikan informasi rahasia.

## Technical Summary
Properti `filter` diberi satu fungsi efek, misal `blur()` atau `sepia()` lalu terapkan ke elmen seperti `<img>`.

## Spesifications
bagian css, nilainya berupa `px`, `%`, angka, atau `deg`, tergantung fungsi.

## Compability
| Browser | Dukungan `filter` |
| --- | --- | 
| Chrome | Didukung |
| Edge | Didukung |
| Firefox | Didukung |
| Safari | Didukung |

## Reference
ref 1 : W3Schools. (n.d). *CSS image filter*. https://www.w3schools.com/css/css3_image_filters.asp
ref 2 : MDN Web Docs. (n.d.) *filter CSS property*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/filter
