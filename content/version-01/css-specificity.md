---
date: 2026-12-24T09:00:00+07:00.
title: "CSS Specificity (CSS Specificity and CSS Specificity Hierachy)"
group: "CSS"
sorts: 55 
terms: "Styling"
owner: Mutia Irzaini Rahma
description: "Cara CSS menentukan aturan yang berlaku melalui specificity dan hierarkinya"
---

## General

Specificity adalah cara browser menentukan deklarasi mana yang dipakai ketika beberapa aturan CSS mengatur properti yang sama pada satu elemen. Selector dengan bobot lebih tinggi akan menang. Jika bobotnya sama, aturan yang ditulis paling akhir yang berlaku.

## Attribute

Bobot ditulis dalam format X-Y-Z: X jumlah ID, Y jumlah class, atribut, dan pseudo-class, Z jumlah elemen dan pseudo-element. Angka dibandingkan dari kiri ke kanan.

| Tingkatan | Contoh | Bobot |
|---|---|---|
| Inline style | `style="color: pink;"` | Mengalahkan semua selector di stylesheet |
| ID | `#navbar` | 1-0-0 |
| Class, atribut, pseudo-class | `.test`, `[type="text"]`, `:hover` | 0-1-0 |
| Elemen, pseudo-element | `h1`, `::before` | 0-0-1 |
| Universal, `:where()` | `*`, `:where(.menu)` | 0-0-0 |

Contoh perhitungan: `ul#nav li.active a` memiliki 1 ID, 1 class, dan 3 elemen, sehingga bobotnya **1-1-3**.

## Example

### code snipet 1

Class mengalahkan elemen.

```html
<style>
  .info { color: green; }
  p     { color: red; }
</style>
<p class="info">Teks ini hijau</p>
```

### code snipet 2

ID mengalahkan class.

```html
<style>
  #judul { color: blue; }
  .info  { color: green; }
</style>
<p id="judul" class="info">Teks ini biru</p>
```

### code snipet 3

Gabungan elemen dan ID lebih berat daripada ID saja.

```html
<style>
  p#judul { color: orange; }  /* 1-0-1 */
  #judul  { color: blue; }    /* 1-0-0 */
</style>
<p id="judul">Teks ini oranye</p>
```

### code snipet 4

Bobot sama, aturan terakhir menang.

```html
<style>
  h1 { background-color: yellow; }
  h1 { background-color: red; }
</style>
<h1>Latar merah</h1>
```

### code snipet 5

Inline style mengalahkan selector ID.

```html
<style>
  #judul { color: blue; }
</style>
<p id="judul" style="color: purple;">Teks ini ungu</p>
```

## Security and Privacy

Specificity tidak menimbulkan risiko keamanan secara langsung. Namun, CSS dari pihak ketiga dapat menimpa tampilan penting, misalnya menyembunyikan peringatan, sehingga sumbernya perlu dipercaya.

## Technical Summary

- Deklarasi `!important` mengalahkan deklarasi biasa, termasuk inline style biasa. Gunakan seperlunya.
- `:is()`, `:not()`, dan `:has()` mengambil bobot dari argumen yang paling spesifik.
- Antara stylesheet eksternal dan `<style>` dengan selector yang sama, pemenangnya ditentukan oleh urutan pemuatan, bukan oleh jenis filenya.
- Utamakan class agar aturan mudah ditimpa bila diperlukan.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | CSS |
| Konsep terkait | Cascade, inheritance, cascade layers (`@layer`) |
| Spesifikasi acuan | Selectors Level 4 (W3C) |

## Compability

| Teknologi | Mengikuti specificity CSS? | Catatan |
|---|---|---|
| Sass / SCSS | Ya | Nesting yang dalam menaikkan bobot |
| Bootstrap | Ya | Dapat ditimpa dengan selector setara yang dimuat setelahnya |
| Tailwind CSS | Ya | Sebagian besar utility berupa satu class |
| CSS Modules | Ya | Nama class diubah, cara hitung bobot tetap |

## Reference

- Mozilla. (n.d.). *Specificity*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity
- World Wide Web Consortium. (n.d.). *Selectors level 4*. https://www.w3.org/TR/selectors-4/
- W3Schools. (n.d.). *CSS specificity*. Retrieved December 29, 2026, from https://www.w3schools.com/css/css_specificity.asp
- W3Schools. (n.d.). *CSS specificity hierarchy*. Retrieved December 29, 2026, from https://www.w3schools.com/css/css_specificity_hierarchy.asp
