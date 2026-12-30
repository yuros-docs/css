---
date: 2026-12-29T09:00:00+07:00
title: CSS Inline-Block
group: CSS
sorts: 34
terms: Styling
owner: Muhammad Taqy Asyam 
description: Dokumentasi CSS bagian Align dan Inline-Block. Berisi fitur-fitur/properti yang dimiliki CSS Align dan InlineBlock serta penjelasan dan juga contoh.
---
## General
CSS Inline block adalah properti CSS yang menggabungkan dua fungsi yaitu inline dan block. Block adalah elemen yang selalu dimulai pada baris baru dan menempati seluruh lebar yang tersedia (membentang ke kiri dan kanan sejauh mungkin). Elemen inline adalah elemen yang tidak dimulai pada baris baru atau simplenya hanya menggunakan lebar yang diperlukan. Sedangkan inline block sendiri menampilkan elemen yang diformat seperti display inline, tetapi pengguna dapat menerapkan nilai tinggi (height), lebar (width), ruang dalam (padding), dan jarak luar (margin) seperti display block.

## Attribute
-Height : Atribut yang mengatur tinggi.
-Width : Atribut yang mengatur lebar.
-Margin :  Atribut yang mengatur jarak luar.
-Padding : Atribut yang mengatur ruang dalam.
## Example
### Code Snipet 1
```
nav {
  background-color: lightgray;
  list-style-type: none;
  padding: 0;
  margin: 0;
}
.nav li {
  display: inline-block;
  font-size: 15px;
  padding: 10px;
}
```

###  Code Snipet 2
```
nav {
  background-color: white;
  list-style-type: none;
  padding: 0;
  margin: 0;
}
.nav li {
  display: inline-block;
  font-size: 10px;
  padding: 5px;
}
```

###  Code Snipet 3
```
nav {
  background-color: gray;
  list-style-type: none;
  padding: 0;
  margin: 0;
}
.nav li {
  display: inline-block;
  font-size: 12px;
  padding: 8px;
}
```
###  Code Snipet 4
```
span.b {
  display: inline-block;
  width: 100px;
  height: 35px;
  padding: 5px;
  border: 2px solid red;    
}
```
###  Code Snipet 5
```
span.a {
  display: inline-block;
  width: 90px;
  height: 58px;
  padding: 10px;
  border: 2px solid red;    
}
```
## Security and Privacy 
Sanitasi Input: Menyaring (sanitize) dan membatasi properti yang diizinkan agar tidak ada injeksi kode berbahaya saat mengizinkan pengguna memasukkan kode CSS kustom.

## Technical Summary
- Margin & Padding: margin-top, margin-bottom, padding-top, dan padding-bottom memengaruhi tinggi line box induknya (mendorong baris teks di atas atau di bawahnya).
  
## Spesifications
- Modul Inline Layout Level 3

## Compability

| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| Chrome 4+  | Didukung  | Display:Inline-Block didukung Chrome sejak versi tersebut  |
| Firefox 3+ | Didukung  | Display:Inline-Block didukung Firefox sejak versi tersebut |

## Reference
- W3Schools. (n.d.). CSS Inline-Block. Retrieved December 29,2026, from https://www.w3schools.com/css/css_inline-block.asp
- CanIUse. (n.d.). CSS Inline-Block. Retrieved December 29,2026, from https://caniuse.com/inline-block
