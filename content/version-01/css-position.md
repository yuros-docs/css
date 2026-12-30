---
date: 2026-12-24T09:00:00+07:00
title: "CSS Position"
group: "CSS"
sorts: 29
terms: "Style Sheet Language"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi sederhana tentang penggunaan position untuk mengatur letak elemen pada halaman web."
---

## General

### Pengertian
`position` adalah properti CSS yang digunakan untuk mengatur cara sebuah elemen ditempatkan di halaman web. Dengan properti ini, kita bisa membiarkan elemen mengikuti susunan halaman seperti biasa, menggesernya dari posisi awal, atau membuatnya menempel pada bagian tertentu di layar.

Ada lima nilai `position` yang umum digunakan:

1. **static**: posisi bawaan. Elemen mengikuti urutan normal halaman dan tidak bisa digeser menggunakan `top`, `right`, `bottom`, atau `left`.
2. **relative**: elemen tetap memiliki tempat di susunan halaman, tetapi tampilannya bisa digeser dari posisi awalnya.
3. **absolute**: elemen keluar dari susunan normal halaman dan posisinya mengacu pada elemen induk terdekat yang memiliki `position` selain `static`. Jika tidak ada, acuannya adalah blok pembungkus awal halaman.
4. **fixed**: elemen diposisikan berdasarkan area layar (*viewport*), sehingga tetap berada di tempat yang sama saat halaman digulir.
5. **sticky**: awalnya elemen mengikuti susunan halaman seperti biasa, lalu menempel ketika mencapai batas scroll yang ditentukan.

Untuk mengatur jaraknya, kita bisa memakai properti `top`, `right`, `bottom`, dan `left`. Misalnya, `top: 10px` memberi jarak 10 piksel dari sisi atas acuan posisinya.

## Attribute

| Properti | Kegunaan |
|---|---|
| `position` | Menentukan jenis posisi elemen. |
| `top` | Mengatur jarak dari sisi atas. |
| `right` | Mengatur jarak dari sisi kanan. |
| `bottom` | Mengatur jarak dari sisi bawah. |
| `left` | Mengatur jarak dari sisi kiri. |

Catatan:
- `top`, `right`, `bottom`, dan `left` tidak menggeser elemen yang menggunakan `position: static`.
- Elemen `relative` masih mempertahankan ruang awalnya.
- Elemen `absolute` dan `fixed` keluar dari alur normal dokumen.
- Agar `sticky` bekerja, biasanya kita perlu menentukan batas seperti `top: 0`.

## Example

### Contoh 1 Position Static
Membuat kotak yang mengikuti urutan normal halaman. Ini adalah posisi bawaan setiap elemen.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .kotak {
      position: static;
      background-color: lightblue;
      padding: 20px;
      width: 200px;
    }
  </style>
</head>
<body>
  <h2>Position Static</h2>
  <div class="kotak">Ini kotak static.</div>
  <p>Paragraf ini berada setelah kotak.</p>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak tampil lebih dulu, lalu paragraf berada di bawahnya.

**Penjelasan:** `static` membuat kotak mengikuti urutan normal HTML. Properti seperti `top` atau `left` tidak akan menggeser kotak ini.

### Contoh 2 Position Relative
Menggeser kotak sedikit dari posisi awalnya.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .kotak {
      position: relative;
      left: 40px;
      background-color: lightgreen;
      padding: 20px;
      width: 200px;
    }
  </style>
</head>
<body>
  <h2>Position Relative</h2>
  <div class="kotak">Kotak ini bergeser ke kanan 40px.</div>
  <p>Paragraf berikutnya tetap berada di bawah ruang awal kotak.</p>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak terlihat bergeser ke kanan 40 piksel, tetapi ruang awalnya tetap dipakai.

**Penjelasan:** `position: relative` menggeser tampilan kotak dari posisi semula. Walaupun kotaknya bergeser, tempat awalnya tetap ada sehingga elemen lain tidak naik mengisi ruang tersebut.

### Contoh 3 Position Absolute
Menempatkan kotak di bagian kanan atas elemen induknya.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .induk {
      position: relative;
      width: 320px;
      height: 180px;
      background-color: lightgray;
      padding: 10px;
    }

    .anak {
      position: absolute;
      top: 20px;
      right: 20px;
      background-color: coral;
      padding: 15px;
    }
  </style>
