---
date: 2026-12-27T09:00:00+07:00
title: "CSS Margins"
group: "CSS"
sorts: 11
terms: "margins, margin collapse"
owner: Wafa Azizah
description: "Penjelasan margin dan margin collapse di CSS"
---

## General

Margin adalah ruang di luar border elemen yang dipakai untuk mengatur jarak antar elemen dan tata letak halaman web.

Margin collapse terjadi ketika margin atas dan bawah dua elemen bertemu lalu menyatu, sebesar margin yang paling besar. Margin kiri dan kanan tidak mengalami collapse.

## Attribute

- `margin-top`, `margin-right`, `margin-bottom`, `margin-left` mengatur margin tiap sisi.
- `margin` mengatur margin sekaligus. Empat nilai dibaca atas, kanan, bawah, kiri.
- Margin boleh bernilai negatif.
- `margin: auto` menengahkan elemen yang memiliki lebar secara horizontal.

## Example

### code snipet 1

Margin tiap sisi (atas 10px, kanan 20px, bawah 30px, kiri 40px).

```css
p {
  margin: 10px 20px 30px 40px;
}
```

### code snipet 2

Menengahkan kotak secara horizontal.

```css
.kotak {
  width: 300px;
  margin: 0 auto;
}
```

### code snipet 3

Margin collapse. Jarak antara `h2` dan `p` menjadi 50px, bukan 80px.

```css
h2 {
  margin-bottom: 30px;
}

p {
  margin-top: 50px;
}
```

### code snipet 4

Mengatur margin sisi tertentu secara terpisah.

```css
.artikel {
  margin-top: 20px;
  margin-bottom: 40px;
  margin-left: 15px;
  margin-right: 15px;
}
```

### code snipet 5

Menggunakan margin negatif untuk menarik elemen agar sedikit bertumpuk atau lebih rapat.

```css
.gambar-profil {
  margin-top: -30px;
}
```

## Security and Privacy

Margin hanya mengatur tampilan. Properti ini tidak mengumpulkan atau mengolah data pengguna.

## Technical Summary

Susunan box model dari dalam ke luar adalah content, padding, border, lalu margin. Margin bersifat transparan dan tidak memiliki warna latar belakang.

## Spesifications

Properti ini merupakan bagian dari CSS, yang spesifikasinya disusun oleh W3C, termasuk dalam modul CSS Box Model.

## Compability

| Teknologi | Dukungan |
|---|---|
| HTML | Dapat diterapkan pada elemen HTML |
| Chrome, Firefox, Edge, Safari | Didukung |
| Tailwind CSS | Tersedia lewat utility seperti `m-4` |

## Reference

- W3Schools. (n.d.-a). *CSS margin collapse*. https://www.w3schools.com/css/css_margin_collapse.asp
- W3Schools. (n.d.-b). *CSS margins*. https://www.w3schools.com/css/css_margin.asp
