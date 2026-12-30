---
date: 2026-12-26T16:15:00+07:00
title: "CSS Attribute Selectors"
group: "CSS"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Attribute Selectors pada CSS"
---

## General

*Attribute selectors* di CSS dipakai untuk memilih dan memberi gaya (*styling*) pada elemen HTML berdasarkan keberadaan atau nilai dari atribut tertentu — misalnya `target`, `type`, `title`, atau `href`.

Dengan teknik ini, kita tidak perlu repot menambahkan banyak `class` atau `id` baru di HTML hanya untuk membedakan elemen seperti link eksternal, input formulir, atau gambar dengan judul tertentu.

## Attribute

Berikut operator *attribute selector* yang paling sering dipakai di CSS:

- **`[attribute]`** — memilih semua elemen yang memiliki atribut tersebut.
- **`[attribute="value"]`** — memilih elemen yang nilai atributnya sama persis.
- **`[attribute~="value"]`** — memilih elemen yang nilai atributnya mengandung kata tertentu (dipisahkan spasi).
- **`[attribute|="value"]`** — memilih elemen yang nilainya diawali dengan kata tersebut (boleh diikuti tanda hubung `-`).
- **`[attribute^="value"]`** — memilih elemen yang nilai atributnya **dimulai** dengan teks tertentu.
- **`[attribute$="value"]`** — memilih elemen yang nilai atributnya **diakhiri** dengan teks tertentu.
- **`[attribute*="value"]`** — memilih elemen yang nilai atributnya **mengandung** potongan teks tertentu di mana saja.

## Example

### code snipet 1

Memilih semua tag `<a>` yang punya atribut `target`:

```css
a[target] {
  background-color: yellow;
}
```

### code snipet 2

Memilih tag `<a>` yang nilai atribut `target`-nya sama persis dengan `_blank`:

```css
a[target="_blank"] {
  color: red;
  font-weight: bold;
}
```

### code snipet 3

Memilih elemen yang nilai atribut `title`-nya mengandung kata `"flower"` (dipisahkan spasi) memakai `~=`:

```css
[title~="flower"] {
  border: 5px solid green;
}
```

### code snipet 4

Memilih elemen berdasarkan awalan (`^=`) atau akhiran (`$=`) nilai atribut, misalnya link PDF atau link HTTPS:

```css
a[href^="https"] {
  color: green;
}

a[href$=".pdf"] {
  padding-right: 18px;
  font-style: italic;
}
```

### code snipet 5

Memberi gaya pada elemen `<input>` formulir tanpa menambahkan `class` tambahan:

```css
input[type="text"] {
  width: 200px;
  padding: 6px;
  background-color: #f4f4f4;
}

input[type="submit"] {
  background-color: #04aa6d;
  color: white;
  border: none;
  padding: 8px 16px;
  cursor: pointer;
}
```

## Security and Privacy

- **Seleksi Eksplisit pada Input Formulir:** Menggunakan `input[type="password"]` atau `input[type="email"]` membantu memastikan tampilan kolom sensitif tetap konsisten dan mudah dikenali oleh pengguna.
- **Tautan Eksternal yang Jelas:** Dengan `a[target="_blank"]`, kita bisa memberi penanda visual agar pengguna tahu link tersebut akan membuka tab baru.

## Technical Summary

- *Attribute selectors* sangat membantu untuk menjaga kode HTML tetap bersih dari `class` yang berlebihan.
- Secara default di HTML, pencocokan nama atribut tidak peka huruf besar/kecil (*case-insensitive*), sedangkan nilainya bisa berbeda tergantung jenis atributnya.
- Kita bisa menambahkan huruf **`i`** sebelum tanda kurung tutup (contoh: `a[href$=".pdf" i]`) jika ingin pencocokan nilai menjadi *case-insensitive*.

## Spesifications

- Kategori: CSS Selectors.
- Teknologi: CSS3 / Selectors Level 3 & 4.
- Simbol utama: `[]`, `=`, `~=`, `|=`, `^=`, `$=`, `*=`.

## Compability

| Selector | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| `[attr]`, `[attr="val"]` | Ya | Ya | Ya | Ya |
| `[attr^="val"]`, `[attr$="val"]`, `[attr*="val"]` | Ya | Ya | Ya | Ya |
| Case-insensitive flag `i` | Ya | Ya | Ya | Ya |

## Reference

- W3Schools. (2026). *CSS Attribute Selectors*. Diambil 26 Desember 2026, dari [https://www.w3schools.com/css/css_attribute_selectors.asp]
