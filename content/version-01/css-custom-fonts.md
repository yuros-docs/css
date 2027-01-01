---
date: 2026-12-29T09:00:00+07:00
title: "CSS Custom Fonts"
group: "CSS"
sorts: 192
terms: "styling"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari CSS Custom Fonts."
---

## General

**CSS Web Fonts** adalah fitur pada CSS3 yang memungkinkan pengembang dan desainer web menggunakan jenis huruf (*font*) khusus pada halaman web, meskipun font tersebut tidak terpasang (*installed*) di komputer atau perangkat pengguna.

Cara kerjanya cukup sederhana: berkas font disimpan di server web (atau dimuat melalui penyedia font eksternal), lalu browser pengguna akan mengunduhnya secara otomatis saat halaman dibuka. Di dalam CSS, font kustom didefinisikan menggunakan aturan **`@font-face`**. Dengan menetapkan nama font dan menunjuk lokasi berkasnya, font tersebut dapat langsung diterapkan ke elemen HTML melalui properti `font-family`.

## Attribute

Berikut adalah deskriptor (*descriptors*) utama yang digunakan di dalam aturan `@font-face` serta jenis format font web yang umum:

* **Deskriptor `@font-face`:**
  * `font-family` (**Wajib**): Menentukan nama kustom untuk font yang akan dipanggil nanti.
  * `src` (**Wajib**): Menentukan alamat URL lokasi berkas font (disarankan menggunakan huruf kecil pada URL agar konsisten di semua server dan browser).
  * `font-weight` (*Opsional*): Menentukan ketebalan font (seperti `normal`, `bold`, atau rentang angka `100`–`900`).
  * `font-style` (*Opsional*): Menentukan gaya font (seperti `normal`, `italic`, atau `oblique`).
  * `font-stretch` (*Opsional*): Menentukan tingkat pelebaran atau penyempitan karakter font.
  * `unicode-range` (*Opsional*): Menentukan rentang karakter Unicode tertentu yang didukung oleh font tersebut.
* **Format Berkas Font Web:**
  * **WOFF2 (*Web Open Font Format 2.0*):** Format standar modern dengan kompresi terbaik dan ukuran berkas terkecil.
  * **WOFF (*Web Open Font Format*):** Format terkompresi yang dirancang khusus untuk web dan didukung sangat luas.
  * **TTF (*TrueType Fonts*) & OTF (*OpenType Fonts*):** Format font standar sistem operasi yang juga didukung oleh browser.
  * **EOT (*Embedded OpenType*) & SVG Fonts:** Format lama yang dulu digunakan untuk browser lawas (seperti Internet Explorer lama).

## Example

Berikut adalah lima contoh implementasi **CSS Web Fonts** yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Mendefinisikan dan Menggunakan Font Kustom Dasar dengan `@font-face`**

```css
@font-face {
  font-family: 'FontJudulSaya';
  src: url('fonts/judul-saya.woff2') format('woff2');
}

h1 {
  font-family: 'FontJudulSaya', sans-serif;
}
```

### code snipet 2

**Menyediakan Beberapa Format Font sebagai Cadangan (*Fallback*)**

```css
@font-face {
  font-family: 'FontArtikel';
  src: url('fonts/artikel.woff2') format('woff2'),
       url('fonts/artikel.woff') format('woff'),
       url('fonts/artikel.ttf') format('truetype');
}

p {
  font-family: 'FontArtikel', Arial, sans-serif;
}
```

### code snipet 3

**Menambahkan Varian Tebal (*Bold*) dengan Aturan `@font-face` Terpisah**

```css
@font-face {
  font-family: 'FontUtama';
  src: url('fonts/utama-regular.woff2') format('woff2');
  font-weight: normal;
}

@font-face {
  font-family: 'FontUtama';
  src: url('fonts/utama-bold.woff2') format('woff2');
  font-weight: bold;
}

body {
  font-family: 'FontUtama', sans-serif;
}
```

### code snipet 4

**Menambahkan Varian Miring (*Italic*) pada Font Kustom**

