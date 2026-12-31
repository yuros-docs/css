---
date: 2026-12-24T09:00:00+07:00
title: "CSS Z-Index"
group: "CSS"
sorts: 31
terms: "stylesheet language"
owner: Shanaya Maudy Ayunda
description: "Dokumentasi sederhana tentang cara mengatur urutan elemen yang saling bertumpuk menggunakan z-index."
---

## General
### Pengertian
`z-index` adalah properti CSS untuk mengatur urutan tumpukan elemen. Properti ini menentukan elemen mana yang terlihat di depan dan mana yang berada di belakang ketika beberapa elemen saling menumpuk.

Bayangkan ada beberapa kertas yang ditumpuk. Kertas yang berada paling atas akan menutupi kertas di bawahnya. Nah, `z-index` bekerja dengan konsep yang mirip.

Nilai `z-index` bisa berupa angka positif, nol, atau negatif. Dalam konteks tumpukan yang sama, angka yang lebih besar biasanya tampil di depan angka yang lebih kecil.

`z-index` umumnya digunakan pada elemen yang posisinya bukan `static`, seperti `relative`, `absolute`, `fixed`, dan `sticky`. Properti ini juga berlaku pada item flex atau grid tertentu. Jika elemen tidak memiliki pengaturan `z-index`, urutan tampilnya dapat dipengaruhi oleh aturan penumpukan CSS dan urutan elemen dalam HTML.

### Cara Kerja Singkat
- Nilai positif, misalnya `z-index: 2`, dapat membuat elemen tampil di depan elemen bernilai lebih rendah.
- Nilai negatif, misalnya `z-index: -1`, dapat membuat elemen berada di belakang elemen lain.
- Jika dua elemen berada pada konteks penumpukan yang sama dan nilainya berbeda, nilai yang lebih besar tampil di atas.
- `z-index` tidak selalu bisa dibandingkan langsung jika elemen berada di *stacking context* yang berbeda.

## Attribute

| Properti | Kegunaan |
|---|---|
| `z-index` | Mengatur urutan tumpukan elemen. |
| `position` | Menentukan posisi elemen; sering digunakan bersama `z-index`. |
| `display: flex` | Membuat flex container; anak langsungnya dapat menggunakan `z-index`. |
| `display: grid` | Membuat grid container; item grid dapat menggunakan `z-index`. |

Catatan:
- `z-index` bukan ukuran jarak atau ukuran elemen, melainkan urutan tumpukan.
- Angka yang lebih besar tidak selalu berarti tampil paling depan jika elemen berada di *stacking context* yang berbeda.
- Untuk contoh sederhana, letakkan elemen yang dibandingkan dalam konteks penumpukan yang sama agar hasilnya mudah terlihat.

## Example

### Contoh 1 Z-Index Positif
Membuat kotak kedua tampil di depan kotak pertama.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .kotak {
      position: absolute;
      width: 150px;
      height: 100px;
      padding: 10px;
      color: white;
    }

    .kotak1 {
      left: 30px;
      top: 80px;
      background-color: steelblue;
      z-index: 1;
    }

    .kotak2 {
      left: 90px;
      top: 120px;
      background-color: tomato;
      z-index: 2;
    }
  </style>
</head>
<body>
  <h2>Z-Index Positif</h2>
  <div class="kotak kotak1">Kotak 1 (z-index: 1)</div>
  <div class="kotak kotak2">Kotak 2 (z-index: 2)</div>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak 2 berwarna tomato tampil di depan kotak 1.

**Penjelasan:** Kedua kotak menggunakan `position: absolute`. Karena kotak 2 memiliki `z-index: 2`, sedangkan kotak 1 memiliki `z-index: 1`, kotak 2 tampil lebih depan.

### Contoh 2 Z-Index Negatif
Menempatkan sebuah kotak di belakang kotak lain.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .wadah {
      position: relative;
      width: 320px;
      height: 180px;
      background-color: lightgray;
      padding: 20px;
    }

    .belakang {
      position: absolute;
      top: 35px;
      left: 45px;
      width: 180px;
      height: 90px;
      background-color: hotpink;
      z-index: -1;
    }

    .teks {
      position: relative;
      z-index: 1;
    }
  </style>
</head>
<body>
  <h2>Z-Index Negatif</h2>
  <div class="wadah">
    <div class="belakang"></div>
    <p class="teks">Teks berada di depan kotak pink.</p>
  </div>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak pink berada di belakang teks.

**Penjelasan:** Kotak pink diberi `z-index: -1`, sedangkan teks diberi `z-index: 1`. Karena keduanya berada dalam wadah yang sama, teks tampil di depan kotak pink.

### Contoh 3 Mengatur Urutan Tiga Kotak
Mengatur tiga kotak yang saling bertumpuk dengan nilai `z-index` berbeda.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .wadah {
      position: relative;
      height: 250px;
    }

    .kotak {
      position: absolute;
      width: 150px;
      height: 100px;
      color: white;
      padding: 10px;
    }

    .hitam {
      top: 30px;
      left: 20px;
      background-color: black;
      z-index: 1;
    }

    .hijau {
      top: 70px;
      left: 70px;
      background-color: seagreen;
      z-index: 2;
    }

    .abu {
      top: 110px;
      left: 120px;
      background-color: gray;
      z-index: 3;
    }
  </style>
