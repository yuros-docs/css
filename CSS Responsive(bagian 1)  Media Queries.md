---
date: 2026-12-28T08:21:00+07:00
title: "CSS Responsive (Bagian 1) RWD Media Queries"
group: CSS
sorts: 100
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "RWD Media Queries sebuah aturan CSS untuk menyesuaikan tampilan dengan ukuran layar"
---

# RWD Media Queries

## General

Media query adalah aturan CSS yang hanya berlaku kalau syaratnya terpenuhi, misalnya lebar layar tertentu. Ditulis dengan `@media`. Lebar tempat tampilan berubah disebut breakpoint.

## Attribute

| Nama | Pengertian |
|---|---|
| `@media` | Memulai media query |
| `screen` | Berlaku untuk tampilan di layar |
| `max-width` | Berlaku kalau lebar layar maksimal sekian |
| `min-width` | Berlaku kalau lebar layar minimal sekian |
| `orientation` | Posisi layar: `portrait` atau `landscape` |

## Example

### Code Snippet 1: Warna berubah di layar kecil

```css
@media only screen and (max-width: 600px) {
  body { background-color: lightblue; }
}
```

**Penjelasan**

Latar jadi biru muda kalau lebar layar 600px atau kurang.

### Code Snippet 2: Breakpoint 600px

```css
.kotak { width: 100%; }

@media only screen and (min-width: 600px) {
  .kotak { width: 50%; }
}
```

**Penjelasan**

Di HP kotak selebar layar. Mulai 600px, lebarnya jadi setengah.

### Code Snippet 3: Dua breakpoint

```css
.grid { display: grid; grid-template-columns: 1fr; }

@media only screen and (min-width: 600px) {
  .grid { grid-template-columns: 1fr 1fr; }
}
@media only screen and (min-width: 768px) {
  .grid { grid-template-columns: 1fr 1fr 1fr; }
}
```

**Penjelasan**

1 kolom di HP, 2 kolom mulai 600px, dan 3 kolom mulai 768px.

### Code Snippet 4: Posisi layar

```css
@media only screen and (orientation: landscape) {
  body { background-color: lightyellow; }
}
```

**Penjelasan**

Latar berubah kalau lebar layar lebih besar daripada tingginya.

### Code Snippet 5: Menyembunyikan elemen

```css
@media only screen and (max-width: 600px) {
  .iklan { display: none; }
}
```

**Penjelasan**

Elemen dengan class `iklan` tidak tampil di layar kecil.

## Security and Privacy

- `display: none` hanya menyembunyikan tampilan. Isinya tetap terkirim ke perangkat pengguna.

## Technical Summary

- Pendekatan *mobile first* artinya gaya untuk HP ditulis dulu, lalu ditambah aturan `min-width` untuk layar lebih besar.
- Jumlah breakpoint boleh disesuaikan dengan kebutuhan.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Media Queries*. https://www.w3schools.com/css/css_rwd_mediaqueries.asp
