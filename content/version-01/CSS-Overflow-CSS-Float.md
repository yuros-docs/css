---
date: 2026-12-27T13:00:00+07:00
title: "CSS Overflow dan CSS Float"
group: "CSS"
sorts: 31 & 32
terms: "markup language"
owner: Refa Medina
description: "Dokumentasi 5 contoh CSS Overflow dan CSS Float"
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



###  Contoh 1: Mengatur Overflow dengan Auto

```
div {
  width: 200px;
  height: 100px;
  overflow: auto;
}
```

###  Contoh 2: Mengatur Overflow Horizontal dan Vertikal

```
div {
  overflow-x: hidden;
  overflow-y: scroll;
}
```

###  Contoh 3: Mengatur Posisi Gambar ke Kiri

```
img {
  float: left;
}
```

###  Contoh 4: Mengatur Posisi Gambar ke Kanan

```
img {
  float: right;
}
```

###  Contoh 5: Menggunakan Clearfix untuk Memperbaiki Tata Letak 

```
.clearfix::after {
  content: "";
  clear: both;
  display: table;
}
```

## Security and Privacy

Pengaturan tampilan yang kurang tepat dapat menyebabkan sebagian konten tidak terlihat atau sulit diakses.


## Technical Summary
Overflow mengatur perilaku konten yang melebihi batas elemen, sedangkan Float mengatur posisi elemen dan aliran konten di sekitarnya. Properti Clear dan teknik Clearfix membantu mengendalikan tata letak elemen yang menggunakan Float.


## Spesifications

Overflow mengatur perilaku konten yang melebihi batas elemen, sedangkan Float mengatur posisi elemen dan aliran konten di sekitarnya. Properti Clear dan teknik Clearfix membantu mengendalikan tata letak elemen yang menggunakan Float.


## Compability

| Platform | Keterangan |
|---|---|
| HTML | Struktur elemen halaman web. |
| Web Browsers | Menampilkan halaman web dengan CSS. |


## Reference

W3Schools. (n.d.). CSS overflow. https://www.w3schools.com/css/css_overflow.asp

W3Schools. (n.d.). CSS overflow-x and overflow-y. https://www.w3schools.com/css/css_overflow-x.asp

W3Schools. (n.d.). CSS float. https://www.w3schools.com/css/css_float.asp

W3Schools. (n.d.). CSS clear and clearfix. https://www.w3schools.com/css/css_float_clear.asp
