---
date: 2026-12-24T09:00:00+07:00
title: "CSS Max-width"
group: "CSS Layout"
sorts: 8
terms: "styling"
owner: Alif Aswangga
description: "Dokumentasi CSS max-width untuk tata letak responsif beserta 5 contoh kode dan penjelasannya."
---

## General

**Artinya:** `max-width` adalah batas lebar maksimum yang boleh dicapai oleh sebuah elemen.

**Untuk apa:** Digunakan agar elemen tetap fleksibel menyusut di layar kecil, tetapi tidak melebar berlebihan di monitor besar atau memicu *horizontal scroll*.

**Fungsinya:** Menahan nilai `width` (atau ukuran intrinsik konten) agar tidak melebihi ambang batas yang ditentukan.

## Attribute

- **Properti utama**: `max-width`
- **Satuan umum**: `px`, `%`, `rem`, `ch`, `vw`, `max-content`, `none`
- **Properti terkait**: `width`, `min-width`, `box-sizing`

## Example

### code snipet 1
Membatasi kontainer halaman agar nyaman dibaca dan berada di tengah.

```css
.container {
  max-width: 960px;
  width: 100%;
  margin: 0 auto;
}
```

### code snipet 2
Membuat gambar responsif agar tidak meluap dari lebar pembungkusnya.

```css
img {
  max-width: 100%;
  height: auto;
}
```

### code snipet 3
Membatasi panjang baris teks artikel agar mudah dibaca (sekitar 65 karakter).

```css
.article-body {
  max-width: 65ch;
}
```

### code snipet 4
Mengombinasikan `min-width` dan `max-width` untuk rentang ukuran panel.

```css
.sidebar {
  min-width: 220px;
  max-width: 320px;
}
```

### code snipet 5
Menghapus batas lebar maksimum yang sebelumnya diterapkan.

```css
.full-bleed {
  max-width: none;
  width: 100vw;
}
```

## Security and Privacy

```markdown
- **Overflow & UI spoofing**: Konten lebar yang tidak dibatasi bisa menutupi tombol navigasi atau memicu *scroll* tak terduga.
- **Embed pihak ketiga**: Terapkan `max-width: 100%` pada `iframe` agar tidak keluar dari bingkai halaman.
```

## Technical Summary

```markdown
Saat `width` lebih besar dari `max-width`, mesin tata letak menjepit (*clamp*) lebar terhitung ke nilai `max-width`. Memakai `box-sizing: border-box` memastikan `padding` dan `border` ikut dihitung di dalam batas tersebut.
```

## Spesifications

```markdown
- **Bahasa**: CSS (Cascading Style Sheets)
- **Modul**: CSS Box Sizing / Sizing Module Level 3
- **Nilai Awal**: `none`
```

## Compability

```markdown
| Browser / Mesin | Dukungan `max-width` | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Termasuk satuan `ch`, `dvw`, dan fungsi `clamp()` |
| Firefox | Didukung penuh | Standar modern |
| Safari | Didukung penuh | Standar modern |
| Email Clients | Terbatas | Sebagian klien lama lebih stabil memakai `width` tabel |
```

## Reference

- Mozilla Developer Network. (n.d.). *max-width - CSS: Cascading Style Sheets*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/max-width
- W3Schools. (n.d.). *CSS layout - width and max-width*. W3Schools. https://www.w3schools.com/css/css_max-width.asp
