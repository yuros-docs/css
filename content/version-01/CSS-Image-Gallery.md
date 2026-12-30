---
date: 2026-12-26T16:07:00+07:00
title: "CSS Image Gallery"
group: "CSS"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh pembuatan galeri gambar menggunakan CSS"
---

## General

*Image gallery* (galeri gambar) di CSS adalah teknik untuk menyusun beberapa gambar sekaligus ke dalam tata letak yang rapi, lengkap dengan bingkai, efek saat kursor diarahkan (*hover*), dan keterangan (*caption*) di bawahnya.

Dengan memanfaatkan properti CSS seperti `float`, `display: flex`, atau `display: grid`, galeri gambar bisa tampil teratur di berbagai ukuran layar tanpa perlu memakai *library* tambahan.

## Attribute

Berikut properti dan selektor CSS yang sering dipakai untuk membuat galeri gambar:

- **Container Galeri:** `display: flex;`, `display: grid;`, atau `float: left;` untuk mengatur posisi antar kotak gambar.
- **Ukuran Gambar:** `width: 100%; height: auto;` agar gambar menyesuaikan ukuran bingkainya tanpa gepeng atau terpotong aneh.
- **Efek Interaktif:** `:hover` — dipakai untuk mengubah warna bingkai (*border*) atau sedikit memperbesar gambar saat kursor diarahkan ke atasnya.
- **Keterangan Gambar:** `padding` dan `text-align: center;` pada elemen *caption* di bawah gambar.

## Example

### code snipet 1

Galeri gambar dasar memakai `float: left` dan efek *border* saat di-*hover*:

```css
div.gallery {
  margin: 5px;
  border: 1px solid #ccc;
  float: left;
  width: 180px;
}

div.gallery:hover {
  border: 1px solid #777;
}

div.gallery img {
  width: 100%;
  height: auto;
}

div.desc {
  padding: 15px;
  text-align: center;
}
```

### code snipet 2

Galeri gambar modern yang otomatis membungkus (*wrap*) ke baris baru memakai **Flexbox**:

```css
.gallery-flex {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.gallery-flex .item {
  width: 200px;
  border: 1px solid #ddd;
  padding: 6px;
}

.gallery-flex img {
  width: 100%;
  height: auto;
  display: block;
}
```

### code snipet 3

Galeri gambar responsif dengan **CSS Grid** yang otomatis menyesuaikan jumlah kolom sesuai lebar layar:

```css
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
}

.gallery-grid img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 6px;
}
```

### code snipet 4

Efek *zoom* halus pada gambar saat kursor diarahkan ke atasnya (*hover*):

```css
.gallery-zoom {
  width: 200px;
  overflow: hidden;
  border-radius: 8px;
}

.gallery-zoom img {
  width: 100%;
  transition: transform 0.3s ease;
}

.gallery-zoom:hover img {
  transform: scale(1.1);
}
```

### code snipet 5

Galeri responsif menggunakan *media query* agar tampilan berubah rapi di tablet dan HP:

```css
.responsive {
  padding: 0 6px;
  float: left;
  width: 24.99999%;
}

@media only screen and (max-width: 700px) {
  .responsive {
    width: 49.99999%;
    margin: 6px 0;
  }
}

@media only screen and (max-width: 500px) {
  .responsive {
    width: 100%;
  }
}
```

## Security and Privacy

- **Atribut `alt` dan Sumber Gambar:** Pastikan setiap tag `<img>` memakai atribut `alt` untuk aksesibilitas dan hanya memuat gambar dari sumber yang tepercaya (hindari *hotlinking* ke situs asing yang tidak aman).
- **Optimasi Ukuran File:** Kompres gambar yang dipasang di galeri agar halaman web tidak lambat dimuat atau membebani kuota pengunjung.

## Technical Summary

- Kombinasi `width: 100%` dan `height: auto` menjaga rasio aspek gambar tetap proporsional.
- Properti `object-fit: cover` sangat berguna saat semua kotak galeri harus punya tinggi yang seragam tanpa membuat gambar terlihat penyok.
- Dibanding `float`, pendekatan **Flexbox** dan **CSS Grid** lebih mudah dirawat dan responsif untuk proyek web modern.

## Spesifications

- Kategori: CSS Layout & Visual Presentation.
- Teknologi: CSS3 (`float`, `Flexbox`, `CSS Grid`, `Media Queries`, `Transitions`).
- Elemen HTML pendukung: `<div>`, `<a>`, `<img>`, `<figure>`, `<figcaption>`.

## Compability

| Metode Layout | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| `float` | Ya | Ya | Ya | Ya |
| Flexbox | Ya | Ya | Ya | Ya |
| CSS Grid | Ya | Ya | Ya | Ya |

## Reference

- W3Schools. (2026). *CSS Image Gallery*. Diambil 26 Desember 2026, dari https://www.w3schools.com/css/css_image_gallery.asp