```css
@font-face {
  font-family: 'FontKutipan';
  src: url('fonts/kutipan-italic.woff2') format('woff2');
  font-style: italic;
}

blockquote {
  font-family: 'FontKutipan', Georgia, serif;
  font-style: italic;
}
```

### code snipet 5

**Mengoptimalkan Tampilan Saat Font Dimuat dengan `font-display: swap`**

```css
@font-face {
  font-family: 'FontCepat';
  src: url('fonts/cepat.woff2') format('woff2');
  font-display: swap;
}

.banner-teks {
  font-family: 'FontCepat', Helvetica, sans-serif;
}
```

## Security and Privacy

Penggunaan *Web Fonts* melibatkan pengunduhan aset eksternal oleh browser, sehingga ada beberapa aspek keamanan dan privasi yang perlu diperhatikan:

* **Kebijakan CORS (*Cross-Origin Resource Sharing*):** Browser menerapkan aturan keamanan *same-origin* pada berkas font. Jika font di-hosting di domain berbeda (CDN), server penyedia harus mengirimkan *header* `Access-Control-Allow-Origin` yang sesuai agar font dapat dimuat.
* **Privasi Pengguna (*Self-Hosting*):** Memuat font dari layanan pihak ketiga secara langsung dapat mengirimkan alamat IP pengguna ke server pihak ketiga tersebut. Menyimpan berkas font di server sendiri (*self-hosting*) merupakan praktik terbaik untuk menjaga privasi pengunjung.
* **Integritas Berkas:** Pastikan berkas font berasal dari sumber tepercaya karena berkas font yang dimodifikasi secara berbahaya dapat mengeksploitasi celah pada mesin perender font di browser lawas.

## Technical Summary

Secara teknis, saat browser menemukan aturan `@font-face` dan elemen HTML yang memanggil `font-family` tersebut, browser akan melakukan langkah berikut:

1. **Lazy Downloading:** Browser modern hanya akan mengunduh berkas font apabila nama font tersebut benar-benar digunakan pada elemen yang dirender di halaman.
2. **Pemilihan Format Otomatis:** Jika properti `src` mencantumkan beberapa format (`woff2`, `woff`, `ttf`), browser akan memilih format pertama yang didukungnya dari urutan paling atas.
3. **Pencegahan Teks Tak Terlihat (FOIT):** Dengan menambahkan properti `font-display: swap`, browser akan langsung menampilkan font cadangan (*fallback*) terlebih dahulu, lalu menukarnya dengan font kustom segera setelah selesai diunduh.

## Spesifications

* **Kategori Teknologi:** Tipografi Web & Aturan At-Rule CSS3 (`@font-face`).
* **Standar W3C:** **CSS Fonts Module Level 3 & Level 4**.
* **Format Direkomendasikan:** WOFF2 (kompresi Brotli, ukuran paling kecil dan efisien).
* **Aturan Penting:** Setiap varian gaya (seperti *Bold* atau *Italic*) memerlukan deklarasi `@font-face` tersendiri dengan `font-family` yang sama, kecuali jika menggunakan teknologi *Variable Fonts*.

## Compability

Tabel berikut merangkum dukungan browser modern terhadap aturan `@font-face` dan berbagai format berkas font web:

| Browser | `@font-face` | WOFF2 | WOFF | TTF / OTF |
| :--- | :--- | :--- | :--- | :--- |
| **Google Chrome** | Penuh (v4.0+) | Penuh (v36.0+) | Penuh (v5.0+) | Penuh (v4.0+) |
| **Mozilla Firefox** | Penuh (v3.5+) | Penuh (v39.0+) | Penuh (v3.6+) | Penuh (v3.5+) |
| **Microsoft Edge** | Penuh (v12.0+) | Penuh (v14.0+) | Penuh (v12.0+) | Penuh (v12.0+) |
| **Apple Safari** | Penuh (v3.1+) | Penuh (v10.0+) | Penuh (v5.1+) | Penuh (v3.1+) |
| **Opera** | Penuh (v10.0+) | Penuh (v23.0+) | Penuh (v11.1+) | Penuh (v10.0+) |

## Reference

- W3Schools. (2026). *CSS Web Fonts*. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css3_fonts.asp
