---
date: 2026-12-24T09:00:00+07:00.
title: "CSS !important"
group: "CSS"
sorts: 56
terms: "Styling"
owner: Mutia Irzaini Rahma
description: "Penggunaan aturan !important untuk menaikkan prioritas deklarasi CSS"
---

## General

`!important` memberi prioritas lebih tinggi pada satu deklarasi CSS. Deklarasi bertanda ini mengalahkan deklarasi biasa, meskipun selector lawannya memiliki specificity lebih tinggi. Sebaiknya digunakan seperlunya.

## Attribute

| Bagian | Keterangan |
|---|---|
| Penulisan | `property: value !important;` |
| Letak | Setelah nilai, sebelum titik koma |
| Cakupan | Hanya deklarasi yang diberi tanda |
| Cara menimpa | Umumnya dengan `!important` lain yang specificity-nya sama atau lebih tinggi |

## Example

### code snipet 1

Mengalahkan selector ID.

```html
<style>
  p     { color: green !important; }
  #info { color: red; }
</style>
<p id="info">Teks ini hijau</p>
```

### code snipet 2

Mengalahkan inline style.

```html
<style>
  p { background-color: yellow !important; }
</style>
<p style="background-color: orange;">Latar kuning</p>
```

### code snipet 3

Sama-sama `!important`, specificity yang lebih tinggi menang.

```html
<style>
  p     { color: red !important; }
  .info { color: blue !important; }
</style>
<p class="info">Teks ini biru</p>
```

### code snipet 4

Menjaga tampilan tombol tautan.

```html
<style>
  a.tombol { color: white !important; background: gray !important; }
  #menu a  { color: red; background: yellow; }
</style>
<div id="menu"><a class="tombol" href="#">Kirim</a></div>
```

Teks tetap putih dengan latar abu-abu.

### code snipet 5

Mengurangi animasi sesuai preferensi pengguna.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation: none !important;
    transition: none !important;
  }
}
```

## Security and Privacy

`!important` tidak menimbulkan risiko keamanan secara langsung. Namun, CSS dari pihak ketiga dapat memakainya untuk memaksa menyembunyikan atau mengubah elemen penting, sehingga sumbernya perlu diperiksa.

## Technical Summary

- Pemakaian berlebihan membuat stylesheet sulit dibaca dan di-debug.
- Utamakan perbaikan selector atau urutan aturan terlebih dahulu.
- Pemakaian yang wajar antara lain menimpa gaya CMS yang tidak dapat diubah dan menghormati preferensi aksesibilitas.
- `!important` tidak selalu menang: `!important` dari gaya pengguna atau bawaan browser lebih diutamakan daripada milik pembuat halaman.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | CSS |
| Konsep terkait | Cascade, specificity, `@layer` |
| Spesifikasi acuan | CSS Cascading and Inheritance (W3C) |

## Compability

| Teknologi | Mendukung `!important`? | Catatan |
|---|---|---|
| Sass / SCSS | Ya | diteruskan ke CSS hasil kompilasi |
| Tailwind CSS v2 | Ya | opsi `important` di konfigurasi |
| React inline style | Tidak secara langsung | gunakan class CSS |
| JavaScript | Ya | `style.setProperty(nama, nilai, 'important')` |

## Reference

- Mozilla. (n.d.). *!important*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/important
- World Wide Web Consortium. (n.d.). *CSS cascading and inheritance level 4*. https://www.w3.org/TR/css-cascade-4/
- W3Schools. (n.d.). *CSS !important rule*. Retrieved December 29, 2026, from https://www.w3schools.com/css/css_important.asp
