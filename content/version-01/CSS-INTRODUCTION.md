---
date: 2026-12-24T09:00:00+07:00
title: "CSS INTRODUCTION"
group: "Web Programming"
sorts: 2
terms: "web design"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi mengenai definisi CSS, manfaat stylesheet eksternal, adaptasi multi-perangkat, serta contoh kombinasi warna dan tipografi."
---

## General
CSS adalah bahasa yang digunakan untuk menata halaman web. CSS merupakan singkatan dari *Cascading Style Sheets* dan menjelaskan bagaimana elemen HTML ditampilkan di layar, kertas, atau media lain.

CSS menghemat banyak pekerjaan karena mampu mengontrol tata letak beberapa halaman web sekaligus. *Stylesheet* eksternal disimpan dalam file CSS dan digunakan untuk mendefinisikan gaya halaman web, termasuk desain, tata letak, serta variasi tampilan untuk berbagai perangkat dan ukuran layar.

## Attribute
- **Singkatan:** *Cascading Style Sheets*
- **Media Target:** Layar, cetak/kertas, dan media presentasi lain
- **Penyimpanan Eksternal:** File `.css` terpisah dari HTML
- **Manfaat Utama:** Efisiensi pemeliharaan dan konsistensi desain lintas halaman

## Example

### code snippet 1
Memberikan warna merah muda pada latar belakang website.
```
body {
  background-color: pink;
}
```

### code snippet 2
Mengubah warna judul menjadi ungu.CSS

```
h1 {
  color: purple;
}
```

### code snippet 3
Mengatur warna dan ukuran teks paragraf.CSS

```
p {
  color: gray;
  font-size: 16px;
}
```

### code snippet 4
Memberikan warna kuning pada latar belakang judul.CSS

```
h2 {
  background-color: yellow;
}
```

### code snippet 5
Mengatur jenis huruf, warna latar belakang, dan warna tulisan pada halaman.CSS

```
body {
  font-family: Arial;
  background-color: white;
  color: black;
}
```

## Security and Privacy
- Hindari memuat file CSS eksternal dari domain yang tidak tepercaya karena dapat memengaruhi tampilan atau memicu permintaan jaringan yang tidak diinginkan.
- Pastikan kontras warna (```color dan background-color```) memenuhi standar aksesibilitas agar informasi tetap terbaca jelas oleh semua pengguna.

## Technical Summary
External stylesheet dihubungkan ke dokumen HTML menggunakan elemen ```<link rel="stylesheet" href="style.css">```. Perubahan pada satu berkas CSS akan langsung tercermin pada seluruh halaman yang mereferensikannya setelah cache browser diperbarui.

## Specifications
|Aspek|Spesifikasi|
|--------|--------|
|Format File Eksternal|```.css```|
|Metode Integrasi|External, Internal (```<style>```), Inline (```style=""```)|
|Properti Warna|```color, background-color```|
|Properti Tipografi|```font-family, font-size```|

## Compatibility
|Teknologi / Lingkungan|Status|CatatanB|
|---------|--------|--------|
|Browser Desktop & Mobile|Didukung penuh|Mendukung external stylesheet standar|
|Media Cetak (```@media print```)|Didukung|Memungkinkan tata letak khusus saat dicetak|
|Framework Front-End|Didukung|Dapat berdampingan dengan utilitas/komponen CSS|

## Reference
- Mozilla Developer Network. (2024). Getting started with CSS. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/CSS_basics
- W3Schools. (2024). CSS Introduction. Refsnes Data. https://www.w3schools.com/css/css_intro.asp
