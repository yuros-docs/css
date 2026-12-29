---
date: 2026-12-24T09:00:00+07:00
title: "CSS Display & Visibility"
group: "CSS Layout"
sorts: 7
terms: "programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi CSS Display dan Visibility (menyembunyikan elemen) beserta 5 contoh kode dan penjelasannya."
---

## General

**Artinya:** Properti `display` menentukan jenis kotak tata letak (*layout box*) elemen, sedangkan `visibility` mengatur apakah elemen terlihat secara visual atau disembunyikan.

**Untuk apa:** Digunakan untuk mengatur alur elemen di halaman (sejajar, bertumpuk, fleksibel, grid) serta menyembunyikan komponen UI tanpa atau dengan menyisakan ruang.

**Fungsinya:**
- `display`: Mengubah perilaku render elemen (`block`, `inline`, `inline-block`, `flex`, `grid`, `none`).
- `visibility`: Menyembunyikan tampilan elemen (`hidden`) sambil tetap mempertahankan ruangnya di tata letak.

## Attribute

- **Properti utama**: `display`, `visibility`
- **Nilai umum `display`**: `block`, `inline`, `inline-block`, `flex`, `grid`, `none`
- **Nilai umum `visibility`**: `visible`, `hidden`, `collapse`

## Example

### code snipet 1
Mengubah elemen menjadi `inline-block` agar bisa berdampingan sekaligus tetap menerima `padding` dan margin vertikal.

```css
.badge {
  display: inline-block;
  padding: 4px 10px;
}
```

### code snipet 2

```css
.hidden-box {
  display: none;
}
```

### code snipet 3

```css
.ghost-slot {
  visibility: hidden;
}
```

### code snipet 4

```css
.nav-bar {
  display: flex;
  gap: 16px;
  align-items: center;
}
```

### code snipet 5

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}
```

## Security and Privacy

```markdown
- **Bukan penghapus data**: `display: none` maupun `visibility: hidden` hanya menyembunyikan di layar; data tetap ada di DOM/HTML dan bisa dibaca lewat *Inspect Element*.
- **Kontrol akses di server**: Jangan mengandalkan CSS untuk menyembunyikan fitur atau informasi rahasia.
```

## Technical Summary

```markdown
`display: none` mengeluarkan elemen dari *layout tree* sehingga *reflow* terjadi saat di-toggle. Sebaliknya, `visibility: hidden` tetap menjaga geometri kotak dan hanya melewati fase *painting* untuk elemen tersebut.
```

## Spesifications

```markdown
- **Bahasa**: CSS (Cascading Style Sheets)
- **Modul**: CSS Display Module Level 3
- **Efek Animasi**: `visibility` dapat ditransisikan di akhir durasi; `display` pada CSS modern juga mendukung transisi/animasi berbasis *discrete* pada browser terbaru.
```

## Compability

```markdown
| Browser / Mesin | `display` | `visibility` | Catatan |
| :--- | :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Didukung penuh | Termasuk `flex`, `grid`, dan `none` |
| Firefox | Didukung penuh | Didukung penuh | Standar modern |
| Safari | Didukung penuh | Didukung penuh | Standar modern |
| Email Clients | Terbatas | Terbatas | `flex`/`grid` tidak konsisten di semua klien email |
```

## Reference

- Mozilla Developer Network. (n.d.). *display - CSS: Cascading Style Sheets*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/display
- W3Schools. (n.d.). *CSS layout - The display property*. W3Schools. https://www.w3schools.com/css/css_display_visibility.asp
