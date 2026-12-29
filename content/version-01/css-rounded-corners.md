---
date: 2026-12-24 09:00:00+07:00
title: "CSS Rounded Corners"
group: "CSS"
sorts: 26 
terms: "border-radius"
owner: Susilawati
description: "Fungsi dan cara menggunakan border-radius dengan CSS untuk membuat sudut elemen menjadi melengkung."
---

# General
CSS Rounded Corners digunakan untuk membuat sudut elemen HTML menjadi melengkung atau membulat. Properti utamanya adalah `border-radius`. Dengan properti ini, kotak yang awalnya memiliki sudut siku-siku dapat dibuat lebih halus. W3Schools memberikan contoh penerapannya pada elemen yang memiliki warna latar (`background-color`), garis tepi (`border`), atau gambar latar (`background-image`).
### Mengatur Semua Sudut
Jika `border-radius` diisi satu nilai, misalnya `15px`, semua sudut memiliki lengkungan yang sama. Semakin besar radiusnya, biasanya semakin membulat sudut yang terlihat, bergantung pada ukuran elemen.
### Mengatur Sudut Secara Berbeda
`border-radius` dapat menerima satu sampai empat nilai:
- **Satu nilai:** `border-radius: 15px;` berlaku untuk keempat sudut.
- **Dua nilai:** `border-radius: 15px 50px;` nilai pertama berlaku untuk kiri atas dan kanan bawah; nilai kedua untuk kanan atas dan kiri bawah.
- **Tiga nilai:** `border-radius: 15px 50px 30px;` mengatur kiri atas, kanan atas dan kiri bawah, lalu kanan bawah.
- **Empat nilai:** `border-radius: 15px 50px 30px 5px;` berurutan dari kiri atas, kanan atas, kanan bawah, sampai kiri bawah.
Setiap sudut juga bisa diatur dengan properti tersendiri, seperti `border-top-left-radius`.
### Bentuk Elips, Oval, dan Lingkaran
Sudut elips dapat dibuat dengan memisahkan radius horizontal dan vertikal menggunakan `/`, misalnya `border-radius: 70px / 30px;`. Nilai `border-radius: 50%` dapat menghasilkan bentuk oval jika lebar dan tinggi elemen berbeda, atau lingkaran jika keduanya sama. Hasilnya juga bergantung pada ukuran dan isi elemen.
# Attributes
| Properti CSS | Fungsi |
| --- | --- |
| `border-radius` | Mengatur lengkungan keempat sudut sekaligus. |
| `border-top-left-radius` | Mengatur sudut kiri atas. |
| `border-top-right-radius` | Mengatur sudut kanan atas. |
| `border-bottom-right-radius` | Mengatur sudut kanan bawah. |
| `border-bottom-left-radius` | Mengatur sudut kiri bawah. |
| `background-color` | Memberi warna latar agar bentuk elemen terlihat. |
| `border` | Memberi garis tepi pada elemen. |
| `background-image` | Menambahkan gambar latar pada elemen. |
# Example
### Code Snippet 1: Semua Sudut Melengkung
```html
<div class="kartu">Kartu Buku</div>
<style>
  .kartu {
    border-radius: 25px;
    background-color: #73AD21;
    padding: 20px;
    width: 200px;
    height: 150px;
  }
</style>
```
**Penjelasan:** `border-radius: 25px` membuat keempat sudut kartu buku melengkung dengan ukuran sama. Warna hijau membantu menunjukkan bentuk sudutnya.

### Code Snippet 2: Sudut Melengkung pada Border
```html
<div class="informasi">Informasi Buku</div>
<style>
  .informasi {
    border: 2px solid #73AD21;
    border-radius: 25px;
    padding: 20px;
    width: 200px;
    height: 150px;
  }
</style>
```
**Penjelasan:** `border` membuat garis tepi hijau, sedangkan `border-radius` membulatkan sudut garis tepi tersebut.

### Code Snippet 3: Empat Radius Berbeda
```html
<div class="koleksi">Koleksi Terbaru</div>
<style>
  .koleksi {
    border-radius: 15px 50px 30px 5px;
    background-color: #04AA6D;
    padding: 20px;
    width: 200px;
    height: 150px;
  }
</style>
```
**Penjelasan:** Keempat angka mengatur sudut secara berurutan: kiri atas `15px`, kanan atas `50px`, kanan bawah `30px`, dan kiri bawah `5px`.

### Code Snippet 4: Sudut Berbentuk Elips
```html
<div class="layanan">Layanan</div>
<style>
  .layanan {
    border-radius: 70px / 30px;
    background-color: #04AA6D;
    padding: 20px;
    width: 200px;
    height: 150px;
  }
</style>
```
**Penjelasan:** Angka sebelum `/` mengatur radius horizontal dan angka setelah `/` mengatur radius vertikal. Karena nilainya berbeda, bentuk lengkungan sudut menjadi elips.

### Code Snippet 5: Lingkaran
```html
<div class="lingkaran">Buku</div>
<style>
  .lingkaran {
    border-radius: 50%;
    background-color: #04AA6D;
    width: 200px;
    height: 200px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
</style>
```
**Penjelasan:** Lebar dan tinggi elemen sama-sama `200px`. Dengan `border-radius: 50%`, bentuknya menjadi lingkaran. Flexbox tambahan digunakan agar tulisan berada di tengah.

# Security and Privacy
`border-radius` hanya mengubah bentuk sudut elemen. Properti ini tidak berfungsi untuk mengamankan data pribadi.

# Technical Summary
`border-radius` membuat sudut elemen melengkung. Satu sampai empat nilai dapat digunakan untuk menentukan radius tiap sudut. Nilai dengan tanda `/` dapat membentuk lengkungan elips, sedangkan `50%` dapat membentuk lingkaran pada elemen persegi.

# Specifications
- `border-radius` adalah shorthand untuk empat properti radius sudut.
- Urutan empat nilai adalah kiri atas, kanan atas, kanan bawah, kiri bawah.
- Nilai `px` dan persentase dapat digunakan untuk menentukan radius.
- Tanda `/` memisahkan radius horizontal dan vertikal.
- `border-radius: 50%` membentuk lingkaran jika elemen memiliki lebar dan tinggi yang sama.

# Compatibility
| Teknologi | Keterangan |
| --- | --- |
| HTML | Elemen HTML dapat diberi sudut melengkung melalui CSS. |
| CSS | Menggunakan `border-radius` dan properti radius tiap sudut. |

# References
W3Schools. (n.d.). *CSS Rounded Corners*. https://www.w3schools.com/css/css3_borders.asp
