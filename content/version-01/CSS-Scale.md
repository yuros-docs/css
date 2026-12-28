---
date: 2026-12-29
title: "CSS: Scale"
group: "CCS 2D Transforms"
sorts: 65
terms: "programing"
owner: "Shalwa Hilma"
description: "Fungsi scale(), scaleX(), dan scaleY() untuk mengubah ukuran elemen menggunakan CSS."
---
## General

Fungsi `scale()` digunakan untuk memperbesar atau memperkecil ukuran elemen. Nilai pertama digunakan untuk mengatur lebar, sedangkan nilai kedua digunakan untuk mengatur tinggi. Nilai 1 menunjukkan ukuran asli elemen.
Nilai di antara 0 dan 1 akan memperkecil elemen. Selain `scale()`, terdapat fungsi `scaleX()` untuk mengubah lebar elemen saja dan `scaleY()` untuk mengubah tinggi elemen saja.

## Attribute

| Fungsi atau properti | Penjelasan |
|---|---|
| `transform` | Menerapkan transformasi pada elemen. |
| `scale(x, y)` | Mengubah lebar dan tinggi elemen. |
| `scaleX(n)` | Hanya mengubah lebar elemen. |
| `scaleY(n)` | Hanya mengubah tinggi elemen. |

## Example

### code snipet 1

Memperbesar lebar elemen menjadi dua kali dan tinggi menjadi 1,5 kali ukuran asli.

```css
div {
  transform: scale(2, 1.5);
}
```

### code snipet 2

Memperkecil lebar dan tinggi elemen menjadi setengah ukuran asli.

```css
div {
  transform: scale(0.5, 0.5);
}
```

### code snipet 3

Mengubah lebar elemen menjadi dua kali ukuran asli menggunakan `scaleX()`.

```css
div {
  transform: scaleX(2);
}
```

### code snipet 4

Mengubah lebar elemen menjadi setengah ukuran asli menggunakan `scaleX()`.

```css
div {
  transform: scaleX(0.5);
}
```

### code snipet 5

Mengubah tinggi elemen menggunakan `scaleY()`. Nilai 2 membuat tinggi menjadi dua kali, sedangkan nilai 0.5 membuat tinggi menjadi setengah ukuran asli.

```css
div {
  transform: scaleY(2);
}

div {
  transform: scaleY(0.5);
}
```

## Technical Summary

Melalui properti `transform` fungsi materi diterapkan dan menjelaskan penggunaan fungsi transformasi CSS

## Reference

- W3Schools. (n.d.). *CSS 2D transforms scale*. https://www.w3schools.com/css/css3_2dtransforms_scale.asp

