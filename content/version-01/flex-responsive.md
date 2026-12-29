---
date: 2026-12-24T09:00:00+07:00
title: "flex responsive"
group: "css"
sorts: 37
terms: "programing"
owner: Aston Kelana Untara
description: "content description"
---

## General

Flex Responsive menggabungkan Flexbox dengan CSS Media Queries. Pengembang dapat mengubah susunan atau ukuran item pada breakpoint tertentu agar layout menyesuaikan lebar layar. W3Schools menunjukkan perubahan flex-direction dari row menjadi column dan perubahan nilai flex dari 33.3% menjadi 100%, dengan flex-wrap: wrap pada container. Materi juga memperlihatkan galeri gambar responsif dan layout website dengan navigasi serta konten fleksibel.

FUNGSI / KONSEP
- @media: menerapkan aturan CSS ketika kondisi media terpenuhi.
- max-width: menetapkan batas lebar viewport untuk breakpoint.
- flex-direction: mengubah orientasi item sesuai ukuran layar.
- flex-wrap: mengizinkan item pindah ke baris baru.
- flex: mengatur ukuran dasar serta kemampuan item tumbuh/menyusut.
- width: menetapkan lebar elemen pada contoh layout responsif.

## Attribute

```
@media
    At-rule untuk menerapkan CSS berdasarkan kondisi media. Contoh: @media (max-width: 600px) { ... }

max-width
    Kondisi breakpoint saat viewport memiliki lebar maksimum tertentu.

flex-direction
    Mengubah susunan, misalnya row pada layar lebar dan column pada layar kecil.

flex-wrap
    Mengizinkan item membungkus ke baris berikutnya.

flex
    Mengatur proporsi ukuran item. Contoh: flex: 33.3% dan flex: 100%.

width
    Menetapkan lebar item. Dipakai bersama Flexbox pada contoh layout.
```

## Example

1. baris desktop kolom ponsel
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; flex-direction: row; }
.item { width: 100%; padding: 18px; margin: 5px; background: lightsteelblue; text-align: center; }
@media (max-width: 600px) { .container { flex-direction: column; } }
</style></head><body>
<div class="container"><div class="item">Kolom 1</div><div class="item">Kolom 2</div><div class="item">Kolom 3</div></div>
</body></html>
```

2. lebar item berdasarkan breakpoint
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; flex-wrap: wrap; }
.item { flex: 33.3%; padding: 16px; box-sizing: border-box; background: lightsteelblue; }
@media (max-width: 600px) { .item { flex: 100%; } }
</style></head><body>
<div class="container"><div class="item">Satu</div><div class="item">Dua</div><div class="item">Tiga</div></div>
</body></html>
```

3. galeri gambar
```
<!DOCTYPE html>
<html><head><style>
.galeri { display: flex; flex-wrap: wrap; }
.galeri img { width: 33.333%; height: auto; box-sizing: border-box; padding: 5px; }
@media (max-width: 700px) { .galeri img { width: 50%; } }
@media (max-width: 450px) { .galeri img { width: 100%; } }
</style></head><body>
<div class="galeri">
<img src="gambar-1.jpg" alt="Pemandangan 1"><img src="gambar-2.jpg" alt="Pemandangan 2">
<img src="gambar-3.jpg" alt="Pemandangan 3"><img src="gambar-4.jpg" alt="Pemandangan 4">
<img src="gambar-5.jpg" alt="Pemandangan 5"><img src="gambar-6.jpg" alt="Pemandangan 6">
</div></body></html>
```

4. navigasi kolom pada ponsel
```
<!DOCTYPE html>
<html><head><style>
.nav { display: flex; justify-content: space-between; background: #1e3a8a; }
.nav a { color: white; padding: 14px; text-decoration: none; }
@media (max-width: 600px) { .nav { flex-direction: column; } }
</style></head><body>
<nav class="nav"><a href="#home">Beranda</a><a href="#materi">Materi</a><a href="#kontak">Kontak</a></nav>
</body></html>
```

