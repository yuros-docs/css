---
date: 2026-12-29T09:00:00+07:00
title: CSS HEX and HEXA Colors
group: CSS
sorts: 7
terms: styling
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penggunaan kode warna hexadecimal dalam CSS, termasuk HEX 6 digit, HEX tiga digit, dan HEXA
---


## General
HEX adalah salah satu format yang digunakan untuk nentuin warna dalam CSS. Penulisan warna HEX menggunakan tanda pagar (#) yang diikuti oleh enam karakter berupa angka dan huruf. Format HEX terdiri dari tiga bagian, yaitu merah (red), hijau (green), dan biru (blue). Setiap bagian diwakili oleh dua karakter hexadecimal dengan rentang nilai 00 sampai FF

format penulisannya adalah `#RRGGBB`

**HEX Value**
HEX pake sistem bilangan hexadecimal yang punya angka 0 sampai dan huruf A sampai F
Contoh:

```css
body {
  background-color: #ff0000;
}
```
**Digit Hex Value**
CSS juga mendukung penulisan HEX dalam bentuk 3 digit. Formatnya: "#RGB'. Bentuk 3 digit ini versi singkat dari kode 6 digit kalo ada pasangan karakter yang punya nilai yang sama

**HEXA Value**
HEXA merupakan pengembangan dari HEX yang memiliki tambahan alpha channel untuk mengatur transparansi warna.

Format penulisannya adalah `#RRGGBBAA`. 2 karakter terakhir digunakan untuk menentukan tingkat transparansi

Nilai `00` berarti sepenuhnya transparan, sedangkan `FF` berarti tidak transparan sama sekali. Nilai `80` menunjukkan tingkat opacity sekitar 50%

## Attribute
- HEX: format warna hexadecimal dalam CSS
- HEXA: format HEX dengan tambahan alpha channel
- #: tanda yang digunakan sebelum kode warna HEX
- RR: 2 karakter buat komponen merah
- GG: 2 karakter buat komponen hijau
- BB: 2 karakter buat komponen biru 
- AA: 2 karakter buat ngatur transparasi
- #RRGGBB: format HEX 6 digit
- #RGB: format HEX 3 digit
- #RRGGBBAA: format HEX 8 digit
- FF: nilai hexadecimal tertinggi
- 00: nilai hexadecimal terendah
  
## Example

### Code Snipet 1 
HEX Red
```css
h1 {
  color: #ff0000;
}
```

### Code Snipet 2 
HEX Blue
```css
h1 {
  color: #0000ff;
}
```

### Code Snipet 3
HEX Gray
```css
body {
  background-color: #3c3c3c;
}
```

### Code Snipet 4
3 digit HEX
```css
body {
  background-color: #fc9;
}

h1 {
  color: #f0f;
}

p {
  color: #b58;
}
```

### Code Snipet 5
HEXA dengan transparasi
```css
div {
  background-color: #ff000080;
}
```

## Security and Privacy
Penggunaan HEX dan HEXA tidak secara langsung berhubungan dengan perlindungan informasi pribadi. Tapi, warna yang dipilih tetap berpengaruh terhadap kenyamanan pengguna pas baca informasi di halaman web.

Pemilihan warna sebaiknya memperhatikan kontras antara tulisan dan latar belakang. Transparansi juga perlu digunakan dengan tepat supaya teks dan informasi penting tetap terlihat dengan jelas.

## Spesifications
tidak ditemukan

## Technical Summary
HEX adalah format warna CSS yang menggunakan sistem hexadecimal dengan format enam digit. Setiap dua karakter mewakili komponen merah, hijau, dan biru.

CSS juga mendukung bentuk singkat tiga digit kalo memenuhi ketentuan tertentu. HEXA menggunakan delapan digit dengan tambahan dua karakter untuk mengatur transparansi warna.

## Compatibility
HEX dan HEXA bisa digunakan pada berbagai properti CSS untuk mengatur warna elemen halaman web.

Beberapa properti yang mendukung penggunaan warna ini adalah `color`, `background-color`, dan `border-color`.

Format HEX juga bisa digunakan pada elemen HTML kaya heading, paragraf, div, tombol, dan elemen lainnya. HEXA bisa digunakan ketika warna membutuhkan pengaturan transparansi.

## Reference
W3Schools. (n.d.). *CSS HEX and HEXA Colors*. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_colors_hex.asp


