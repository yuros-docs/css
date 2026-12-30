---
date: 2026-12-24T09:00:00+07:00
title: "CSS Navigation Bar Vertical"
group: CSS
sorts: 41.2
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Navigation bar yang tersusun ke bawah"
---

## General
Vertical navbar menyusun link dari atas ke bawah, biasanya di sisi halaman.

## Attribute
- `width`: lebar navbar
- `height`: tinggi navbar
- `position`: fixed: tetap di tempat saat digulir
- `overflow`: mengatur isi yang melebihi ukuran
- `text-align`: posisi teks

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

### Navabr dasar
lebar 1340px dengan background abu-abu
```
ul { width: 200px; background: #f1f1f1; }
```

### Teks di tengah
```
ul { width: 1340px; }
li { text-align: center; }
```

### Dengan border
```
ul { width: 1340px; border: 1px solid #555; }
li { border-bottom: 1px solid #555; }
li:last-child { border-bottom: none; }
```

### Tinggi penuh
```
ul { width: 160px; height: 100%; position: fixed; overflow: auto; background: #f1f1f1; }
```

### Hover
```
ul { width: 200px; }
li a:hover { background: #555; color: white; }
```

## Security and Privacy

CSS navbar hanya mengatur tampilan. Menyembunyikan link dengan CSS tidak membatasi akses, jadi halaman privat tetap harus dilindungi di server.

## Technical Summary

Susunan ke bawah terjadi karena `li` adalah elemen blok.

## Spesifications

CSS dikembangkan dengan standar W3C dalam bentuk modul-modul terpisah.

## Compability

| Fitur | Dukungan |
|-------|----------|
| `position: fixed`: | didukung browser modern, tampilannya di ponsel |
| `:hover` | : di layar sentuh perilakunya tidak sama dengan mouse |

### Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). CSS vertical navbar. https://www.w3schools.com/css/css_navbar_vertical.asp