5. layout dengan sidebar
```
<!DOCTYPE html>
<html><head><style>
.layout { display: flex; flex-wrap: wrap; }
.sidebar { flex: 1 1 220px; padding: 18px; background: #dbeafe; }
.konten { flex: 3 1 500px; padding: 18px; background: #f1f5f9; }
@media (max-width: 650px) { .sidebar, .konten { flex-basis: 100%; } }
</style></head><body>
<div class="layout"><aside class="sidebar">Menu samping</aside><main class="konten">Konten utama</main></div>
</body></html>
```


## Security and Privacy

- CSS tidak boleh menjadi mekanisme kontrol akses. Menyembunyikan tombol atau elemen dengan display: none tidak mencegah pengguna mengakses data atau endpoint melalui jaringan.
- Jangan memasukkan CSS dari pengguna langsung ke stylesheet atau cssText tanpa validasi dan pembatasan. CSS injection dapat memengaruhi tampilan situs tepercaya dan, pada kondisi tertentu, membantu pencurian informasi atau serangan lain.
- Batasi sumber stylesheet menggunakan Content Security Policy (CSP), terutama directive style-src. Izinkan hanya sumber stylesheet yang diperlukan dan hindari inline style secara luas jika aplikasi tidak membutuhkannya.
- Jangan menaruh token, password, API key, atau data pribadi di CSS, custom properties, komentar stylesheet, nama class, atau URL stylesheet. CSS dapat diunduh dan diperiksa melalui browser.
- order mengubah urutan visual, tetapi tidak mengubah urutan dokumen atau pembacaan teknologi bantu. Susun HTML sesuai alur informasi.
- Jangan mengandalkan warna atau posisi saja untuk menyampaikan informasi. Sediakan teks, label, dan struktur semantik.
- Gunakan alt text yang sesuai pada gambar galeri. Pastikan konten tetap dapat dijangkau dengan keyboard dan screen reader.
- Media query menyesuaikan tampilan berdasarkan viewport. Media query tidak memberi perlindungan privasi atau identitas pengguna.
- Uji layout pada layar kecil, pembesaran teks, orientasi perangkat, keyboard navigation, dan screen reader.

## Technical Summary

```
Materi              | Properti/konsep       | Fungsi utama
--------------------|-----------------------|----------------------------------------
Flexbox Intro       | display               | Membuat Flex Container
Flexbox Intro       | Container / Item      | Hubungan induk dan anak langsung
Flex Container      | flex-direction        | Mengatur arah item
Flex Container      | flex-wrap             | Mengatur pembungkusan item
Flex Container      | flex-flow             | Shorthand direction dan wrap
Flex Container      | justify-content       | Distribusi pada sumbu utama
Flex Container      | align-items           | Alignment item pada sumbu silang
Flex Container      | align-content         | Distribusi beberapa flex lines
Flex Items          | order                 | Urutan visual item
Flex Items          | flex-grow             | Pertumbuhan item
Flex Items          | flex-shrink            | Penyusutan item
Flex Items          | flex-basis            | Ukuran awal item
Flex Items          | flex                  | Shorthand grow, shrink, basis
Flex Items          | align-self            | Alignment item tertentu
Flex Responsive     | @media                | Aturan pada breakpoint
Flex Responsive     | max-width             | Kondisi lebar viewport
Flex Responsive     | flex-direction        | Perubahan arah layout
Flex Responsive     | flex-wrap / flex      | Penyesuaian baris dan ukuran item
```
Pola kerja:
1. Tentukan elemen induk sebagai Flex Container melalui display: flex atau inline-flex.
2. Browser memperlakukan elemen anak langsung sebagai Flex Items.
3. Atur arah, wrapping, dan alignment pada container.
4. Atur urutan serta ukuran setiap item sesuai kebutuhan.
5. Gunakan media query untuk mengganti aturan pada breakpoint tertentu.

