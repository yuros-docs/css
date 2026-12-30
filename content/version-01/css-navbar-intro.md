---
date: 2026-12-24T09:00:00+07:00
title: "CSS Navigation Bars"
group: CSS
sorts: 41
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Dasar membuat navigation bar"
---

## General
Navigation bar adalah daftar link untuk berpindah antar halaman. Dasarnya memakai elemen ul, li, dan a.

## Attribute
- `list-style-type`: none: menghapus bullet
- `margin dan padding`: mengatur jarak
- `display: block`: seluruh kotak link bisa diklik
- `text-decoration`: none: menghapus garis bawah
- `background-color`: warna latar

## Example
Semua contoh memakai HTML dan CSS dasar ini.
```
<ul>
  <li><a class="active" href="#">Home</a></li>
  <li><a href="#">Berita</a></li>
  <li><a href="#">Kontak</a></li>
</ul>
```
```
ul { list-style-type: none; margin: 0; padding: 0; }
li a { display: block; padding: 10px 16px; text-decoration: none; }
```

### Warna latar
memberi warna abu abu
```
ul { background-color: #f1f1f1; }
```

###  Warna teks
teks link menjadi merah
```
li a { color: red; }
```

### Efek hover
warna berubah saat kursor diatas link
```
li a.hover { background-color: #555; color: white; }
```

### Link aktif
menandai halaman yang sedang dibuka
```
li a.active { background-color: #555; color: white; }
```

### Garis pemisah
memisahkan setiap menu
```
li { border-bottom: 1px solid #ccc; }
li:last-child { border-bottom: none; }
```

## Security and Privacy

CSS navbar hanya mengatur tampilan. Menyembunyikan link dengan CSS tidak membatasi akses, jadi halaman privat tetap harus dilindungi di server.

## Technical Summary

Navbar adalah daftar HTML biasa yang tampilannya diubah dengan CSS. Bungkus dengan nav agar maknanya jelas.

## Spesifications

dikembangkan dengan standar W3C dalam bentuk modul-modul terpisah.

## Compability

| Fitur | Dukungan |
|-------|----------|
| properti dasar di atas | didukung oleh semua browser modern |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). *CSS navigation bars*. (https://www.w3schools.com/css/css_navbar.asp)
