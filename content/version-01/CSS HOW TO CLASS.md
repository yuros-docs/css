---
date: 2026-12-29
title: CSS HOW-TO
group: 3
sorts: 3
terms: "CSS"
owner: SITINUR HANIFAH
description: DOKUMENTASI PEMAKAIAN CSS HOW-TO
---

## General
CSS (Cascading Style Sheets) untuk mengatur tampilan halaman web. Dengan bahasa ini, Anda menentukan wujud elemen HTML di layar, kertas, atau media lain.

## Attribute
1. Selector berfungsi sebagai pemilihan elemen HTML yang akan diberikan gaya CSS.
2. Properti berfungsi untuk menentukan bagian tampilan elemen yang ingin diubah.
3. Declaration berfungsi sebagai kombinasi antara property dan value yang digunakan untuk menentukan gaya suatu elemen.
4. Universal Selector berfungsi sebagai operatot dalam Memilih seluruh elemen HTML.

## Example

Conain of example of code

## Contoh kode 1

<!-- Kasus 1: Internal berada di bawah External -> h1 berwarna orange -->
<head>
  <link rel="stylesheet" type="text/css" href="style.css">
  <style>
    h1 { color: orange; }
  </style>
</head>

###  Contoh kode 2

<!-- Kasus 2: External berada di bawah Internal -> h1 berwarna navy -->
<head>
  <style>
    h1 { color: orange; }
  </style>
  <link rel="stylesheet" type="text/css" href="style.css">
</head>

###  Contoh Kode 3

Menulis semua aturan CSS di dalam tag `<style>` pada bagian `<head>` tanpa file `.css` tambahan.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Contoh 2 - Internal CSS</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #ecfdf5;
      padding: 32px;
    }
    .kartu {
      max-width: 620px;
      margin: 0 auto;
      background-color: #ffffff;
      border-left: 6px solid #059669;
      padding: 24px;
      border-radius: 12px;
    }
    h1 {
      color: #065f46;
      margin-top: 0;
    }
    p {
      color: #334155;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <div class="kartu">
    <h1>Contoh 2: Internal CSS</h1>
    <p>Semua aturan gaya pada halaman ini ditulis di dalam tag &lt;style&gt; pada bagian &lt;head&gt;.</p>
  </div>
</body>
</html>

###  Contoh kode 4

Menulis CSS di file `style_external.css`, lalu menghubungkannya ke halaman HTML lewat tag `<link>`.

File `style_external.css`:
```css
body {
  font-family: Arial, Helvetica, sans-serif;
  background-color: #eef2ff;
  color: #1e293b;
  padding: 32px;
}

.kotak {
  max-width: 620px;
  margin: 0 auto;
  background-color: #ffffff;
  padding: 24px;
  border-radius: 12px;
  border-left: 6px solid #3730a3;
}

h1 {
  color: #3730a3;
  margin-top: 0;
}

p {
  line-height: 1.6;
  color: #334155;
}
```

File `01_external_css.html`:
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Contoh 1 - External CSS</title>
  <link rel="stylesheet" href="style_external.css">
</head>
<body>
  <div class="kotak">
    <h1>Contoh 1: External CSS</h1>
    <p>Tampilan halaman ini diatur sepenuhnya melalui file style_external.css.</p>
  </div>
</body>
</html>


###  code snipet 5

  <!-- 1. External CSS mengatur h1 jadi biru tua (#3730a3) -->
  <link rel="stylesheet" href="style_external.css">

  <!-- 2. Internal CSS ditulis di bawah External, menimpa h1 jadi hijau (#15803d) -->
  <style>
    h1 {
      color: #15803d;
    }
  </style>
</head>
<body>
  <div class="kotak">
    <!-- Tanpa inline style: Internal CSS menang atas External CSS -->
    <h1>Judul A: Menang Internal CSS (Hijau)</h1>

    <!-- Pakai inline style: mengalahkan Internal dan External CSS -->
    <h1 style="color: #dc2626;">Judul B: Menang Inline CSS (Merah)</h1>
  </div>
</body>
</html>

## Security and Privacy

CSS berfungsi untuk  mengatur tampilan halaman web. Untuk melindungi data pengguna, mengamankan password, dan membatasi hak akses, Anda perlu mekanisme keamanan di server.

## Technical Summary

CSS Syntax merupakan 	Aturan menulis kode CSS.
Selector	berfungsi untuk Memilih elemen HTML yang ingin Anda beri gaya.
Property	Menunjuk aspek tampilan yang ingin Anda ubah, misalnya color.
Value berfungsi u8ntuk	Mengisi property, misalnya red.
Declaration	Pasangan property dan value, misalnya color: red.
CSS Cascade	Memilih aturan yang berlaku saat beberapa aturan bertentangan.


## Spesifications

Kombinasi antara CSS dengan HTML dan JavaScript saat Anda membuat halaman web. HTML menyusun struktur, CSS mengatur tampilan dan menyesuaikannya dengan ukuran layar, lalu JavaScript menangani sebagian besar interaksi.

## Compability

CSS dapat digunakan oleh berbagai teknologi web untuk menghasilkan halaman website yang interaktif, responsif, dan memiliki tampilan yang terstruktur.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- [CSS How To (W3Schools)](https://www.w3schools.com/css/css_howto.asp)
