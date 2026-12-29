---
date: 2026-12-28T20:38:00+07:00
title: "CSS Icons"
group: "CSS"
sorts: 21 22 23 24
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Adding icons to HTML pages with Font Awesome, Bootstrap, and Google Icons"
---

## General

## **CSS – Icons**

**1. Menambahkan Icon**

- Icon dapat ditambahkan ke halaman HTML menggunakan **icon library**.
- Cukup tambahkan nama class icon ke elemen HTML seperti `<i>` atau `<span>`.
- Icon berbentuk vektor sehingga dapat diperbesar atau diperkecil tanpa kehilangan kualitas.
- Tampilan icon dapat dikustomisasi menggunakan CSS, seperti ukuran, warna, dan bayangan.

**2. Jenis Icon Library**

**a. Font Awesome**

- Untuk menggunakan Font Awesome, tambahkan kode `<script>` pada bagian `<head>` HTML.
- Contoh:

```html
<script src="https://kit.fontawesome.com/yourcode.js" crossorigin="anonymous"></script>
```

\- Penggunaan:

```html
<i class="fas fa-cloud"></i>
<i class="fas fa-heart"></i>
<i class="fas fa-car"></i>
```

**b. Bootstrap Icons (Glyphicons)**

- Untuk menggunakan Bootstrap Icons, tambahkan link CSS Bootstrap pada bagian `<head>`.
- Tidak perlu mengunduh atau menginstal library secara terpisah.
- Contoh:

```html
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
```

\- Penggunaan:

```html
<i class="glyphicon glyphicon-cloud"></i>
<i class="glyphicon glyphicon-user"></i>
```

**c. Google Icons (Material Icons)**

- Untuk menggunakan Google Icons, tambahkan link CSS Material Icons pada bagian `<head>`.
- Tidak perlu mengunduh atau menginstal library secara terpisah.
- Contoh:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```

\- Penggunaan:

```html
<i class="material-icons">cloud</i>
<i class="material-icons">favorite</i>
<i class="material-icons">attachment</i>
```

**3. Mengatur Tampilan Icon**

Icon dapat dikustomisasi menggunakan CSS, antara lain:

- `color`: mengubah warna icon.
- `font-size`: mengubah ukuran icon.

Contoh:

```html
<!-- Icon hati berwarna merah -->
<i class="fas fa-heart" style="color: red;"></i>

<!-- Icon pengguna berukuran besar -->
<i class="glyphicon glyphicon-user" style="font-size: 40px;"></i>
```

**4. Menambahkan Icon pada Elemen HTML**

Icon juga dapat digunakan bersama elemen HTML lainnya, seperti teks dan tombol.

Contoh:

```html
<!-- Icon dengan teks -->
<p><i class="material-icons">attachment</i> Lampiran</p>

<!-- Icon di dalam tombol -->
<button><i class="material-icons">traffic</i> Lalu lintas</button>
```

## Attribute
---

## Example

### code snipet 1

Ikon awan (Font Awesome)

```html
<head>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>
  <i class="fas fa-cloud"></i>
</body>
```

### code snipet 2

Ikon hati berwarna (Font Awesome)

```html
<head>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>
  <i class="fas fa-heart" style="color: red;"></i>
</body>
```

### code snipet 3

Ikon pengguna berukuran besar (Bootstrap)

```html
<head>
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
</head>
<body>
  <i class="glyphicon glyphicon-user" style="font-size: 40px;"></i>
</body>
```

### code snipet 4

Ikon dengan teks (Google Icons)

```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</head>
<body>
  <p><i class="material-icons">attachment</i> Lampiran</p>
</body>
```

### code snipet 5

Ikon di dalam tombol (Google Icons)

```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</head>
<body>
  <button><i class="material-icons">traffic</i> Lalu lintas</button>
</body>
```

## Security and Privacy

## Technical Summary

- Ikon ditampilkan dengan nama kelas pada elemen *inline*.
- Pada Google Icons, nama ikon ditulis di dalam elemen.
- Bootstrap dan Google Icons tidak perlu diunduh atau diinstal.

## Spesifications

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| HTML | Ikon dipasang pada elemen *inline* seperti `<i>` atau `<span>` |
| CSS | Ukuran, warna, dan bayangan ikon dapat dikustomisasi |

## Reference
W3Schools. (nd). Ikon CSS: Font Awesome . W3Schools. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/css/css_icons.asp
