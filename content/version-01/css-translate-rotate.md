---
date: 2026-12-29T09:15:00+07:00
title: "CSS: translate dan rotate"
group: "CSS 2D Transforms"
sorts: 65
terms: "styling"
owner: "shalwa hilma"
description: "fungsi translate() / rotate() untuk menggeser serta memutar elemen menggunakan CSS."
---
## General

- Properti `transform` dapat digunakan untuk menerapkan transformasi 2D atau 3D pada sebuah elemen. Pada materi ini, pembahasan difokuskan pada dua fungsi transformasi 2D, yaitu `translate()` dan `rotate()`.

- Fungsi `translate()` digunakan untuk menggeser elemen dari posisi awalnya. Nilai pertama menunjukkan pergeseran pada sumbu X, sedangkan nilai kedua menunjukkan pergeseran pada sumbu Y. Nilai positif menggeser elemen ke kanan atau ke bawah, sedangkan nilai negatif menggeser elemen ke arah sebaliknya.

- Fungsi `rotate()` digunakan untuk memutar elemen berdasarkan sudut yang ditentukan. Nilai positif memutar elemen searah jarum jam, sedangkan nilai negatif memutar elemen berlawanan arah jarum jam.

## Attribute

| Fungsi | Penjelasan |
|---|---|
| `transform` | Menerapkan transformasi pada elemen. |
| `translate(x, y)` | Menggeser elemen pada sumbu X dan Y. |
| `translateX(n)` | Menggeser elemen pada sumbu X. |
| `translateY(n)` | Menggeser elemen pada sumbu Y. |
| `rotate(sudut)` | Memutar elemen sesuai sudut yang ditentukan. |

## Example

### code snipet 1

Menggeser elemen 30 piksel ke kanan dan 20 piksel ke bawah menggunakan `translate()`.

```css
div {
  transform: translate(30px, 20px);
}
```

### code snipet 2

Menggeser elemen pada sumbu X menggunakan `translateX()`.

```css
div {
  transform: translateX(30px);
}
```

### code snipet 3

Menggeser elemen pada sumbu Y menggunakan `translateY()`.

```css
div {
  transform: translateY(20px);
}
```

### code snipet 4

Memutar elemen sebesar 30 derajat searah jarum jam menggunakan nilai positif.

```css
div {
  transform: rotate(30deg);
}
```

### code snipet 5

Memutar elemen berlawanan arah jarum jam menggunakan nilai negatif.

```css
div {
  transform: rotate(-30deg);
}
```

**Catatan:** 
Nilai negatif pada `translate()` menggeser elemen ke kiri atau ke atas. Pada `rotate()`, nilai negatif menghasilkan putaran berlawanan arah jarum jam.

## Security and Privacy

Fungsi translate() dan rotate() hanya mengubah tampilan dan posisi elemen pada halaman web. Penggunaannya tidak secara langsung mengumpulkan atau menyimpan data pribadi. Namun, pastikan transformasi tidak menutupi informasi penting atau mengganggu penggunaan halaman web.

## Technical Summary

Fungsi transformasi diterapkan melalui properti `transform`. dan menjelaskan penggunaan fungsi transformasi CSS.

## Spesifications

Fungsi translate() dan rotate() merupakan bagian dari spesifikasi CSS Transforms Module Level 1. Fungsi translate() menggunakan nilai panjang atau persentase untuk menentukan pergeseran, sedangkan rotate() menggunakan nilai sudut, misalnya deg.

## Compability

Fungsi `translate()` dan `rotate()` pada properti `transform`
didukung oleh berbagai browser modern.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference

- W3Schools. (n.d.). *CSS 2D transforms*. https://www.w3schools.com/css/css3_2dtransforms.asp
