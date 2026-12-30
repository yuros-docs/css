---
date: 2026-12-26T16:17:00+07:00
title: "CSS Attribute Selectors - Advanced"
group: "CSS"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan lanjutan Attribute Selectors pada CSS"
---

## General

Selain pencocokan atribut dasar, CSS juga mendukung penggunaan **CSS Attribute Selectors tingkat lanjut** (*advanced*) untuk kasus yang lebih spesifik. Contohnya seperti membuat pencocokan nilai menjadi tidak peka huruf besar/kecil (*case-insensitive*), menggabungkan beberapa atribut sekaligus, atau mengombinasikannya dengan *pseudo-class* dan *combinator*.

Teknik lanjutan ini sangat berguna saat kita harus memberi gaya pada elemen HTML dinamis (seperti hasil dari CMS atau *framework*) tanpa perlu mengubah struktur HTML-nya secara manual.

## Attribute

Berikut fitur lanjutan yang sering dipakai pada *attribute selector*:

- **Case-Insensitive Flag (`i`):** `[attr="nilai" i]` — mengabaikan perbedaan huruf besar dan kecil saat mencocokkan nilai atribut.
- **Case-Sensitive Flag (`s`):** `[attr="nilai" s]` — memaksa pencocokan harus peka terhadap huruf besar/kecil.
- **Multiple Attribute Selectors:** `input[type="text"][required]` — memilih elemen yang sekaligus memenuhi lebih dari satu kondisi atribut.
- **Kombinasi dengan Pseudo-Class:** `a[href^="https"]:hover` — memberi efek interaktif khusus hanya pada elemen yang atributnya cocok.

## Example

### code snipet 1

Pencocokan nilai atribut yang tidak peka huruf besar/kecil menggunakan flag **`i`**:

```css
a[href$=".pdf" i] {
  color: #b91c1c;
  font-weight: bold;
}
```

### code snipet 2

Menggabungkan dua *attribute selector* sekaligus untuk memilih input teks yang wajib diisi:

```css
input[type="text"][required] {
  border: 2px solid #dc2626;
  background-color: #fef2f2;
}
```

### code snipet 3

Menggabungkan *attribute selector* dengan *pseudo-class* `:not()` untuk memberi gaya pada link yang **bukan** link internal:

```css
a[href^="http"]:not([href*="example.com"]) {
  padding-right: 16px;
  color: #0b6efd;
}
```

### code snipet 4

Memakai *attribute selector* dengan `data-*` untuk mengatur tampilan *badge* status secara dinamis:

```css
[data-status="success"] {
  background-color: #dcfce7;
  color: #166534;
}

[data-status="error"] {
  background-color: #fee2e2;
  color: #991b1b;
}
```

### code snipet 5

Kombinasi *attribute selector* dengan *pseudo-element* `::after` untuk menambahkan label otomatis di samping link PDF:

```css
a[href$=".pdf" i]::after {
  content: " (PDF)";
  font-size: 0.85em;
  color: #6b7280;
}
```

## Security and Privacy

- **Hati-hati dengan Atribut `data-*`:** Jangan menyimpan informasi sensitif (seperti token atau kata sandi) di dalam atribut `data-*` hanya untuk keperluan *styling*, karena nilainya tetap terbuka di kode sumber HTML.
- **Penanda Link Eksternal:** Kombinasi `a[href^="http"]:not(...)` membantu pengguna mengenali link yang mengarah ke situs luar sebelum mereka mengkliknya.

## Technical Summary

- Menambahkan beberapa `[attr]` tanpa spasi berarti seluruh syarat atribut tersebut harus terpenuhi oleh satu elemen yang sama.
- Flag `i` (*case-insensitive*) sangat membantu untuk mencocokkan ekstensi file seperti `.PDF`, `.Pdf`, atau `.pdf` hanya dengan satu aturan CSS.
- *Attribute selector* memiliki bobot spesifisitas yang sama dengan *class selector* (`.class`), yaitu `0,1,0`.

## Spesifications

- Kategori: CSS Selectors — Advanced.
- Teknologi: CSS Selectors Level 4.
- Fitur utama: flag `i` / `s`, *chaining* atribut, kombinasi `:not()`, `::after`, dan atribut `data-*`.

## Compability

| Fitur Lanjutan | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| Multiple `[attr][attr]` | Ya | Ya | Ya | Ya |
| Flag `i` (*case-insensitive*) | Ya | Ya | Ya | Ya |
| Kombinasi `:not()` & `::after` | Ya | Ya | Ya | Ya |

## Reference

- W3Schools. (2026). *CSS Attribute Selectors - Advanced*. Diambil 26 Desember 2026, dari [https://www.w3schools.com/css/css_attribute_selectors_advanced.asp]
