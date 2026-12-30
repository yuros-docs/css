---
date: 2026-12-28T22:24:35+07:00
title: css-box-model
group: css
sorts: 15
terms: markup language 
owner: Anggita Nur Azzahra
description: Dokumentasi konsep CSS Box Model, perhitungan ukuran total, dan contoh penerapan
---
 
## General
 
CSS Box Model menggambarkan setiap elemen HTML sebagai kotak yang membungkus konten dan terdiri dari empat lapisan (dari dalam ke luar) yaitu content, padding, border, dan margin. Konsep ini dipakai untuk mengatur bingkai elemen serta jarak antar-elemen pada tata letak halaman. 

## Attribute
 
`height` mengatur tinggi, `width` mengatur lebar. Nilai bawaannya `auto`.
 
| bagian/properti | Kegunaan | Caatatan ukuran |
|---|---|---|
| `content` | Area tempat teks dan gambar tampil | Diatur langsung oleh width dan height |
| `padding` | Ruang kosong transparan di sekitar konten | Termasuk ke ukuran kotak sampai border |
| `border` | Garis batas di sekeliling padding dan content | Termasuk ke ukuran kotak sampai border |
| `margin` | Ruang kosong transparan di luar border | Memengaruhi ruang halaman, tidak masuk ukuran kotak |
 
## Example
 
### Code snippet 1
 
Demonstrasi dasar lapisan width, border, padding, dan margin pada elemen div.
 
```css
div {
  width: 300px;
  border: 15px solid green;
  padding: 50px;
  margin: 20px;
}

```
 
### Code snippet 2
 
Menghitung ukuran total kotak: lebar total 350px (320 + 20 + 10) dan tinggi total 80px (50 + 20 + 10).
 
```css
div {
  width: 320px;
  height: 50px;
  padding: 10px;
  border: 5px solid gray;
  margin: 0;
}

```
 
### Code snippet 3
 
Penerapan latihan dengan lebar 300px, padding 20px, dan border hijau 10px.
 
```css
div {
  width: 300px;
  padding: 20px;
  border: 10px solid green;
}
```
 
### Code snippet 4
 
Mengatur padding dan border terpisah pada tiap sisi untuk menghitung tinggi serta lebar total secara akurat.
 
```css
.card {
  width: 280px;
  height: 100px;
  padding: 10px 20px;
  border-top: 4px solid #333333;
  border-bottom: 6px solid #333333;
  margin: 16px auto;
}
```
 
### Code snippet 5
 
Memanfaatkan margin untuk memberi jarak luar antar-komponen tanpa mengubah ukuran kotak yang berhenti di border.

```css
.notice-box {
  width: 360px;
  padding: 12px;
  border: 2px solid #666666;
  margin: 24px 0;
}
```
 
## Security and Privacy
 
jadi Properti tata letak dan ukuran pada Box Model tidak memproses data pribadi pengguna. Menyembunyikan elemen lewat ukuran kecil atau 0 tidak mengamankan informasi karena kontennya tetap ada di sumber dokumen HTML.

## Technical Summary
 
secara bawaan, width dan height hanya menentukan area content. Rumus ukuran total kotak:

- Lebar total = width + left padding + right padding + left border + right border

- Tinggi total = height + top padding + bottom padding + top border + bottom border

margin tetap memengaruhi total ruang yang ditempati di halaman, namun batas ukuran kotak berhenti pada border.
 
## Specifications
 
Konsep lapisan kotak dan perhitungan dimensinya mengacu pada spesifikasi CSS Box Model dan CSS Box Sizing Module yang dikelola W3C.
 
## Compatibility
 
| Browser | Mendukung | Catatan |
|---|---|---|
| Chrome | Ya | Properti dasar didukung |
| Edge | Ya | Properti dasar didukung |
| Firefox | Ya | Properti dasar didukung |
| Safari | Ya | Properti dasar didukung |
| Opera | Ya | Properti dasar didukung |
 
## Reference
 
- W3Schools. (n.d.). CSS box model. https://www.w3schools.com/css/css_boxmodel.asp
 
