---
date: 2026-12-24T09:00:00+07:00
title: "CSS Navigation Bar Horizontal"
group: CSS
sorts: 41.3
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Navigation bar yang tersusun menyamping"
---

## General
Horizontal navbar menyusun link berdampingan, biasanya di bagian atas halaman.

## Attribute
- `display`: flex: menyusun menu menyamping
- `float`: cara lama untuk menyamping
- `justify-content`: mengatur posisi menu
- `position: sticky`: menempel saat digulir
- `margin-left: auto`: mendorong menu ke kanan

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

### Flexbox
Menu tersusun menyamping.
```
ul { display: flex; background: #333; }
li a { color: white; }
```

### Float
Alternatif tanpa flexbox.
```
ul { overflow: hidden; background: #333; }
li { float: left; }
li a { color: white; }
```

### Menu di tengah
semua menu berada di tengah
```
ul { display: flex; justify-content: center; }
```

### Satu menu di kanan
menu kontak pindah ke kanan
```
ul { display: flex; }
li:last-child { margin-left: auto; }
```

### Sticky
Navbar menempel di atas saat halaamn di gulir.
```
ul { display: flex; position: sticky; top: 0; background: #eee; }
```

## Security and Privacy
CSS navbar hanya mengatur tampilan. Menyembunyikan link dengan CSS tidak membatasi akses, jadi halaman privat tetap harus dilindungi di server.

## Technical Summary
`position: sticky` butuh salah satu nilai posisi, misalnya top: 0.

## Spesifications
CSS dikembangkan dengan standar W3C dalam bentuk modul-modul terpisah.

## Compability

| Fitur | Dukungan |
|-------|----------|
| flexbox | didukung semua browser modern |
| `:hover` | di layar sentuh perilakunya tidak sama dengan mouse |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1:W3Schools. (n.d.). CSS horizontal navbar. https://www.w3schools.com/css/css_navbar_horizontal.asp
