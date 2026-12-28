---
date: 2026-12-27
title: "CSS: Skew dan Matrix"
group: "CSS 2D Transforms"
sorts: 65
terms: "programing"
owner: "Shalwa Hilma"
description: "Fungsi skewX(), skewY(), skew(), dan matrix() untuk memiringkan serta menggabungkan transformasi 2D."
---
## General

Fungsi `skew()` digunakan untuk memiringkan elemen. `skewX()` memiringkan elemen pada sumbu X, sedangkan `skewY()` memiringkan elemen pada sumbu Y. Fungsi `skew()` memiringkan elemen pada sumbu X dan Y sekaligus. Jika nilai kedua pada `skew()` tidak ditulis, nilainya dianggap nol. Dengan demikian, `skew(20deg)` menghasilkan kemiringan yang sama dengan `skewX(20deg)`. Fungsi `matrix()` menggabungkan semua transformasi 2D menjadi satu fungsi. Fungsi ini menerima enam nilai dengan urutan `scaleX`, `skewY`, `skewX`, `scaleY`, `translateX`, dan `translateY`.

Nilai skew pada `matrix()` berupa angka biasa, bukan derajat. Nilai pergeseran juga ditulis tanpa satuan `px`.

## Attribute

| Fungsi atau properti | Penjelasan |
|---|---|
| `transform` | Menerapkan transformasi pada elemen. |
| `skewX(sudut)` | Memiringkan elemen pada sumbu X. |
| `skewY(sudut)` | Memiringkan elemen pada sumbu Y. |
| `skew(x, y)` | Memiringkan elemen pada sumbu X dan Y. |
| `matrix(n, n, n, n, n, n)` | Menggabungkan transformasi 2D menggunakan enam nilai. |

Urutan nilai pada `matrix()`:

| Urutan | Nilai | Tanpa perubahan |
|---|---|---|
| 1 | `scaleX` | 1 |
| 2 | `skewY` | 0 |
| 3 | `skewX` | 0 |
| 4 | `scaleY` | 1 |
| 5 | `translateX` | 0 |
| 6 | `translateY` | 0 |

## Example

### code snipet 1

Memiringkan elemen pada sumbu X sebesar 20 derajat.

```css
div {
  transform: skewX(20deg);
}
```

### code snipet 2

Memiringkan elemen pada sumbu Y sebesar 20 derajat.

```css
div {
  transform: skewY(20deg);
}
```

### code snipet 3

Memiringkan elemen pada sumbu X dan Y sekaligus.

```css
div {
  transform: skew(20deg, 10deg);
}
```

### code snipet 4

Menggunakan satu nilai pada `skew()`. Nilai kedua dianggap nol sehingga hasilnya sama dengan `skewX(20deg)`.

```css
div {
  transform: skew(20deg);
}
```

### code snipet 5

Menggabungkan transformasi 2D menggunakan enam nilai pada `matrix()`.

```css
div {
  transform: matrix(1, -0.3, 0, 1, 0, 0);
}

div {
  transform: matrix(1, 0, 0.5, 1, 20, 10);
}
```
### Contoh: Perbandingan Lima Transformasi

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Contoh CSS 2D Transforms</title>
<style>
  body { font-family: Arial, sans-serif; margin: 24px; }
  .baris { display: flex; flex-wrap: wrap; gap: 48px; }
  .item { width: 150px; text-align: center; }
  .area { height: 150px; display: flex; align-items: center; justify-content: center; }
  .bingkai { width: 80px; height: 80px; border: 2px dashed #888; }
  .kotak { width: 80px; height: 80px; background: #2563eb; opacity: 0.85; }

  .translate { transform: translate(20px, 15px); }
  .rotate    { transform: rotate(20deg); }
  .scale     { transform: scale(1.4, 0.7); }
  .skew      { transform: skew(20deg, 10deg); }
  .matrix    { transform: matrix(1, -0.3, 0, 1, 0, 0); }
</style>
</head>
<body>
  <div class="baris">
    <div class="item"><div class="area"><div class="bingkai"><div class="kotak translate"></div></div></div>translate</div>
    <div class="item"><div class="area"><div class="bingkai"><div class="kotak rotate"></div></div></div>rotate</div>
    <div class="item"><div class="area"><div class="bingkai"><div class="kotak scale"></div></div></div>scale</div>
    <div class="item"><div class="area"><div class="bingkai"><div class="kotak skew"></div></div></div>skew</div>
    <div class="item"><div class="area"><div class="bingkai"><div class="kotak matrix"></div></div></div>matrix</div>
  </div>
</body>
</html>
```

**Penjelasan:**
- `translate(20px, 15px)`: bergeser 20px ke kanan dan 15px ke bawah.
- `rotate(20deg)`: berputar 20 derajat searah jarum jam.
- `scale(1.4, 0.7)`: lebarnya menjadi 1,4 kali dan tingginya menjadi 0,7 kali.
- `skew(20deg, 10deg)`: miring pada sumbu X dan Y.
- `matrix(1, -0.3, 0, 1, 0, 0)`: ukuran tetap, tetapi sisi kanannya miring ke atas karena nilai skewY negatif.

## Security and Privacy

## Technical Summary

Fungsi transformasi diterapkan melalui properti `transform` dan menjelaskan penggunaan fungsi transformasi CSS

## Spesifications

## Compability

Pada sumber W3Schools yang digunakan, tidak terdapat pembahasan khusus mengenai kompatibilitas materi ini terhadap browser atau teknologi lain.

## Reference

- W3Schools. (n.d.). *CSS 2D transforms skew*. https://www.w3schools.com/css/css3_2dtransforms_skew.asp

