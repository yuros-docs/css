---
date: 2026-12-28T09:00:00+07:00
title: "CSS Padding"
group: "CSS"
sorts: 12
terms: "padding, box-sizing, box model"
owner: Wafa Azizah
description: "Penjelasan properti padding di CSS untuk mengatur ruang di dalam elemen"
---

## General

`padding` digunakan untuk membuat ruang di sekitar konten suatu elemen, di dalam batas (`border`) yang ditentukan.

## Attribute

- `padding-top`: mengatur jarak atas.
- `padding-right`: mengatur jarak kanan.
- `padding-bottom`: mengatur jarak bawah.
- `padding-left`: mengatur jarak kiri.
- `padding`: properti shorthand untuk mengatur keempat sisi sekaligus.

## Example

Contoh penerapan padding pada kartu buku perpustakaan.

### code snippet 1

Padding yang sama di semua sisi.

```css
.kartu-buku {
  padding: 20px;
}
```

### code snippet 2

Padding spesifik untuk setiap sisi.

```css
.kartu-buku {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 10px;
  padding-left: 20px;
}
```

### code snippet 3

Shorthand dua nilai (atas-bawah dan kiri-kanan).

```css
.kartu-buku {
  padding: 15px 30px;
}
```

### code snippet 4

Shorthand empat nilai (atas, kanan, bawah, kiri).

```css
.kartu-buku {
  padding: 10px 20px 15px 25px;
}
```

### code snippet 5

Menggunakan `box-sizing` agar padding tidak memperlebar ukuran elemen.

```css
.kartu-buku {
  width: 300px;
  padding: 25px;
  box-sizing: border-box;
}
```

## Security and Privacy

Properti CSS hanya mengatur tata letak visual dan tidak mengumpulkan atau memproses data pengguna.

## Technical Summary

Secara default, padding akan ditambahkan ke lebar total elemen kecuali properti `box-sizing: border-box;` diterapkan.

## Specifications

Mengacu pada spesifikasi CSS Box Model.

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome | Didukung penuh |
| Firefox | Didukung penuh |
| Safari | Didukung penuh |
| Edge | Didukung penuh |

## Reference

- W3Schools. (n.d.). *CSS Padding*. https://www.w3schools.com/css/css_padding.asp
