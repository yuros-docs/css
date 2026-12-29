---
date: 2026-12-28T09:00:00+07:00
title: "CSS Making SVG"
group: "CSS Advanced"
sorts: 8
terms: "markup language"
owner: Laras Kinanthi Annanto
description: "Menggunakan elemen SVG mask untuk membentuk gambar"
---

## General
Elemen SVG `<mask>` bisa digunakan untuk memberi mask pada gambar. Disini memakai  `<mask>` untuk membuat beberapa bentuk lapisan mask.

**Mask Lingkaran**
Elemen SVG `<circle>` digunakan untuk membuat lingkaran.
```html
<svg width="600" height="400" xmlns="http://www.w3.org/2000/svg">
  <mask id="svgmask1">
    <circle r="150" cx="200" cy="200" fill="#ffffff" />
  </mask>
  <image xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="img_5terre.jpg" mask="url(#svgmask1)"></image>
</svg>
```
**Mask Elips**
Elemen SVG `<ellips>` digunakan untuk membuat elips.
```html
<svg width="600" height="400" xmlns="http://www.w3.org/2000/svg">
  <mask id="svgmask1">
    <ellipse cx="220" cy="150" rx="200" ry="100" fill="#ffffff" />
  </mask>
  <image xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="img_5terre.jpg" mask="url(#svgmask1)"></image>
</svg>
```
**Mask Segitiga**
Elemen SVG `<polygon>` digunakan untuk membuat yang memiliki minimal tiga sisi
```html
<svg width="600" height="400" xmlns="http://www.w3.org/2000/svg">
  <mask id="svgmask1">
    <polygon fill="#ffffff" points="200 0, 400 400, 0 400"></polygon>
  </mask>
  <image xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="img_5terre.jpg" mask="url(#svgmask1)"></image>
</svg>
```
**Mask Bintang**
`<polygon>` bisa dipakai untuk membuat berbentuk bintang.
```html
<svg width="600" height="400" xmlns="http://www.w3.org/2000/svg">
  <mask id="svgmask1">
    <polygon fill="#ffffff" points="100,10 40,198 190,78 10,78 160,198"></polygon>
  </mask>
  <image xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="img_5terre.jpg" mask="url(#svgmask1)"></image>
</svg>
```
**Mask Beberapa Lingkaran**
Terdapat tiga lingkaran dengan posisi x dan y yang berbeda.
```html
<svg width="600" height="400" xmlns="http://www.w3.org/2000/svg">
  <mask id="svgmask1">
    <circle fill="#ffffff" cx="75" cy="75" r="75"></circle>
    <circle fill="#ffffff" cx="80" cy="260" r="75"></circle>
    <circle fill="#ffffff" cx="270" cy="160" r="75"></circle>
  </mask>
  <image xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="img_5terre.jpg" mask="url(#svgmask1)"></image>
</svg>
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
lingkaran
```html
<circle cx="200" cy="200" r="100" fill="ffffff" />
```
###  code snipet 2
elips
```html
<ellipse cx="200" cy="200" r="150" ry="80" fill="ffffff" />
```
###  code snipet 3
segitiga
```html
<polygon points="200 0, 400 400, 0 400" fill="ffffff" />
```
###  code snipet 4
bintang
```html
<polygon points="100,10 40,198 190, 78 10,78 160,198" fill="ffffff" />
```
###  code snipet 5
```html
<circle cx="100" cy="100" r="75" fill="ffffff" />
```
## Security and Privacy
Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Masking ini pakai SVG, sehingga digunakan dalam elemen `<sbg>` di halaman HTML.

## Reference
- ref 1 : W3Schools. (n.d.). *CSS SVG mask layers*. https://www.w3schools.com/css/css3_masking_svg.asp
- ref 2 : MDN Web Docs. (n.d.). *mask-image CSS property*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/mask-image


