---
date: 2026-12-24T09:00:00+07:00
title: "CSS Position Offsets"
group: "CSS Layout"
sorts: 9
terms: "programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi CSS Position Offsets (top, right, bottom, left) beserta 5 contoh kode dan penjelasannya."
---

## General

**Artinya:** *Position offsets* adalah properti `top`, `right`, `bottom`, dan `left` yang menentukan jarak pergeseran elemen berdasarkan mode `position`-nya.

**Untuk apa:** Digunakan untuk menempatkan lencana, tooltip, tombol aksi mengambang, atau header yang menempel saat di-scroll.

**Fungsinya:** Menggeser posisi elemen relatif terhadap acuan koordinatnya (posisi awal, leluhur ber-`position`, atau *viewport*), selama elemen tidak memakai `position: static`.

## Attribute

- **Properti offset**: `top`, `right`, `bottom`, `left`
- **Properti pemicu**: `position` (`relative`, `absolute`, `fixed`, `sticky`)
- **Properti tumpukan terkait**: `z-index`, `inset`

## Example

### code snipet 1

```css
.nudge {
  position: relative;
  top: 6px;
  left: 12px;
}
```

### code snipet 2

```css
.card {
  position: relative;
}

.card-tag {
  position: absolute;
  top: 8px;
  right: 12px;
}
```

### code snipet 3

```css
.help-fab {
  position: fixed;
  bottom: 20px;
  right: 20px;
}
```

### code snipet 4

```css
.section-header {
  position: sticky;
  top: 0;
  background: #ffffff;
}
```

### code snipet 5

```css
.backdrop {
  position: absolute;
  inset: 0;
}
```

## Security and Privacy

```markdown
- **Clickjacking & UI redress**: Elemen `fixed` atau `absolute` transparan dengan `z-index` tinggi bisa mencegat klik pengguna dari tombol asli.
- **Konten tersembunyi di luar layar**: Menggeser elemen jauh keluar *viewport* (misalnya `left: -9999px`) tidak mengamankan data sensitif.
```

## Technical Summary

```markdown
Pada `position: static` (default), offset diabaikan. Pada `relative`, offset menggeser visual tanpa mengubah ruang aslinya. Pada `absolute` dan `fixed`, elemen keluar dari alur normal dan dihitung terhadap *containing block*.
```

## Spesifications

```markdown
- **Bahasa**: CSS (Cascading Style Sheets)
- **Modul**: CSS Positioned Layout Module Level 3
- **Nilai Awal Offset**: `auto`
```

## Compability

```markdown
| Browser / Mesin | `top`/`right`/`bottom`/`left` | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Termasuk shorthand `inset` dan `sticky` |
| Firefox | Didukung penuh | Standar modern |
| Safari | Didukung penuh | `sticky` memerlukan induk tanpa `overflow: hidden` yang memblokir |
| Email Clients | Sangat terbatas | Umumnya diabaikan di banyak klien email |
```

## Reference

- Mozilla Developer Network. (n.d.). *position - CSS: Cascading Style Sheets*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/position
- W3Schools. (n.d.). *CSS layout - The position property*. W3Schools. https://www.w3schools.com/css/css_positioning.asp
