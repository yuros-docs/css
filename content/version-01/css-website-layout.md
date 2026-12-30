---
date: 2026-12-27T09:00:00+07:00
title: "CSS Website Layout"
group: "CSS"
sorts: 56 
terms: "website layout"
owner: Susilawati
description: "Fungsi dan cara mengatur tata letak website menggunakan CSS."
---

## General
CSS Website Layout membahas cara mengatur susunan bagian-bagian dalam halaman website. Sebuah website biasanya memiliki **header**, **navigation bar**, **content**, dan **footer**. Dengan CSS, setiap bagian dapat diberi warna, jarak, posisi, dan susunan yang sesuai agar halaman mudah dibaca.
#### Header
Header adalah bagian atas halaman. Bagian ini biasanya menampilkan nama atau logo website. Pada contoh W3Schools, header diberi warna latar dengan `background-color`, teks diletakkan di tengah menggunakan `text-align: center`, dan ruang di dalamnya diatur menggunakan `padding`.
#### Navigation Bar
Navigation bar berisi tautan untuk berpindah ke halaman atau bagian lain. Menu dapat disusun mendatar menggunakan `display: flex`. Properti `list-style-type: none` menghilangkan tanda daftar, sedangkan `text-decoration: none` menghilangkan garis bawah tautan. Tampilan tautan juga bisa berubah saat kursor diarahkan ke atasnya dengan `:hover`.
#### Content dan Kolom
Bagian content menampilkan isi utama website. W3Schools menjelaskan contoh layout satu kolom, dua kolom, dan tiga kolom. Layout satu kolom sering digunakan pada layar kecil, sedangkan dua atau tiga kolom dapat digunakan saat ruang layar lebih luas. Dengan Flexbox, `flex-direction: row` menyusun konten mendatar dan `flex-direction: column` menyusunnya ke bawah.
#### Responsive Layout
Responsive layout berarti tampilan menyesuaikan ukuran layar. Media query dapat digunakan untuk mengubah aturan CSS pada lebar layar tertentu. Misalnya, `@media screen and (max-width: 600px)` dapat mengubah susunan tiga kolom menjadi satu kolom saat lebar viewport 600px atau kurang.
#### Footer
Footer berada di bagian bawah halaman dan biasanya berisi informasi seperti kontak atau hak cipta. Footer biasa mengikuti alur konten. Jika ingin footer selalu terlihat di bagian bawah layar, dapat digunakan `position: fixed`, `bottom: 0`, `left: 0`, dan `width: 100%`. Namun, footer tetap perlu dirancang agar tidak menutupi isi halaman.

## Attributes
| Properti atau aturan | Fungsi |
| --- | --- |
| `background-color` | Mengatur warna latar. |
| `text-align` | Mengatur posisi teks, misalnya di tengah. |
| `padding` | Memberi ruang di dalam elemen. |
| `display: flex` | Menyusun elemen anak secara fleksibel. |
| `flex-direction` | Menentukan arah susunan, seperti `row` atau `column`. |
| `list-style-type` | Mengatur atau menghilangkan tanda pada daftar. |
| `text-decoration` | Mengatur dekorasi teks, termasuk garis bawah tautan. |
| `:hover` | Memberi gaya saat penunjuk diarahkan ke elemen. |
| `@media` | Menerapkan aturan CSS berdasarkan kondisi, misalnya lebar layar. |
| `position: fixed` | Menjaga elemen pada posisi tetap terhadap viewport. |
| `bottom` | Mengatur jarak elemen yang diposisikan dari sisi bawah. |
| `width` | Mengatur lebar elemen. |

## Example
### Code Snippet 1: Header
```html
<header>Perpustakaan Digital</header>
<style>
  header {
    background-color: #f1f1f1;
    text-align: center;
    padding: 10px;
  }
</style>
```
**Penjelasan:** Kode ini membuat bagian atas website bertuliskan “Perpustakaan Digital”. `background-color` memberi warna abu-abu muda, `text-align: center` menempatkan tulisan di tengah, dan `padding: 10px` memberi jarak di dalam header.

