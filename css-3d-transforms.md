---
date: 2026-12-24T09:00:00+07:00
title: CSS 3D Transforms
group: CSS
sorts: 5
terms: programing
owner: Selly Chandra Kirana
description: Catatan dan 5 contoh kode CSS 3D Transforms (3D Transforms, Perspective, Card Flip, Cube, Carousel).
---

## General

CSS 3D Transforms dipakai buat ngatur posisi dan putaran elemen di ruang tiga dimensi (sumbu X, Y, dan Z). Kalau 2D cuma main di bidang datar, 3D bikin elemen kelihatan punya kedalaman.

Materi ini ngebahas lima topik: dasar 3D Transforms, efek kedalaman pakai Perspective, kartu bolak-balik (Card Flip), kubus 3D (Cube), sama Carousel 3D.

## Attribute

Properti yang sering dipakai:
- `transform` : buat ngasih fungsi 3D kayak `rotateX()`, `rotateY()`, `rotateZ()`, dan `translateZ()`.
- `transform-origin` : nentuin titik pusat putaran elemen.
- `transform-style` : ngatur elemen anak biar tetap di ruang 3D (`preserve-3d`) atau datar (`flat`).
- `perspective` : ngatur jarak pandang dari layar ke elemen biar efek 3D-nya kelihatan.
- `perspective-origin` : ngatur sudut pandang efek perspektif.
- `backface-visibility` : nyembunyiin sisi belakang elemen pas lagi diputar (`hidden` atau `visible`).

## Example

### code snipet 1

Dasar **3D Transforms** buat muter elemen pas di-hover.

```css
.box {
  width: 150px;
  height: 150px;
  background: teal;
  transition: transform 0.5s;
}

.box:hover {
  transform: rotateX(45deg) rotateY(45deg);
}
```

### code snipet 2

Pakai **Perspective** di elemen pembungkus biar efek miringnya punya kedalaman.

```css
.container {
  perspective: 600px;
  perspective-origin: center;
}

.card {
  width: 150px;
  height: 150px;
  background: coral;
  transform: rotateY(40deg);
}
```

### code snipet 3

Efek **Card Flip** buat balik kartu pas kursor diarahkan.

```css
.flip-card {
  width: 200px;
  height: 120px;
  perspective: 800px;
}

.flip-inner {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s;
}

.flip-card:hover .flip-inner {
  transform: rotateY(180deg);
}

.flip-front, .flip-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
}

.flip-back {
  transform: rotateY(180deg);
}
```

### code snipet 4

Susunan 6 sisi buat bikin **Cube** 3D.

```css
.scene {
  width: 200px;
  height: 200px;
  perspective: 600px;
}

.cube {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transform: rotateX(-20deg) rotateY(30deg);
}

.face {
  position: absolute;
  width: 200px;
  height: 200px;
  opacity: 0.8;
}

.front  { transform: translateZ(100px); }
.back   { transform: rotateY(180deg) translateZ(100px); }
.right  { transform: rotateY(90deg) translateZ(100px); }
.left   { transform: rotateY(-90deg) translateZ(100px); }
.top    { transform: rotateX(90deg) translateZ(100px); }
.bottom { transform: rotateX(-90deg) translateZ(100px); }
```

### code snipet 5

Dasar **Carousel** 3D isi 4 panel yang melingkar tiap 90 derajat.

```css
.carousel-scene {
  width: 200px;
  height: 140px;
  perspective: 800px;
}

.carousel {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 1s;
}

.item {
  position: absolute;
  width: 180px;
  height: 120px;
}

.item:nth-child(1) { transform: rotateY(0deg) translateZ(180px); }
.item:nth-child(2) { transform: rotateY(90deg) translateZ(180px); }
.item:nth-child(3) { transform: rotateY(180deg) translateZ(180px); }
.item:nth-child(4) { transform: rotateY(270deg) translateZ(180px); }
```

## Security and Privacy

CSS 3D Transforms cuma ngurusin tampilan di browser, nggak nyimpan data dan nggak ngirim apa-apa ke server. 

## Technical Summary

- Main di tiga sumbu: **X** (horizontal), **Y** (vertikal), dan **Z** (maju-mundur/kedalaman).
- Makin kecil angka `perspective`, efek 3D-nya makin dramatis. Makin besar angkanya, makin kelihatan datar.
- Buat bentuk kayak Card Flip, Cube, dan Carousel, parent wajib dikasih `transform-style: preserve-3d` biar elemen di dalamnya nggak gepeng.
- `backface-visibility: hidden` berguna banget biar sisi belakang kartu nggak tembus pas diputar.

## Spesifications

- Standar: CSS Transforms Module Level 2 (W3C).
- Fungsi utama: `rotateX()`, `rotateY()`, `rotateZ()`, `rotate3d()`, `translateZ()`, `translate3d()`, `scale3d()`, `perspective()`, `matrix3d()`.
- Properti pendukung: `transform`, `transform-origin`, `transform-style`, `perspective`, `perspective-origin`, `backface-visibility`.

## Compability

| Browser | Dukungan |
| :--- | :--- |
| Chrome | 36+ |
| Edge | 12+ |
| Firefox | 16+ |
| Safari | 15.4+ |
| Opera | 23+ |
| Chrome for Android | Didukung |
| Safari on iOS | Didukung |

## Reference

- W3Schools. (n.d.). *CSS 3D Transforms*. https://www.w3schools.com/css/css3_3dtransforms.asp
- W3Schools. (n.d.). *CSS 3D Transforms Perspective*. https://www.w3schools.com/css/css3_3dtransforms_perspective.asp
- W3Schools. (n.d.). *CSS 3D Transforms Card Flip*. https://www.w3schools.com/css/css3_3dtransforms_cardflip.asp
- W3Schools. (n.d.). *CSS 3D Transforms Cube*. https://www.w3schools.com/css/css3_3dtransforms_cube.asp
- W3Schools. (n.d.). *CSS 3D Transforms Carousel*. https://www.w3schools.com/css/css3_3dtransforms_carousel.asp
- Mozilla Developer Network (MDN). (2026). *perspective - CSS*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/perspective
- Mozilla Developer Network (MDN). (2026). *transform-style - CSS*. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform-style
