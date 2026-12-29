---
date: 2026-12-27
title: CSS Overflow (Overflow, Overflow X and Y) & CSS Float (Float, Clear / Clearfix, Float Examples)
group: CCS
sorts: 5
terms: Programming
owner: Refa Medina
description: Dokumentasi 5 contoh dari CSS Overflow (Overflow, Overflow X and Y) & CSS Float (Float, Clear / Clearfix, Float Examples)
---

## General
CSS Overflow digunakan untuk mengatur bagaimana konten ditampilkan ketika ukurannya melebihi area elemen.

CSS Float digunakan untuk mengatur posisi elemen ke sisi kiri atau kanan sehingga elemen lain, seperti teks, dapat mengalir di sekitarnya.

## Attribute
overflow: Mengatur konten yang melebihi batas elemen.

overflow-x: Mengatur overflow secara horizontal.

overflow-y: Mengatur overflow secara vertikal.

float: Mengatur posisi elemen ke kiri atau kanan.

clear: Menghentikan efek float pada elemen.

clearfix: Memperbaiki tata letak container yang berisi elemen float.

## Example
###  Contoh 1
div {

  width: 200px;

  height: 100px;

  overflow: auto;

}

###  Contoh 2
div {

  overflow-x: hidden;

  overflow-y: scroll;

}

###  Contoh 3
img {
 
  float: left;

}

###  Contoh 4
img {

  float: right;

}

###  Contoh 5
.clearfix::after {

  content: "";

  clear: both;
 
  display: table;

}

## Security and Privacy
Pengaturan tampilan yang kurang tepat dapat menyebabkan sebagian konten tidak terlihat atau sulit diakses.

## Technical Summary
Overflow mengatur perilaku konten yang melebihi batas elemen, sedangkan Float mengatur posisi elemen dan aliran konten di sekitarnya. Properti Clear dan teknik Clearfix membantu mengendalikan tata letak elemen yang menggunakan Float.

## Spesifications
CSS Overflow dan CSS Float merupakan properti standar dalam CSS yang digunakan untuk mengatur tampilan konten dan tata letak elemen HTML.

## Compability
HTML dan Web Browsers

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com/