### Code Snippet 2: Menu Navigasi
```html
<nav>
  <ul class="topnav">
    <li><a href="#beranda">Beranda</a></li>
    <li><a href="#koleksi">Koleksi</a></li>
  </ul>
</nav>
<style>
  .topnav {
    display: flex;
    list-style-type: none;
    margin: 0;
    padding: 0;
    background-color: #333;
  }
  .topnav a {
    display: block;
    color: white;
    padding: 14px 16px;
    text-decoration: none;
  }
  .topnav a:hover {
    background-color: #ddd;
    color: black;
  }
</style>
```
**Penjelasan:** `display: flex` membuat menu Beranda dan Koleksi berjajar. `list-style-type: none` menghilangkan tanda daftar. Saat kursor diarahkan ke tautan, aturan `:hover` mengubah warna latar dan teks. Tautan `#beranda` dan `#koleksi` bekerja jika ada elemen dengan ID tersebut pada halaman.

### Code Snippet 3: Konten Tiga Kolom yang Responsif
```html
<div class="flex-container">
  <div>Daftar Buku</div>
  <div>Layanan</div>
  <div>Pengumuman</div>
</div>
<style>
  .flex-container {
    display: flex;
    flex-direction: row;
  }
  .flex-container > div {
    margin: 10px;
  }
  @media screen and (max-width: 600px) {
    .flex-container {
      flex-direction: column;
    }
  }
</style>
```
**Penjelasan:** Tiga bagian konten awalnya disusun mendatar dengan `flex-direction: row`. Jika lebar viewport 600px atau kurang, media query mengubahnya menjadi `column` sehingga konten tersusun ke bawah dan lebih mudah dibaca di layar kecil.

### Code Snippet 4: Footer Biasa
```html
<footer>Kontak Perpustakaan</footer>
<style>
  footer {
    background-color: #f1f1f1;
    text-align: center;
    padding: 8px;
  }
</style>
```
**Penjelasan:** Footer menampilkan informasi kontak di bagian bawah alur halaman. Warna latarnya abu-abu muda, teksnya berada di tengah, dan `padding` memberi ruang di sekeliling tulisan.

### Code Snippet 5: Footer Tetap
```html
<footer class="footer-tetap">Informasi Perpustakaan</footer>
<style>
  .footer-tetap {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: #f1f1f1;
    text-align: center;
    padding: 8px;
    z-index: 1000;
  }
</style>
```
**Penjelasan:** `position: fixed` membuat footer tetap terlihat meskipun halaman digulir. `bottom: 0` menempatkannya di bawah viewport, sedangkan `width: 100%` membuatnya memenuhi lebar layar. Pada halaman nyata, sediakan ruang bawah agar footer tidak menutupi konten.

## Security and Privacy
CSS Website Layout hanya mengatur tampilan. CSS tidak dapat digunakan untuk melindungi data pribadi. Keamanan data perlu diatur melalui aplikasi atau server.

## Technical Summary

CSS Website Layout mengatur header, navigation bar, content, dan footer. Flexbox membantu menyusun konten, sedangkan media query memungkinkan susunannya berubah sesuai ukuran layar. Footer dapat dibuat biasa atau tetap di bagian bawah viewport.

## SpeSifications
- `display: flex` digunakan untuk menyusun elemen anak dalam flex container.
- `flex-direction: row` menyusun elemen mendatar, sedangkan `column` menyusunnya vertikal.
- `@media screen and (max-width: 600px)` berlaku ketika lebar viewport 600px atau kurang.
- `position: fixed` menempatkan elemen secara tetap terhadap viewport pada penggunaan umum.
- `z-index` membantu mengatur urutan tumpukan elemen yang sesuai.

## Compability
| Teknologi | Keterangan |
| --- | --- |
| HTML | Menyediakan struktur header, nav, div, dan footer. |
| CSS | Mengatur tampilan dan susunan bagian halaman. |

## References
W3Schools. (n.d.). *CSS Website Layout*. Retrieved 27 Desember 2026, from https://www.w3schools.com/css/css_website_layout.asp
