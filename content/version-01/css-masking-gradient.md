---
date: 2026-12-28T09:00:00+07:00
title: "CSS Making Gradients"
group: "CSS Advanced"
sorts: 1
terms: "stylesheet language"
owner: Laras Kinanthi Annanto
description: "Menggunakan CSS gradient sebagai lapisan mask"
---

## General
CSS gradient bisa digunakan sebagai gambar lapisan mask.
Disini memakai mask liniear gradient pada gambar. Gradasinya berjalan dari atas (hitam)ke bawah (transparan):
```css
.mask1 {
  -webkit-mask-image: linear-gradient(black, transparent);
  mask-image: linear-gradient(black, transparent);
}
```
Linear gradient juga bisa dipakai dengan teks sebagai lapisan mask:
```css
.mask1 {
  max-width: 600px;
  height: 400px;
  background: url(img_5terre.jpg) no-repeat;
  -webkit-mask-image: linear-gradient(black, transparent);
  mask-image: linear-gradient (black, transparent);
}
```

**Lapisan mask radial gradient: Lingkaran**
Radial gradient berbentuk lingkaran dipakai sebagai lapisan mask:
```css
.mask2 {
  -webkit-mask-image: radial-gradient(circle, black 50%, rgba(0, 0, 0, 0.5) 50%);
  mask-image: radial-gradient(circle, black 50%, rgba(0, 0, 0, 0.5) 50%);
}
```

**Lapisan mask radial gradient: Elips**
```css
.mask3 {
  -webkit-mask-image: radial-gradient(ellipse, black 50%, rgba(0, 0, 0, 0.5) 50%);
  mask-image: radial-gradient(ellipse, black 50%, rgba(0, 0, 0, 0.5) 50%);
}
```

**Lapisan mask conic gradient**
Conic gradient dipakai sebagai lapisan mask:
```css
.mask3 {
  -webkit-mask-image: conic-gradient(black 0deg, transparent 360deg);
  mask-image: conic-gradient(black 0deg, transparent 360deg);
}
```

## Attribute9
- `mask-clip`
- `mask-compositr`
- `mask-image`
- `mask-mode`
- `mask-origin`
- `mask-position`
- `mask-repeat`
- `mask-size`
- `mask-type`
    
## Example
###  code snipet 1
linear gradient
```css
img { 
  mask-image: linear-gradient(black, trasnparent);
}
```
###  code snipet 2
linear gradient ke kanan
```css
img {
  mask-image: linear-gradient(to light, black, transparent);
}
```
###  code snipet 3
lingkaran
```css
img {
  mask-image: radial-gradient(circle, black50%, transparent 50%);
}
```
###  code snipet 4
elips
```css
img {
  mask-image: radial-gradient(ellipse, black 50%, transparent 50%);
}
```
###  code snipet 5
color gradient
```css
img { 
  mask-image: conic-gradient(black 0deg, transparent 360deg);
}
```
## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Contoh dalam W3Schools ada kode `webkit-mask-image disamping` `mask-image` itu untuk browser berbasis WebKit.

## Reference
- ref 1 : W3Schools. (n.d.). *CSS gradient mask layers*. https://www.w3schools.com/css/css3_masking_gradients.asp
- ref 2: MDN Web Docs. (n.d.). *mask-image CSS property*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/mask-image


