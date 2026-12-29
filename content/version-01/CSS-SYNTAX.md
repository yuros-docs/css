---
date: 2026-12-24T09:00:00+07:00
title: "CSS SYNTAX"
group: "Web Programming"
sorts: 3
terms: "web design"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi aturan penulisan sintaks CSS, struktur selector dan declaration block, serta contoh selektor elemen, class, dan ID."
---

## General
CSS Syntax merupakan aturan penulisan kode CSS. Sebuah aturan CSS terdiri dari dua bagian utama, yaitu *selector* dan *declaration block*.

*Selector* menentukan elemen HTML yang ingin diberi gaya, sedangkan *declaration block* berisi satu atau beberapa deklarasi di dalam kurung kurawal (`{ }`). Setiap deklarasi terdiri dari *property* dan *value* yang dipisahkan titik dua (`:`), dan antar-deklarasi dipisahkan titik koma (`;`).

## Attribute
- **Selector:** Penarget elemen HTML (contoh: `p`, `h1`, `.judul`, `#utama`, `button`).
- **Declaration Block:** Blok `{ ... }` yang memuat kumpulan deklarasi.
- **Property:** Nama atribut gaya yang diubah.
- **Value:** Nilai yang diterapkan pada *property*.

## Example

### code snippet 1
Selector `p` digunakan untuk mengubah warna teks paragraf menjadi biru.
```
p {
  color: blue;
}
```

### code snippet 2
Mengubah warna judul menjadi merah dan meletakkannya di tengah.CSS

```
h1 {
  color: red;
  text-align: center;
}
```

### code snippet 3
Mengatur tampilan elemen HTML yang memiliki class judul.

```
judul {
  font-size: 24px;
  color: green;
}
```

### code snippet 4
Mengatur latar belakang dan jarak bagian elemen yang memiliki ID utama.

```
#utama {
  background-color: lightblue;
  padding: 20px;
}
```

### code snippet 5
Mengatur warna latar belakang, warna teks, ukuran tulisan, dan garis tepi tombol.

```
button {
  background-color: blue;
  color: white;
  font-size: 16px;
  border: none;
}
```

## Security and Privacy
Gunakan penamaan class dan ID yang deskriptif namun tidak mengekspos informasi sensitif atau struktur internal sistem yang tidak perlu.Hindari penggunaan selektor yang terlalu kompleks atau berulang pada dokumen besar untuk menjaga performa rendering.

## Technical Summary
Urutan spesifisitas dasar pada contoh ini: ID selector (#utama) memiliki bobot lebih tinggi daripada class selector (.judul), yang lebih tinggi daripada type selector (p, h1, button).

## Specifications
|Aspek|Spesifikasi|
|---------|--------|
|Pemisah Property–Value|Titik dua (```:```)|
|Pemisah Deklarasi|Titik koma (```;```)|
|Pembungkus Blok|Kurung kurawal (```{ }```)|
|Prefix Class Selector|Titik (```.```)|
|Prefix ID Selector|Tanda pagar (```#```)|

## Compatibility
|Teknologi / Lingkungan|Status|Catatan|
|--------|---------|--------|
|Type / Element Selector|Didukung penuh|Kompatibel di semua versi CSS dan browser|
|Class Selector (```.class```)|Didukung penuh|Dapat dipakai berulang pada banyak elemen|
|ID Selector (```#id```)|Didukung penuh|Idealnya unik per halaman HTML|
|Preprocessor (Sass/SCSS)|Didukung|Mengadopsi sintaks blok dan selektor yang selaras|

## Reference
- Mozilla Developer Network. (2024). CSS syntax. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax
- W3Schools. (2024). CSS Syntax. Refsnes Data. https://www.w3schools.com/css/css_syntax.asp
