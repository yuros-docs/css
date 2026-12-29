---
date: 2026-12-09
title: CSS Inline-Block
group: CSS
sorts: 34
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi CSS bagian Align dan Inline-Block. Berisi fitur-fitur/properti yang dimiliki CSS Align dan InlineBlock serta penjelasan dan juga contoh.
---
## General
CSS Inline block adalah properti CSS yang menggabungkan dua fungsi yaitu inline dan block. Block adalah elemen yang selalu dimulai pada baris baru dan menempati seluruh lebar yang tersedia (membentang ke kiri dan kanan sejauh mungkin). Elemen inline adalah elemen yang tidak dimulai pada baris baru atau simplenya hanya menggunakan lebar yang diperlukan. Sedangkan inline block sendiri menampilkan elemen yang diformat seperti display inline, tetapi pengguna dapat menerapkan nilai tinggi (height), lebar (width), ruang dalam (padding), dan jarak luar (margin) seperti display block.
## Attribute
Contain attribute of documentation

## Example
Contain of example of code

###  Code Snipet 1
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

###  Code Snipet 2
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

###  Code Snipet 3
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

###  Code Snipet 4

span.b {
  display: inline-block;
  width: 100px;
  height: 35px;
  padding: 5px;
  border: 2px solid red;    
}
###  Code Snipet 5
span.a {
  display: inline-block;
  width: 90px;
  height: 58px;
  padding: 10px;
  border: 2px solid red;    
}

## Technical Summary
- Margin & Padding: margin-top, margin-bottom, padding-top, dan padding-bottom memengaruhi tinggi line box induknya (mendorong baris teks di atas atau di bawahnya).
  
## Spesifications
- Modul Inline Layout Level 3

## Compability
display: inline-block: Didukung oleh : Chrome 4+, Firefox 3+, Safari 3.1+, Edge 12+, dan IE 8+).
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools CSS Inline-Block : https://www.w3schools.com/css/css_inline-block.asp
- Can I Use CSS Inline-Block : https://caniuse.com/inline-block
