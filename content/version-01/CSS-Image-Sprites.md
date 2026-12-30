---
date: 2026-12-26T16:11:00+07:00
title: "CSS Image Sprites"
group: "CSS"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Image Sprites menggunakan CSS"
---

## General

*Image sprite* adalah gabungan beberapa gambar kecil (seperti ikon) yang disatukan ke dalam satu file gambar besar. Halaman web yang memakai banyak ikon terpisah biasanya butuh waktu muat lebih lama karena browser harus mengirim banyak permintaan (*request*) ke server.

Dengan CSS *image sprites*, kita cukup memuat satu gambar saja lalu memotong dan menampilkan bagian yang dibutuhkan menggunakan properti `background` dan `background-position`. Cara ini jauh lebih hemat *bandwidth* dan membuat halaman terasa lebih cepat.

## Attribute

Berikut properti CSS utama untuk membuat *image sprite*:

- **Ukuran Area Ikon:** `width` dan `height` — menentukan ukuran kotak bagian gambar yang ingin ditampilkan.
- **Sumber Gambar Gabungan:** `background: url('img_navsprites.gif') <x> <y>;` — memuat satu file gambar besar dan mengatur koordinat posisinya.
- **Posisi Koordinat:** `background-position: <x>px <y>px;` — menggeser gambar ke kiri/kanan (nilai `x`) dan atas/bawah (nilai `y`) agar tepat berada di ikon yang dimaksud.

## Example

### code snipet 1

Mengambil satu ikon dari file sprite menggunakan `width`, `height`, dan `background`:

```css
#home {
  width: 46px;
  height: 44px;
  background: url('img_navsprites.gif') 0 0;
}
```

### code snipet 2

Menampilkan beberapa ikon navigasi dari satu file sprite yang sama dengan menggeser posisi `x`:

```css
#next {
  width: 43px;
  height: 44px;
  background: url('img_navsprites.gif') -91px 0;
}

#prev {
  width: 43px;
  height: 44px;
  background: url('img_navsprites.gif') -47px 0;
}
```

### code snipet 3

Membuat daftar navigasi (`ul` dan `li`) berbasis *image sprites*:

```css
#navlist {
  position: relative;
}

#navlist li {
  margin: 0;
  padding: 0;
  list-style: none;
  position: absolute;
  top: 0;
}

#navlist li, #navlist a {
  height: 44px;
  display: block;
}

#home-nav {
  left: 0px;
  width: 46px;
  background: url('img_navsprites.gif') 0 0;
}
```

### code snipet 4

Menambahkan efek **hover** dengan menggeser koordinat `y` ke bawah (baris ikon versi hover):

```css
#home-hover {
  left: 0px;
  width: 46px;
  background: url('img_navsprites_hover.gif') 0 0;
}

#home-hover a:hover {
  background: url('img_navsprites_hover.gif') 0 -45px;
}
```

### code snipet 5

Contoh penggunaan *class* umum untuk sprite agar kode lebih rapi dan mudah dipakai ulang:

```css
.sprite {
  background-image: url('icons-sprite.png');
  background-repeat: no-repeat;
  display: inline-block;
  width: 32px;
  height: 32px;
}

.icon-search {
  background-position: 0 0;
}

.icon-user {
  background-position: -32px 0;
}

.icon-cart {
  background-position: -64px 0;
}
```

## Security and Privacy

- **Sumber Aset Lokal:** Simpan file gambar sprite di server sendiri atau CDN tepercaya agar tidak bergantung pada situs eksternal yang bisa saja berubah atau mati sewaktu-waktu.
- **Ukuran File Terkontrol:** Hindari menggabungkan terlalu banyak gambar besar ke dalam satu sprite karena justru bisa memperlambat proses unduh awal bagi pengguna dengan koneksi lambat.

## Technical Summary

- *Image sprites* mengurangi jumlah permintaan HTTP (*HTTP requests*) ke server karena banyak ikon dimuat sekaligus dalam satu file.
- Nilai koordinat negatif pada `background-position` menggeser gambar ke arah kiri (sumbu X) atau ke atas (sumbu Y).
- Untuk situs web modern dengan protokol HTTP/2 atau ikon vektor, penggunaan **SVG sprites** atau *inline SVG* sering dipilih sebagai alternatif karena tetap tajam saat diperbesar (*zoom*).

## Spesifications

- Kategori: CSS Performance & Image Optimization.
- Teknologi: CSS Background Properties (`background`, `background-image`, `background-position`, `background-repeat`).
- Format gambar umum: `.png`, `.gif`, `.webp`.

## Compability

| Fitur | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| `background-position` | Ya | Ya | Ya | Ya |
| Sprite dengan `:hover` | Ya | Ya | Ya | Ya |

## Reference

- W3Schools. (2026). *CSS Image Sprites*. Diambil 26 Desember 2026, dari [https://www.w3schools.com/css/css_image_sprites.asp]
