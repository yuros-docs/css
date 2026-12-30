---
date: 2026-12-24T09:00:00+07:00.
title: "CSS Inheritance"
group: "CSS"
sorts: 54
terms: "Styling"
owner: Mutia Irzaini Rahma
description: "Penjelasan mengenai pewarisan nilai properti pada CSS"
---

## General

Pewarisan (inheritance) pada CSS menentukan nilai suatu properti ketika elemen tidak diberi nilai secara khusus. Sebagian properti mengambil nilai dari elemen induknya, sedangkan sebagian lain kembali ke nilai awal. Dengan memahami perbedaan ini, penulisan gaya dapat dibuat lebih ringkas.

## Attribute

| Istilah | Keterangan | Contoh |
|---|---|---|
| Inherited property | Diwariskan secara bawaan | `color`, `font-family`, `font-size`, `line-height`, `text-align` |
| Non-inherited property | Tidak diwariskan secara bawaan | `border`, `margin`, `padding`, `width`, `height` |
| `inherit` | Mengambil nilai dari induk | `border: inherit;` |
| `initial` | Memakai nilai awal properti | `color: initial;` |
| `unset` | `inherit` untuk properti yang diwariskan, `initial` untuk yang lain | `color: unset;` |

## Example

### code snipet 1

Warna teks diwariskan kepada elemen anak.

```html
<style>
  div { color: green; }
</style>
<div>Harga <em>hari ini</em></div>
```

Teks di dalam `em` ikut berwarna hijau.

### code snipet 2

Garis tepi tidak diwariskan.

```html
<style>
  div { border: 2px solid black; }
</style>
<div>Pengumuman <span>penting</span></div>
```

Hanya `div` yang memiliki garis tepi.

### code snipet 3

Pewarisan dapat diminta secara eksplisit dengan `inherit`.

```html
<style>
  div  { border: 2px solid black; }
  span { border: inherit; }
</style>
<div>Pengumuman <span>penting</span></div>
```

Elemen `span` memperoleh garis tepi yang sama.

### code snipet 4

Kata kunci `initial` mengembalikan properti ke nilai awalnya.

```html
<style>
  div    { color: red; }
  strong { color: initial; }
</style>
<div>Status: <strong>aktif</strong></div>
```

Kata "aktif" tidak mengikuti warna merah, melainkan memakai warna awal (umumnya hitam pada tema terang).

### code snipet 5

Penggunaan `unset` pada dua jenis properti.

```html
<style>
  div { color: blue; }
  p   { color: red; margin: 40px; }
  p   { color: unset; margin: unset; }
</style>
<div><p>Contoh paragraf</p></div>
```

Warna paragraf menjadi biru karena diwariskan, sedangkan `margin` menjadi `0`.

## Security and Privacy

Pewarisan CSS tidak memiliki risiko keamanan secara langsung. Meskipun demikian, stylesheet dari sumber yang tidak tepercaya sebaiknya dihindari. Menyembunyikan elemen dengan CSS juga tidak melindungi data karena isinya tetap dapat dilihat pada kode halaman.

## Technical Summary

Aturan yang ditulis langsung pada suatu elemen, termasuk gaya bawaan browser, lebih diutamakan daripada nilai warisan. Sebagai contoh, warna tautan tidak otomatis mengikuti warna induknya. Untuk mengikutinya, gunakan `a { color: inherit; }`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | CSS |
| Konsep terkait | Cascade dan specificity |
| Spesifikasi acuan | CSS Cascading and Inheritance (W3C) |

## Compability

| Browser | `inherit` | `initial` | `unset` |
|---|---|---|---|
| Chrome | Ya | Ya | Ya |
| Firefox | Ya | Ya | Ya |
| Safari | Ya | Ya | Ya |
| Edge | Ya | Ya | Ya |
| Internet Explorer 11 | Ya | Tidak | Tidak |

## Reference

- Mozilla. (n.d.). *Inheritance*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/Inheritance
- World Wide Web Consortium. (n.d.). *CSS cascading and inheritance level 4*. https://www.w3.org/TR/css-cascade-4/
- W3Schools. (n.d.). *CSS inheritance*. Retrieved December 29, 2026, from https://www.w3schools.com/css/css_inheritance.asp