</head>
<body>
  <h2>Position Absolute</h2>
  <div class="induk">
    Kotak induk
    <div class="anak">Kotak absolute</div>
  </div>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak berwarna coral berada 20 piksel dari bagian atas dan kanan kotak induk.

**Penjelasan:** Kotak induk memakai `position: relative`, jadi menjadi acuan untuk kotak anak yang menggunakan `absolute`. Kotak anak keluar dari alur normal halaman dan ditempatkan sesuai jarak `top` dan `right`.

### Contoh 4 Position Fixed
Membuat tombol yang tetap terlihat di pojok kanan bawah layar.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body {
      min-height: 1200px;
    }

    .tombol {
      position: fixed;
      right: 20px;
      bottom: 20px;
      background-color: royalblue;
      color: white;
      padding: 15px;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h2>Position Fixed</h2>
  <p>Gulir halaman ke bawah untuk melihat posisi tombol.</p>

  <div class="tombol">Tombol Tetap</div>
</body>
</html>
```

**Hasil yang diharapkan:** Tombol tetap berada di pojok kanan bawah layar walaupun halaman digulir.

**Penjelasan:** `position: fixed` mengacu pada area layar yang terlihat. Karena itu, tombol tidak ikut bergerak bersama isi halaman saat kita melakukan scroll.

### Contoh 5 Position Sticky
Membuat menu yang menempel di bagian atas saat halaman digulir.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body {
      min-height: 1200px;
      margin: 0;
    }

    .menu {
      position: sticky;
      top: 0;
      background-color: darkgreen;
      color: white;
      padding: 15px;
    }

    .konten {
      padding: 20px;
    }
  </style>
</head>
<body>
  <div class="menu">Menu Navigasi</div>

  <div class="konten">
    <h2>Position Sticky</h2>
    <p>Gulir halaman ke bawah untuk melihat efek sticky.</p>
    <p>Menu akan menempel di bagian atas ketika mencapai batasnya.</p>
  </div>
</body>
</html>
```

**Hasil yang diharapkan:** Menu awalnya berada di bagian atas halaman. Saat halaman digulir, menu akan menempel di bagian atas layar.

**Penjelasan:** `sticky` menggabungkan perilaku `relative` dan `fixed`. Awalnya menu mengikuti alur halaman, lalu menempel ketika mencapai batas yang ditentukan oleh `top: 0`.

## Security and Privacy

CSS Position pada dasarnya hanya mengatur letak elemen, bukan mengamankan isi halaman. Jangan menganggap elemen yang dipindahkan atau ditutupi elemen lain menjadi tersembunyi dengan aman. Informasi penting tetap perlu dilindungi melalui pengaturan akses dan keamanan aplikasi, bukan hanya CSS.

## Technical Summary

- `static` adalah posisi bawaan dan mengikuti alur normal halaman.
- `relative` menggeser elemen tanpa menghilangkan ruang awalnya.
- `absolute` memposisikan elemen berdasarkan acuan terdekat yang posisinya bukan `static`.
- `fixed` tetap berada pada posisi yang sama di area layar saat halaman digulir.
- `sticky` akan menempel setelah mencapai batas scroll yang ditentukan.
- `top`, `right`, `bottom`, dan `left` digunakan untuk mengatur jarak posisi.

## Spesifications

| Spesifikasi | Keterangan |
| --- | --- |
| Nama properti | `position` |
| Sintaks | `static \| relative \| absolute \| fixed \| sticky \| initial \| inherit` |
| Nilai bawaan | `static` |
| Diwariskan | Tidak |
| Dapat dianimasikan | Tidak |
| Versi | CSS2 (`sticky` ditambahkan kemudian) |

## Compability

| Teknologi | Versi Minimum/Dukungan | Keterangan |
| --- | --- | --- |
| Google Chrome | 1.0 | Versi awal yang mendukung penuh |
| Microsoft Edge/IE | 7.0 (`sticky`: Edge 16) | Angka lama merujuk pada Internet Explorer |
| Mozilla Firefox | 1.0 | Versi awal yang mendukung penuh |
| Safari | 1.0 | Versi awal yang mendukung penuh |
| Opera | 4.0 | Versi awal yang mendukung penuh |
| HTML | Didukung | Diterapkan pada elemen HTML |
| JavaScript | Didukung | Diubah melalui `element.style.position` |
| Flexbox dan Grid | Didukung | Dapat digunakan pada item flex dan grid 


## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/css/css_position.asp


