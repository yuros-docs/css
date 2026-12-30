---
date: 2026-12-24T09:00:00+07:00
title: "CSS Advance Dropdowns"
group: CSS
sorts: 42
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Variasi dropdown lanjutan"
---

## General
Advanced dropdown adalah variasi dropdown, misalnya rata kanan, berisi gambar, atau berada di navbar.

## Attribute
`right: 0`: isi terbuka ke arah kiri
`bottom: 100%`: isi muncul ke atas
`:focus-within`: aktif saat bagian dalamnya terfokus
`width`: ukuran gambar
`display`: flex: menyusun navbar

## Example
Semua contoh memakai HTML dan CSS dasar ini.
```
<div class="dropdown">
  <button class="tombol">Menu</button>
  <div class="isi">
    <a href="#">Profil</a>
    <a href="#">Jadwal</a>
  </div>
</div>
```
```
.dropdown { position: relative; display: inline-block; }
.isi { display: none; position: absolute; min-width: 160px; background: #f9f9f9; z-index: 1; }
.isi a { display: block; padding: 10px; text-decoration: none; }
.dropdown:hover .isi { display: block; }
```

### Rata kanan
menu tidak keluar dari sisi kanan layar
```
.dropdown { float: right; }
.isi { right: 0; }
```

### Muncul ke atas
```
.dropdown { margin-top: 100px; }
.isi { bottom: 100%; }
```

### Gambar dalam dropdown
```
<div class="dropdown">
  <button class="tombol">Foto</button>
  <div class="isi">
    <img src="foto.jpg" alt="Pemandangan" width="200">
  </div>
</div>
```

### Dropdown di navbar
menjadi salah satu item navbar
```
<nav style="display:flex; gap:16px; background:#eee">
  <a href="#">Home</a>
  <div class="dropdown">
    <button class="tombol">Menu</button>
    <div class="isi"><a href="#">Profil</a></div>
  </div>
</nav>
```

### Bisa dibuka dengan keyboard
Menu tetap terbuka saat dijelajahi dengan tombol Tab.
```
.dropdown:focus-within .isi { display: block; }
```
## Security and Privacy
Isi dropdown yang disembunyikan tetap ada di HTML dan bisa dilihat siapa saja. Jangan menaruh data rahasia di sana.

## Technical Summary
Dropdown lanjutan memakai prinsip yang sama, hanya posisi, isi, atau pemicunya yang diubah.


## Spesifications
CSS dikembangkan dengan standar W3C dalam bentuk modul-modul terpisah.

## Compability

| Fitur | Dukungan |
|-------|----------|
| flexbox | didukung semua browser modern |
| `:hover` | di layar sentuh tidak sama perilakunya dengan mouse |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3Schools. (n.d.). CSS advanced dropdowns. https://www.w3schools.com/css/css_dropdowns_advanced.asp
