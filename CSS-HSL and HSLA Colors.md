---
date: 2026-12-29T09.00+07.00
title: CSS HSL and HSLA Colors
group: CSS
sorts: 7
terms: Styling
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penggunaan HSL dan HSLA buat nentuin warna dan ngatur tingkat kecerahan dan transparasi dalam CSS
---


## General
HSL merupakan salah satu format penulisan warna dalam CSS. HSL itu singkatan dari Hue, Saturation, dan Lightness. Nah 3 itu buat nentuin warna berdasarkan jenis warna, tingkat kejenuhan, dan tingkat kecerahan. Hue menunjukkan jenis warna yang ditentukan berdasarkan derajat pada lingkaran warna dari 0 sampai 360. Nilai 0 atau 360 menunjukkan merah, 120 menunjukkan hijau, dan 240 menunjukkan biru.

### 2. HSL Value
HSL memudahkan pengaturan warna karena setiap bagian punya fungsi yang berbeda. 
Contoh:

```css
h1 {
  color: hsl(0, 100%, 50%);
}
```

### 3. Saturation
saturation digunakan untuk mengatur tingkat kejenuhan warna. Semakin tinggi nilainya, semakin kuat warna yang ditampilin.

Kalo saturation bernilai 100%, warna akan terlihat penuh. Kalo nilainya diturunin menjadi 50%, warna akan terlihat lebih pudar. Pas nilainya 0%, warna akan berubah menjadi abu-abu

### 4. Lightness
lightness buat mengatur seberapa terang atau gelap suatu warna.

Nilai 0% menghasilkan warna hitam, kalo 100% menghasilkan warna putih. Nilai 50% berada di antara keduanya dan menampilkan warna dengan tingkat kecerahan normal

### 5. Shades of Gray
warna abu-abu bisa dibuat menggunakan HSL dengan mengatur hue menjadi 0 dan saturation menjadi 0%. Abis itu, nilai lightness bisa diubah untuk mendapatkan berbagai tingkat warna abu-abu

### 6. HSLA Value
HSLA merupakan pengembangan dari HSL yang punya tambahan alpha channel untuk mengatur transparansi warna.

Penulisannya menggunakan fungsi `hsla(hue, saturation, lightness, alpha)`.

Nilai alpha berada antara 0.0 sampai 1.0. Nilai 0.0 membuat warna sepenuhnya transparan, sedangkan 1.0 membuat warna tidak transparan.

## Attribute
- HSL: format warna berdasarkan Hue, Saturation, dan Lightness 
- HSLA: Format HSL dengan tambahan alpha channel
- Hue: Menentukan jenis warna berdasarkan derajat 
- Saturation: Mengatur tingkat kejenuhan warna
- Lightness: Mengatur tingkat kecerahan warna 
- Alpha: Mengatur transparansi warna 
- hsl(): Fungsi CSS untuk menentukan warna HSL
- hsla(): Fungsi CSS untuk menentukan warna HSLA
- 0°: Menunjukkan warna merah - 120°: menunjukkan warna hijau
- 240°: menunjukkan warna biru
- 0% Saturation: Menghasilkan warna abu-abu
- 0% Lightness: Menghasilkan warna hitam 
- 100% Lightness: Menghasilkan warna putih

## Example

### Code Snipet 1 
HSL Red
```css
h1 {
  color: hsl(0, 100%, 50%);
}
```

### Code Snipet 2 
mengatur saturation
```css
h1 {
  color: hsl(0, 100%, 50%);
}

h2 {
  color: hsl(0, 60%, 50%);
}

h3 {
  color: hsl(0, 20%, 50%);
}

p {
  color: hsl(0, 0%, 50%);
}
```

### Code Snipet 3
mengatur lightness
```css
h1 {
  color: hsl(0, 100%, 0%);
}

h2 {
  color: hsl(0, 100%, 25%);
}

h3 {
  color: hsl(0, 100%, 50%);
}

h4 {
  color: hsl(0, 100%, 75%);
}

p {
  color: hsl(0, 100%, 100%);
}
```

### Code Snipet 4
shades of gray
```css
h1 {
  background-color: hsl(0, 0%, 0%);
}

h2 {
  background-color: hsl(0, 0%, 24%);
}

h3 {
  background-color: hsl(0, 0%, 47%);
}

h4 {
  background-color: hsl(0, 0%, 71%);
}

p {
  background-color: hsl(0, 0%, 100%);
}
```

### Code Snipet 5
HSLA dengan transparasi
```css
div {
  background-color: hsla(9, 100%, 64%, 0.5);
}
```

## Security and Privacy
Penggunaan HSL dan HSLA tidak secara langsung berhubungan dengan keamanan informasi pribadi. Tapi, pemilihan warna tetap perlu diperhatikan biar halaman web gampang digunakan dan informasi bisa dibaca dengan nyaman.

Warna teks memiliki perbedaan yang cukup jelas dengan warna latar belakang. Penggunaan transparansi juga jangan sampai membuat informasi penting sulit dibaca oleh pengguna.

## Spesification
tidak ditemukan

## Technical Summary
HSL merupakan format warna CSS yang terdiri dari Hue, Saturation, dan Lightness. Hue menentukan jenis warna, saturation mengatur tingkat kejenuhan, sedangkan lightness mengatur tingkat kecerahan.

HSLA memiliki tambahan alpha channel yang digunakan untuk mengatur transparansi. Kedua format tersebut dapat digunakan untuk mengatur warna berbagai elemen pada halaman web.

## Compatibility
HSL dan HSLA bisa digunakan bersama berbagai properti CSS untuk mengatur warna elemen pada halaman web.

Keduanya bisa diterapkan pada properti `color` buat mengatur warna tulisan, `background-color` buat mengatur latar belakang, dan `border-color` buat mengatur warna garis tepi.

HSL dan HSLA juga bisa digunakan pada berbagai elemen HTML seperti heading, paragraf, div, tombol, dan bagian halaman lainnya.

## Reference
W3Schools. (n.d.). *CSS HSL and HSLA Colors*. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_colors_hsl.asp