## Spesifications
```
Teknologi utama : CSS (Cascading Style Sheets).
Modul           : CSS Flexible Box Layout Module Level 1.
Standar         : Spesifikasi W3C CSS Flexible Box Layout Module Level 1.
Markup          : HTML untuk menyusun elemen container dan item.
Layout          : One-dimensional layout, pada sumbu utama dan sumbu silang.
At-rule         : @media untuk menerapkan aturan berdasarkan kondisi viewport/media.
Selector        : Selector CSS seperti .container, .item, dan selector anak langsung.
Nilai display   : flex dan inline-flex untuk membentuk Flex Container.
Arah layout     : row, column, row-reverse, column-reverse.
Wrapping        : nowrap, wrap, wrap-reverse.
Alignment       : justify-content, align-items, align-content, align-self.
Sizing          : flex-grow, flex-shrink, flex-basis, dan flex.
Urutan          : order.
Breakpoint      : Contoh W3Schools memakai 600px; breakpoint dapat ditentukan sesuai desain.
Runtime         : Diproses layout engine browser. Tidak memerlukan JavaScript atau package tambahan.
Framework       : Dapat digunakan tanpa framework CSS. Framework dapat menyediakan class yang memanfaatkan Flexbox.
Aksesibilitas   : Urutan sumber HTML tetap penting karena order hanya mengubah tampilan visual.
Keamanan        : CSP style-src dapat membatasi sumber stylesheet; validasi diperlukan untuk CSS dari input pengguna.
```
## Compability
```
Kompatibilitas browser:
- Flexbox didukung browser modern seperti Google Chrome, Microsoft Edge, Mozilla Firefox, Safari, Opera, iOS Safari, dan browser Android modern.
- Data Can I Use yang diakses pada 29 Desember 2026 menunjukkan dukungan global sekitar 97.54% untuk CSS Flexible Box Layout Module. Angka dapat berubah mengikuti versi browser dan statistik penggunaan.
- Chrome, Edge, Firefox, dan Safari versi modern mendukung sintaks Flexbox tanpa prefix vendor.
- Browser lama dapat memakai implementasi Flexbox versi awal yang memerlukan prefix vendor dan memiliki perilaku berbeda.
- Internet Explorer 10 memakai sintaks Flexbox lama dengan prefix -ms- dan tidak sepenuhnya sama dengan sintaks modern. Internet Explorer 11 memiliki dukungan Flexbox, tetapi bug implementasi lama perlu diuji jika masih menjadi target.
- Untuk browser lama, periksa tabel kompatibilitas tiap properti dan uji layout pada browser target.

Kompatibilitas properti:
- display: flex dan display: inline-flex merupakan dasar Flexbox modern.
- flex-direction, flex-wrap, flex-flow, justify-content, align-items, dan align-content didukung browser modern.
- order, flex-grow, flex-shrink, flex-basis, flex, dan align-self didukung browser modern.
- @media dan max-width merupakan fitur CSS Media Queries yang didukung browser modern.
- Perilaku detail dapat berbeda pada browser lawas, terutama perhitungan ukuran minimum item, overflow, dan kombinasi flex-basis dengan ukuran konten.
- Prefix vendor biasanya tidak diperlukan untuk browser modern. Hindari prefix lama tanpa kebutuhan kompatibilitas yang jelas.
```
## Reference

1. CSS Flexbox / Flexbox Intro
   https://www.w3schools.com/css/css3_flexbox.asp

2. CSS Flex Container
   https://www.w3schools.com/css/css3_flexbox_container.asp

3. CSS Flex Items
   https://www.w3schools.com/css/css3_flexbox_items.asp

4. CSS Responsive Flexbox
   https://www.w3schools.com/css/css3_flexbox_responsive.asp

SUMBER PENDUKUNG TEKNIS

5. MDN - CSS Flexible Box Layout
   https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout

6. W3C - CSS Flexible Box Layout Module Level 1
   https://www.w3.org/TR/css-flexbox/

7. Can I Use - CSS Flexible Box Layout Module
   https://caniuse.com/flexbox

8. OWASP - CSS Injection
   https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Client_Side_Testing/05-Testing_for_CSS_Injection

9. MDN - Content-Security-Policy: style-src
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src
