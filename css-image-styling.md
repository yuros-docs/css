---
date: 2026-12-28T12:40:00+07:00
title: "CSS Image Styling (Styling, Effects, Hover Overlays)"
group: "CSS"
sorts: 50
terms: "styling"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap mengenai teknik penataan gambar di CSS, meliputi styling dasar, responsivitas, efek filter, dan animasi hover overlay."
---

## General
CSS (*Cascading Style Sheets*) menyediakan berbagai properti untuk memanipulasi tampilan, tata letak, dan interaktivitas elemen gambar (`<img>`) pada halaman web. Melalui CSS Image Styling, pengembang dapat mengatur bentuk sudut gambar, menambahkan bingkai (*border*), memastikan gambar menyesuaikan ukuran layar secara responsif, menerapkan efek visual seperti *blur* atau *grayscale*, hingga membuat efek *hover overlay* (lapisan teks atau warna yang muncul saat kursor diarahkan ke atas gambar).

Penggunaan CSS dapat menata gambar dengan CSS lebih praktis dan mudah disesuaikan daripada mengubah berkas gambar asli lewat aplikasi penyunting foto, sebab tampilannya dapat berubah secara langsung mengikuti tindakan pengguna atau dimensi layar perangkat (*responsive design*).

## Attribute
Berikut adalah properti-properti utama CSS yang digunakan dalam *image styling*, efek visual, dan *hover overlay*:

- **`border-radius`**: Mengatur tingkat kelengkungan sudut gambar (misalnya `8px` untuk sudut membulat atau `50%` untuk membentuk lingkaran).
- **`border` & `padding`**: Menambahkan garis tepi dan jarak dalam pada gambar untuk menciptakan efek *thumbnail*.
- **`box-shadow`**: Memberikan efek bayangan di belakang elemen gambar agar terlihat lebih menonjol.
- **`max-width` & `height`**: Mengatur dimensi gambar agar responsif mengikuti lebar kontainer induknya tanpa merusak rasio aspek.
- **`object-fit`**: Menentukan bagaimana gambar harus diubah ukurannya agar sesuai dengan kontainernya (nilai umum: `cover`, `contain`, `fill`, `scale-down`).
- **`opacity`**: Mengatur tingkat transparansi elemen gambar atau *overlay* dengan nilai antara `0.0` (transparan penuh) hingga `1.0` (solid).
- **`filter`**: Menerapkan efek grafis seperti `blur()`, `grayscale()`, `brightness()`, `contrast()`, dan `sepia()` secara langsung pada gambar.
- **`transition`**: Mengatur durasi dan kehalusan perubahan animasi properti CSS (sangat penting untuk efek *hover* dan *overlay*).
- **`position`**: Menggunakan nilai `relative` pada kontainer pembungkus dan `absolute` pada lapisan *overlay* agar teks atau warna dapat ditumpuk tepat di atas gambar.
- **`transform`**: Mengubah bentuk, posisi, atau skala gambar (misalnya `scale(1.1)` untuk efek *zoom-in* saat *hover*).

## Example

### code snipet 1
**Rounded & Circular Image (Sudut Membulat dan Lingkaran)**
```html
<style>
  .img-rounded {
    border-radius: 12px;
    width: 200px;
  }

  .img-circle {
    border-radius: 50%;
    width: 200px;
    height: 200px;
    object-fit: cover;
  }
</style>

<img src="foto.jpg" alt="Gambar Sudut Membulat" class="img-rounded">
<img src="profil.jpg" alt="Gambar Lingkaran" class="img-circle">
```

### code snipet 2
**Thumbnail Image dengan Efek Hover Shadow**
```html
<style>
  .img-thumbnail {
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 5px;
    width: 150px;
    transition: box-shadow 0.3s ease;
  }

  .img-thumbnail:hover {
    box-shadow: 0 0 8px 2px rgba(0, 140, 186, 0.5);
  }
</style>

<img src="produk.jpg" alt="Thumbnail Produk" class="img-thumbnail">
```

### code snipet 3
**Responsive Image (Menyesuaikan Ukuran Layar)**
```html
<style>
  .img-responsive {
    max-width: 100%;
    height: auto;
    display: block;
    margin: 0 auto;
  }
</style>

<img src="banner.jpg" alt="Banner Responsif" class="img-responsive">
```

### code snipet 4
**CSS Image Filter (Efek Grayscale ke Warna Asli saat Hover)**
```html
<style>
  .img-filter {
    width: 300px;
    filter: grayscale(100%);
    transition: filter 0.4s ease, transform 0.4s ease;
  }

  .img-filter:hover {
    filter: grayscale(0%);
    transform: scale(1.05);
  }
</style>

<img src="kota.jpg" alt="Efek Filter Gambar" class="img-filter">
```

### code snipet 5
**Hover Overlay Fade In (Teks Muncul di Atas Gambar)**
```html
<style>
  .container-overlay {
    position: relative;
    width: 300px;
  }

  .image-base {
    display: block;
    width: 100%;
    height: auto;
  }

  .overlay-box {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    right: 0;
    height: 100%;
    width: 100%;
    opacity: 0;
    transition: opacity 0.5s ease;
    background-color: rgba(0, 0, 0, 0.7);
  }

  .container-overlay:hover .overlay-box {
    opacity: 1;
  }

  .overlay-text {
    color: white;
    font-size: 20px;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }
</style>

<div class="container-overlay">
  <img src="galeri.jpg" alt="Galeri" class="image-base">
  <div class="overlay-box">
    <div class="overlay-text">Lihat Detail</div>
  </div>
</div>
```

## Compability

Tabel berikut menunjukkan tingkat kompatibilitas fitur utama CSS Image Styling pada berbagai peramban (*browser*) web modern:

| Properti CSS | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge | Opera |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `border-radius` | 5.0+ | 4.0+ | 5.0+ | 12.0+ | 10.5+ |
| `box-shadow` | 10.0+ | 4.0+ | 5.1+ | 12.0+ | 10.5+ |
| `opacity` | 4.0+ | 2.0+ | 3.1+ | 12.0+ | 9.0+ |
| `object-fit` | 32.0+ | 36.0+ | 10.0+ | 16.0+ | 19.0+ |
| `filter` | 53.0+ | 35.0+ | 9.1+ | 12.0+ | 40.0+ |
| `transition` | 26.0+ | 16.0+ | 9.0+ | 12.0+ | 12.1+ |
| `transform` | 36.0+ | 16.0+ | 9.0+ | 12.0+ | 23.0+ |

## Reference

- W3Schools. (n.d.). *CSS Styling Images*. https://www.w3schools.com/css/css3_images.asp
