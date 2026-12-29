---
date: 2026-12-29T09:00:00+07:00
title: CSS Align
group: CSS
sorts: 35
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi CSS bagian Align . Berisi fitur-fitur/properti yang dimiliki serta penjelasan dan juga contoh.
---

## General
Bagian Materi Align :
A.) Center Align :
Dengan CSS, Anda dapat memusatkan elemen (secara horizontal, vertikal, atau keduanya) dengan beberapa metode, tergantung pada jenis elemennya.
1.) Perataan Horizontal :
Ada beberapa cara untuk menyelaraskan elemen secara horizontal:
- Margin: auto : Pusatkan elemen blok.
- Text-align: center : Ratakan teks di dalam elemen.
- Mengambang atau posisi : Penyelarasan kiri/kanan.

2.) Perataan Vertikal :
Pemusatan vertikal dapat dicapai menggunakan teknik tata letak modern:

- Flexbox : Gunakan align - items : center
- Kisi-kisi : Gunakan place - items : center
- Posisi + Transformasi : Digunakan untuk elemen dengan dimensi yang tidak diketahui.

B.) Horizontal Align :

1.) Center Align Block Elements :
Gunakan margin: auto;., untuk memusatkan elemen tingkat blok (seperti <div>) secara horizontal. 
Selain itu, tentukan juga nilai width untuk elemen tersebut, tujuannya yaitu untuk mencegah widht meluas hingga ke tepi wadahnya.
Catatan: Penyelarasan tengah tidak berpengaruh pada elemen tingkat blok jika width properti tersebut tidak diatur (atau diatur ke 100%).
2.) Center Align Text : 
Untuk memusatkan teks di dalam elemen tingkat blok, gunakan text-align: center;
3.) Center Align an Image :
Untuk memusatkan gambar, atur margin-left dan margin-right menjadi auto, dan juga ubah gambar menjadi sebuah blok elemen.
4.) Left and Right Align - Using position :
Metode lain untuk menyelaraskan elemen adalah dengan menggunakan position: absolute;.
Catatan: Elemen yang diposisikan secara absolut dikeluarkan dari alur normal, dan dapat tumpang tindih dengan elemen lain.
5.) Left and Right Align - Using Float :
Metode lain untuk menyelaraskan elemen ke kiri atau kanan adalah dengan menggunakan properti : float.

C.) Vertical Align 

1.) Center Align with Flexbox :
Dengan CSS flexbox, Anda dapat memusatkan elemen, baik secara horizontal maupun vertikal, di dalam kontainer flex.
Kontainer flex dengan kedua properti  seperti justify-content dan align-items akan menyelaraskan item di tengah (pada kedua sumbu):

2.) Center Align with Grid : 
Dengan CSS grid, Pengguna dapat memusatkan elemen, baik secara horizontal maupun vertikal, di dalam wadah grid.
- Kontainer grid dengan place-items properti yang diatur ke tengah akan menyelaraskan item di tengah (pada kedua sumbu).
- Center Align with position and transform:
Jika pengguna berurusan dengan elemen-elemen yang dimensinya tidak diketahui atau dinamis, teknik umum yang digunakan adalah position: absolute; lalu menggabungkannya dengan transform: translate(); ke pusat dari elemen.

## Attribute
- margin: auto - Pusatkan elemen blok
- text-align: center - Ratakan teks di dalam elemen
- mengambang atau posisi - Penyelarasan kiri/kanan
- margin: auto;(,)  - Untuk memusatkan elemen tingkat blok (seperti <div>) secara horizontal.
- text-align: center;  - Untuk memusatkan teks di dalam elemen tingkat blok
- float : Untuk menyelaraskan elemen ke kiri atau kanan

## Example
###  Code Snipet 1 : Kode CSS Bagian Align 
```
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```
###  Code Snipet 2 : Kode CSS Horizontal Align Bagian Center Align an Image 
```
img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 50%;
}
```

###  Code Snipet 3 : Kode Dasar CSS Horizontal Align Bagian Center Align Text
```
p {
  text-align: center;
}
```
###  Code Snipet 4 : Kode CSS Vertical Align Bagian Center Align with Flexbox
```
center {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100px;
  border: 4px solid green;
}
```
###  code snipet 5 : Kode CSS Vertical Align Bagian Center Align With Grid
```
center {
  display: grid;
  place-items: center;
  height: 200px;
  border: 3px solid green;
}
```
## Privacy and Security 
CSS Injection & Data Exfiltration: Jika aplikasi mengizinkan pengguna mengatur nilai perataan tata letak kustom (custom themes/widgets) tanpa validasi allowlist, injeksi CSS dapat dimanfaatkan untuk menyisipkan selektor atribut atau URL tracking guna mencuri data sensitif.

## Technical Summary
- Align-items :	Mengatur perataan bawaan untuk semua item anak.
- Justify-content : Mendistribusikan ruang antar konten di dalam wadah

## Spesifications
- Modul Penyelarasan Kotak CSS Level 3
- Modul Tata Letak Kotak Fleksibel CSS Level 1
  
## Compability
| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| Edge 20 | Didukung  | Align Items didukung Edge sejak versi tersebut |
| Chrome 29 | Didukung | Align Items didukung Chrome sejak versi tersebut |


## Reference

- W3schools. (2026). CSS_Align. https://www.w3schools.com/css/css_align.asp
- DeveloperMozilla. (2026). CSS_Align. https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items
