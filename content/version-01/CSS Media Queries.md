---
date: 2026-12-28T19:20:00+07:00
title: "CSS Media Queries"
group: "CSS"
sorts: 86
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap CSS Media Queries dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup sintaks @media, tipe media, fitur media, serta 5 contoh penerapan responsif (MQ Examples)."
---

## General

**CSS Media Queries** adalah teknik CSS3 yang menggunakan aturan `@media` untuk menerapkan blok properti CSS tertentu hanya apabila kondisi yang ditentukan terpenuhi—misalnya lebar layar minimal/maksimal, orientasi perangkat (*portrait* atau *landscape*), atau jenis media (`screen`, `print`).

Media Queries merupakan fondasi utama **desain web responsif** (*responsive web design*) yang memungkinkan satu situs web tampil rapi baik di layar ponsel, tablet, maupun desktop.

## Attribute

Berikut daftar komponen utama pada aturan **`@media`** berdasarkan referensi W3Schools:

| Component / Keyword | Description | Example / Value | Description |
| --- | --- | --- | --- |
| `@media` | Aturan CSS untuk memulai blok *media query*. | `@media screen and (min-width: 600px) { ... }` | Blok CSS di dalamnya hanya aktif jika kondisi bernilai benar. |
| `all` | Jenis media bawaan untuk semua perangkat. | `@media all` | Berlaku di layar, cetak, dan pembaca layar. |
| `print` | Jenis media untuk mode pratinjau cetak atau *printer*. | `@media print` | Berguna untuk menyembunyikan tombol/navigasi saat dicetak. |
| `screen` | Jenis media untuk layar komputer, tablet, dan ponsel pintar. | `@media screen` | Tipe media paling sering digunakan dalam web responsif. |
| `not` / `and` / `only` | Operator logika untuk menggabungkan atau membalik kondisi media. | `screen and (min-width: 600px)` | `and` menggabungkan beberapa kondisi; `not` membalik logika; `only` mencegah browser lama menerapkan gaya. |
| `min-width` / `max-width` | Fitur media untuk memeriksa lebar *viewport* minimum atau maksimum. | `(min-width: 768px)` | Menentukan *breakpoint* responsif (*mobile-first* atau *desktop-first*). |
| `orientation` | Fitur media untuk memeriksa orientasi layar perangkat. | `landscape` / `portrait` | Menyesuaikan tampilan saat perangkat diputar. |

## Example

Berikut lima contoh penerapan **CSS Media Queries** (*MQ Examples*):

### code snipet 1

Mengubah warna latar belakang berdasarkan lebar layar (`min-width`):

```
body {
  background-color: tan;
  color: black;
}

/* Saat lebar layar 600px ke atas */
@media screen and (min-width: 600px) {
  body {
    background-color: lightblue;
  }
}
```

### code snipet 2

Mengubah tata letak menu navigasi dari horizontal menjadi vertikal pada layar kecil:

```
.topnav {
  display: flex;
  background-color: #333;
}

.topnav a {
  color: white;
  padding: 14px 16px;
  text-decoration: none;
}

@media screen and (max-width: 600px) {
  .topnav {
    flex-direction: column;
  }
}
```

### code snipet 3

Menyembunyikan elemen tertentu pada layar ponsel (`max-width: 600px`):

```
.banner {
  background-color: #1e90ff;
  color: white;
  padding: 20px;
}

@media screen and (max-width: 600px) {
  .banner {
    display: none;
  }
}
```

### code snipet 4

Mengubah warna latar saat orientasi perangkat berubah menjadi *landscape*:

```
body {
  background-color: lightgreen;
}

@media only screen and (orientation: landscape) {
  body {
    background-color: lightblue;
  }
}
```

### code snipet 5

Mengatur tata letak kolom responsif dari 4 kolom (desktop) menjadi 2 kolom (tablet) dan 1 kolom (ponsel):

```
.grid {
  display: flex;
  flex-wrap: wrap;
}

.column {
  flex: 25%;
  padding: 15px;
}

/* Tablet: 2 kolom */
@media screen and (max-width: 992px) {
  .column {
    flex: 50%;
  }
}

/* Ponsel: 1 kolom */
@media screen and (max-width: 600px) {
  .column {
    flex: 100%;
  }
}
```

## Security and Privacy

* **Tidak Melindungi Data dengan `display: none`:** Menyembunyikan elemen menggunakan `display: none` di dalam `@media` hanya menyembunyikannya secara visual; isi elemen tetap ada di HTML/DOM dan tetap bisa dibaca pengguna.
* **Minimalkan *Fingerprinting*:** Fitur media yang sangat spesifik (seperti resolusi atau preferensi perangkat) dapat digunakan bersama teknik lain untuk *browser fingerprinting*.

## Technical Summary

* **Pendekatan *Mobile-First*:** Dianjurkan menulis gaya dasar untuk layar kecil terlebih dahulu lalu menambahkan `@media (min-width: ...)` untuk layar lebih besar agar kode lebih ringkas dan cepat dimuat di ponsel.
* **Wajib Meta Viewport:** Pastikan elemen `<meta name="viewport" content="width=device-width, initial-scale=1.0">` terpasang di dalam `<head>` HTML agar browser seluler membaca lebar layar dengan benar.

## Spesifications

* **Spesifikasi W3C:** Media Queries Level 3 & Level 4.
* **Tipe Media Utama:** `all`, `print`, `screen`.
* **Breakpoint Umum:** `600px` (ponsel), `768px` (tablet potret), `992px` (tablet lanskap/laptop kecil), `1200px` (desktop besar).

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | ---| --- | --- | ---|
| **`@media` Queries (Level 3)** | 21+ | 12+ | 3.5+ | 4+ | 9+ |

## Reference

* MDN Web Docs. (n.d.). *Using media queries*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries
* W3Schools. (n.d.). *CSS Media Queries*. https://www.w3schools.com/css/css3_mediaqueries.asp
