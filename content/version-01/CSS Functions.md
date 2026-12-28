---
date: 2026-12-28T19:20:00+07:00
title: "CSS Functions"
group: "CSS"
sorts: 85
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap CSS Functions dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup tabel fungsi matematika, warna, transformasi, dan referensi beserta 5 contoh kode."
---

## General

**CSS Functions** adalah fungsi bawaan CSS yang digunakan sebagai nilai untuk berbagai properti CSS guna melakukan perhitungan dinamis, manipulasi warna, transformasi bentuk, pembuatan gradien, hingga pengambilan nilai atribut HTML. Format penulisannya selalu berupa nama fungsi yang diikuti tanda kurung berisi argumen, contoh: `calc(100% - 50px)`.

## Attribute

Berikut daftar fungsi CSS yang paling sering digunakan berdasarkan referensi W3Schools:

| Function | Description | 
| --- | --- | 
| `calc()` | Melakukan perhitungan matematika (`+`, `-`, `*`, `/`) untuk menentukan nilai properti CSS. | 
| `min()` | Memilih nilai terkecil dari daftar nilai yang dipisahkan koma. |
| `max()` | Memilih nilai terbesar dari daftar nilai yang dipisahkan koma. | 
| `clamp()` | Membatasi suatu nilai di antara batas minimum dan batas maksimum. |
| `var()` | Menyisipkan nilai dari *custom property* (variabel CSS). |
| `rgb()` / `rgba()` | Mendefinisikan warna menggunakan model *Red-Green-Blue* (dan *Alpha* untuk transparansi). | 
| `hsl()` / `hsla()` | Mendefinisikan warna berdasarkan *Hue*, *Saturation*, dan *Lightness* (serta *Alpha*). |
| `linear-gradient()` | Membuat gambar latar berupa gradien warna lurus. |
| `attr()` | Mengambil nilai dari suatu atribut pada elemen HTML yang dipilih (umumnya pada `content`). | 
| `url()` | Memuat sumber daya eksternal seperti gambar latar atau file font. |

## Example

Berikut lima contoh sederhana penggunaan **CSS Functions**:

### code snipet 1

Menggunakan `calc()` untuk menghitung lebar elemen secara fleksibel:

```
.sidebar-layout {
  position: absolute;
  left: 50px;
  width: calc(100% - 100px);
  border: 1px solid black;
  background-color: #ffe4b5;
  padding: 10px;
}
```

### code snipet 2

Menggunakan `min()` dan `max()` untuk membuat lebar responsif tanpa *media query*:

```
.box-min {
  background-color: #87cefa;
  width: min(50%, 300px);
  padding: 15px;
}

.box-max {
  background-color: #90ee90;
  width: max(50%, 300px);
  padding: 15px;
}
```

### code snipet 3

Menggunakan `clamp()` untuk ukuran huruf responsif (*fluid typography*):

```
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
  color: #1e3a8a;
}
```

### code snipet 4

Menggunakan `linear-gradient()` dan `rgba()` untuk latar belakang dan efek transparansi:

```
.hero {
  background: linear-gradient(90deg, rgba(30, 144, 255, 0.9), rgba(0, 206, 209, 0.8));
  color: white;
  padding: 40px;
}
```

### code snipet 5

Menggunakan `attr()` untuk menampilkan URL tautan di sebelah teks saat dicetak atau ditampilkan:

```
a::after {
  content: " (" attr(href) ")";
  font-size: 0.85em;
  color: #555;
}
```

## Security and Privacy

* **Validasi Argumen `url()`:** Pastikan URL yang dimuat melalui `url()` berasal dari sumber tepercaya untuk menghindari risiko pemuatan aset eksternal yang tidak aman (*mixed content* atau *tracking pixel*).
* **Hati-hati dengan `attr()`:** Jangan menampilkan atribut HTML yang berisi data sensitif melalui *pseudo-element* `::after` / `::before` karena akan terlihat oleh pengguna.

## Technical Summary

* **Aturan Spasi pada `calc()`:** Operator penjumlahan (`+`) dan pengurangan (`-`) di dalam `calc()` **wajib** diberi spasi di kiri dan kanannya (contoh: `100% - 20px`, bukan `100%-20px`).
* **Pencampuran Satuan:** `calc()`, `min()`, `max()`, dan `clamp()` dapat menggabungkan berbagai satuan sekaligus seperti `%`, `px`, `em`, `rem`, dan `vw`.

## Spesifications

* **Spesifikasi W3C:** CSS Values and Units Module Level 4, CSS Color Module Level 4, dan CSS Images Module Level 3.
* **Kategori Utama:** Matematika (`calc`, `min`, `max`, `clamp`), Warna (`rgb`, `hsl`), Gambar (`url`, `linear-gradient`), dan Referensi (`var`, `attr`).

## Compability

| Fungsi | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | --- | --- | --- |--- |
| **`calc()`** | 26+ | 12+ | 16+ | 7+ | 15+ |
| **`min()`, `max()`, `clamp()`** | 79+ | 79+ | 75+ | 13.1+ | 66+ |
| **`linear-gradient()`** | 26+ | 12+ | 16+ | 6.1+ | 12.1+ |

## Reference

* MDN Web Docs. (n.d.). *CSS value functions*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Functions
* W3Schools. (n.d.). *CSS Functions*. https://www.w3schools.com/css/css_functions.asp