</head>
<body>
  <h2>Tiga Kotak dengan Z-Index</h2>
  <div class="wadah">
    <div class="kotak hitam">Kotak 1 (1)</div>
    <div class="kotak hijau">Kotak 2 (2)</div>
    <div class="kotak abu">Kotak 3 (3)</div>
  </div>
</body>
</html>
```

**Hasil yang diharapkan:** Kotak abu-abu tampil paling depan, kotak hijau berada di tengah, dan kotak hitam berada paling belakang.

**Penjelasan:** Ketiga kotak memiliki posisi `absolute` dan nilai `z-index` yang berbeda. Kotak dengan nilai 3 tampil di depan, disusul nilai 2, lalu nilai 1.

### Contoh 4  Menampilkan Teks di Atas Gambar
Membuat tampilan seperti tulisan pada banner, yaitu teks berada di atas gambar.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .banner {
      position: relative;
      width: 400px;
      height: 200px;
      background-color: lightblue;
    }

    .gambar {
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, steelblue, lightblue);
      z-index: 1;
    }

    .judul {
      position: absolute;
      top: 70px;
      left: 25px;
      color: white;
      font-size: 24px;
      font-weight: bold;
      z-index: 2;
    }
  </style>
</head>
<body>
  <h2>Teks di Atas Gambar</h2>
  <div class="banner">
    <div class="gambar"></div>
    <div class="judul">Selamat Datang!</div>
  </div>
</body>
</html>
```

**Hasil yang diharapkan:** Tulisan “Selamat Datang!” terlihat di depan latar banner.

**Penjelasan:** Bagian latar diberi `z-index: 1`, sedangkan tulisan diberi `z-index: 2`. Jadi, tulisan berada di depan latar. Pada contoh ini, latar dibuat dengan warna gradasi CSS agar tidak perlu file gambar tambahan.

### Contoh 5 Urutan Elemen Tanpa Z-Index
Melihat urutan tampilan dua elemen yang bertumpuk ketika tidak diberi `z-index`.

**Source Code**
```html
<!DOCTYPE html>
<html>
<head>
  <style>
    .kotak {
      position: absolute;
      width: 150px;
      height: 100px;
      color: white;
      padding: 10px;
    }

    .kotak1 {
      top: 80px;
      left: 30px;
      background-color: royalblue;
    }

    .kotak2 {
      top: 120px;
      left: 90px;
      background-color: orange;
    }
  </style>
</head>
<body>
  <h2>Tanpa Z-Index</h2>
  <div class="kotak kotak1">Kotak 1</div>
  <div class="kotak kotak2">Kotak 2</div>
</body>
</html>
```

**Hasil yang diharapkan:** Bagian kotak 2 yang bertumpuk akan terlihat di depan kotak 1.

**Penjelasan:** Kedua kotak sama-sama menggunakan `position: absolute` dan tidak diberi `z-index`. Dalam contoh sederhana ini, kotak 2 tampil di depan karena ditulis setelah kotak 1 di dalam HTML.

## Security and Privacy

`z-index` hanya mengatur elemen mana yang terlihat di depan. Properti ini bukan cara untuk menyembunyikan atau melindungi informasi rahasia. Elemen yang tertutup masih bisa ada di halaman dan isi HTML-nya tetap dapat diperiksa. Jangan mengandalkan `z-index` untuk mengamankan data pribadi.

## Technical Summary

- `z-index` mengatur urutan tumpukan elemen.
- Nilai lebih besar biasanya tampil di depan jika elemen berada dalam konteks penumpukan yang sama.
- Nilai negatif dapat menempatkan elemen di belakang elemen lain.
- `z-index` umum digunakan pada elemen yang diposisikan dan juga dapat digunakan pada item flex atau grid.
- Urutan HTML dapat memengaruhi tampilan ketika nilai `z-index` tidak ditentukan.
- *Stacking context* dapat memengaruhi perbandingan nilai `z-index`.

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | CSS (*Cascading Style Sheets*) |
| Properti | `z-index` |
| Fungsi | Mengatur urutan tumpukan elemen pada halaman web. |
| Nilai yang digunakan | `auto`, bilangan bulat positif, nol, dan negatif. |
| Nilai awal (*initial value*) | `auto` |
| Elemen yang dapat menggunakan | Elemen dengan posisi selain `static`, serta item flex dan grid. |
| Pewarisan (*inherited*) | Tidak diwariskan (*no*). |
| Nilai hasil perhitungan (*computed value*) | Sesuai dengan nilai yang ditentukan (*as specified*). |
| Jenis animasi (*animation type*) | Bilangan bulat (*integer*). |
| Konteks penumpukan (*stacking context*) | Nilai `z-index` tertentu dapat membentuk konteks penumpukan baru. |

## Compability

| Teknologi | Versi Minimum/Dukungan | Keterangan |
| --- | --- | --- |
| Google Chrome | 1.0 | Versi awal yang mendukung penuh |
| Microsoft Edge/IE | 4.0 | Angka lama merujuk pada Internet Explorer |
| Mozilla Firefox | 3.0 | Versi awal yang mendukung penuh |
| Safari | 1.0 | Versi awal yang mendukung penuh |
| Opera | 4.0 | Versi awal yang mendukung penuh |
| HTML | Didukung | Diterapkan pada elemen HTML |
| JavaScript | Didukung | Diubah melalui `element.style.zIndex` |
| Flexbox dan Grid | Didukung | `z-index` berlaku pada item flex dan grid |

## Reference
W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/css/css_z-index.asp


